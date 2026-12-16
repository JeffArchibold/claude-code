# Arquitectura de Floor24: muchas empresas, sin que Jeffrey opere

Versión del 16-dic-2026. Requisitos de Jeffrey:
1. Debe sostener **muchas empresas desde el inicio**: sin cuellos de botella de servidores ni de consumo de Claude.
2. **Jeffrey no opera clientes.** Instala; los agentes mantienen la operación, encuentran sus fallas, las corrigen,
   se auditan y se mejoran solos. A Jeffrey solo le llegan las fallas de la plataforma central.
3. Todo lo que produce un agente sale **auditado y verificado**; el orquestador de cada cliente tiene ojo crítico
   y propone mejoras constantes.
4. Los agentes de pauta dominan la configuración avanzada de **Meta, Google Ads/YouTube y TikTok**.

## 1. El cambio principal: de «un servidor por cliente» a una plataforma compartida con cajas aisladas

El plan decía «Agent SDK en un servidor (VPS) por cliente». Con 5 clientes sirve; con 50 son 50 servidores que
actualizar, vigilar y reparar a mano: justo el trabajo que Jeffrey no quiere hacer. Se reemplaza por:

```
                ┌──────────────────────────── PLATAFORMA CENTRAL (una sola, la mantiene Jeffrey) ───────────────────────────┐
 Dueño del  ──► │ Panel web + app │ Registro de clientes y paquetes │ Bóveda de claves │ Cola de trabajos │ Métricas y alertas │
 negocio        │ Biblioteca de skills y playbooks (versionada) │ Pruebas de calidad (evals) │ Despliegue gradual │ Facturación │
                └───────────────┬───────────────────────────────┬───────────────────────────────┬───────────────────────────┘
                                │                               │                               │
                     ┌──────────▼─────────┐          ┌──────────▼─────────┐          ┌──────────▼─────────┐
                     │ Cliente A (aislado)│          │ Cliente B (aislado)│   ...    │ Cliente N (aislado)│
                     │ Orquestador        │          │ Orquestador        │          │ Orquestador        │
                     │ Especialistas      │          │ Especialistas      │          │ Especialistas      │
                     │ Auditor            │          │ Auditor            │          │ Auditor            │
                     │ Mantenimiento      │          │ Mantenimiento      │          │ Mantenimiento      │
                     │ Sus datos y claves │          │ Sus datos y claves │          │ Sus datos y claves │
                     └────────────────────┘          └────────────────────┘          └────────────────────┘
 Canales: WhatsApp (Cloud API) · Instagram · chat web · correo  ──► entran por la cola, nunca directo a un agente
```

- **Plataforma central (una):** servidores sin estado que crecen solos con la carga (contenedores con autoescalado),
  una base de datos administrada (Postgres) con separación por cliente, almacenamiento de archivos (Cloudflare R2) y
  una cola de trabajos. Se actualiza una vez y queda actualizada para todos.
- **Cada cliente en su caja:** sus datos, sus claves y sus agentes no se ven con los de otro. Los agentes corren en
  contenedores temporales que se crean por tarea y se destruyen al terminar (nada que mantener).
- **Dónde corren los agentes, dos caminos:**
  - **A. Agentes administrados de Anthropic (Managed Agents):** Anthropic pone el ciclo del agente y la caja donde
    trabaja; nosotros solo la plataforma central. Es lo que menos operación le deja a Jeffrey. Trae un mecanismo de
    «resultados» donde un calificador aparte revisa el trabajo contra una rúbrica hasta que pasa, y tareas
    programadas. Está en beta, cobra tiempo de sesión además de tokens y guarda historial hasta que se borra.
  - **B. Contenedores propios** con el Agent SDK, en un clúster administrado (Hetzner, DigitalOcean o Cloud Run).
    Más control, más operación.
  - **Decidido:** todo sobre la API directa de Anthropic, con la clave de API de cada cliente conectada a su oficina.
  - Recomendación: prototipo de la Recepción 24/7 en **A**; si algo de A no sirve (beta, datos de salud, costo),
    pasar a **B**. La plataforma central no cambia en ningún caso.
- **Capacidad de diseño:** 500 clientes × 15.000 conversaciones/mes sin rediseñar. Los mensajes de WhatsApp entran
  por la cola, así un pico de un cliente no tumba a otro.

## 2. Consumo de Claude sin cuellos de botella

- **Cada cliente con su propia cuenta de Anthropic (BYOK, regla vigente):** su consumo no pasa por nuestra cuenta y
  cada cliente tiene **sus propios límites de velocidad**: 500 clientes no comparten un solo techo. Es la ventaja
  escondida de esa regla.
- **Pregunta abierta clave:** si se construye sobre la API directa o Managed Agents (no sobre Claude Code ni el
  Agent SDK), puede que los términos sí permitan incluir el consumo en nuestra tarifa. Confirmar con ventas de
  Anthropic antes de decidir; mientras tanto, BYOK.
- **Ahorro por diseño, para que la cuenta del cliente sea baja y predecible:**
  - Modelo según la tarea: el pequeño y barato para clasificar y responder lo simple; el intermedio para casi todo;
    el más capaz solo para el orquestador, las auditorías y los problemas difíciles.
  - Nivel de esfuerzo ajustado por tarea (bajo para lo rutinario).
  - Caché de instrucciones: lo fijo (instrucciones, skills, datos del negocio) va primero y se reutiliza.
  - Lo que no es urgente (reportes nocturnos, análisis de métricas) va por lote, que cuesta la mitad.
  - Resúmenes de memoria y búsqueda en documentos en vez de pegar todo en cada mensaje.
  - Topes: máximo de pasos por tarea, presupuesto diario y mensual por cliente, aviso al 80% y, al llegar al tope,
    modo ahorro (modelo más barato, tareas no urgentes se aplazan), nunca cortar la atención al cliente final.
- **Medición:** costo por cliente, por agente y por tarea, visible en el panel.

## 3. Los agentes de cada cliente

| Agente | Qué hace |
|---|---|
| **Orquestador** («jefe de oficina») | Recibe pedidos del dueño, reparte el trabajo, revisa el resultado con ojo crítico y cada semana le propone al dueño 3 mejoras concretas a sus procesos |
| Especialistas | Recepción, ventas, redes, diseño, web, pauta, video, director de guiones, voz |
| **Auditor** (independiente) | Revisa todo antes de que salga, con instrucciones y modelo distintos a los de quien lo hizo, y una rúbrica por tipo de entrega |
| **Mantenimiento** | Busca fallas, las diagnostica y las corrige (sección 4) |

Qué revisa el auditor antes de que algo salga:
- **Textos y publicaciones:** datos correctos contra la información del negocio, tono, promesas falsas, derechos.
- **Webs y código:** pruebas automáticas, revisión de seguridad, captura de pantalla comparada con el diseño.
- **Anuncios:** configuración contra el playbook (sección 5), políticas de la plataforma, presupuesto razonable.
- **Respuestas de WhatsApp:** muestras diarias calificadas; si baja la calidad, se abre una corrección.
Si no pasa, vuelve al especialista con los comentarios; tres rechazos seguidos se escalan al dueño.

## 4. Autocorrección: cómo se arreglan solos

**Cómo se detecta una falla:**
- El dueño la reporta en el panel, la app o por WhatsApp a su oficina («esto salió mal»).
- Sola: errores en registros, herramientas que fallan, el auditor rechaza, baja la calidad de las respuestas,
  sube el tiempo de respuesta o caen las métricas (conversiones, citas agendadas).

**Qué hace el agente de mantenimiento:** lee los registros de ese cliente, reproduce el problema en una copia de
prueba, propone el arreglo, lo prueba contra los casos de prueba del cliente y lo aplica. Si las métricas empeoran
después, lo devuelve solo (reversión automática).

**Qué puede arreglar solo y qué no (por niveles):**

| Nivel | Ejemplos | Quién aprueba |
|---|---|---|
| 1. Solo | Datos del negocio desactualizados, reintentos, reconectar una cuenta, ajustar instrucciones o skills **de ese cliente** | Nadie; queda registrado y se puede revertir |
| 2. Solo, con aviso | Cambios que el cliente nota: tono, flujo de atención, horario | Se le avisa al dueño |
| 3. Con permiso del dueño | Gastar plata (pauta), publicar, mensajes masivos, borrar datos | El dueño |
| 4. Plataforma | El mismo error en varios clientes, fallas del servidor central, cambios de API de Meta o Google | Se agrupa y le llega a Jeffrey con diagnóstico y un arreglo propuesto ya probado; Jeffrey solo aprueba |

Regla de seguridad: un agente de un cliente **nunca** cambia el código compartido. Un arreglo automático malo en la
plataforma tumbaría a todos los clientes a la vez.

**Automejora con aprendizaje entre clientes:** cuando un arreglo funciona en un cliente, se vuelve candidato a
mejorar la skill o el playbook general. Se prueba contra la batería de pruebas (casos reales anonimizados), se
activa primero en el 10% de los clientes y, si las métricas no bajan, en todos. Cada versión queda guardada y se
puede devolver.

**Lo que le queda a Jeffrey:** alertas de la plataforma central (caída, costo anormal, error repetido en varios
clientes), aprobar los arreglos de nivel 4 y las instalaciones nuevas. Lo demás lo resuelven los agentes.

## 5. Pauta experta: playbooks por plataforma

El conocimiento de un trafficker experto (y lo que aprendamos de SaleADS) se escribe como **playbooks**: skills con
la configuración correcta por objetivo y tipo de negocio. El agente de pauta los sigue; el auditor los verifica
antes de lanzar; el dueño aprueba el gasto.

- **Meta (Instagram y Facebook):** público Advantage+ frente a segmentación manual; públicos personalizados de la
  lista de clientes (con consentimiento) y similares; exclusiones; API de conversiones para que Meta aprenda con
  datos reales; anuncios que llevan a WhatsApp o formularios con preguntas que filtran; ubicaciones; presupuesto por
  campaña; categorías especiales y restricciones de salud (Meta limita segmentación y eventos de conversión en temas
  de salud y por ingresos: verificar al montar).
- **Google Ads y YouTube:** campañas de video y Demand Gen para YouTube; segmentos personalizados (lo que la gente
  busca en Google, sitios que visita), públicos en el mercado, eventos de vida, lista de clientes, canales y videos
  específicos; Performance Max cuando hay datos. Requiere el token de desarrollador (ya en el plan, 6-ene).
- **TikTok:** intereses y comportamientos, públicos personalizados y similares, Spark Ads, campañas Smart+,
  píxel y API de eventos. Mínimo USD 50/día por campaña.
- Cada playbook dice: objetivo, público, piezas, presupuesto inicial, qué medir, cuándo apagar y cuándo subir.
  Los resultados de todos los clientes (anonimizados) mejoran los playbooks con el ciclo de la sección 4.

## 6. Seguridad y datos
- Claves de clientes (Anthropic, Meta, Google, TikTok) en una bóveda cifrada; los agentes las usan sin verlas.
- Datos sensibles (salud en el caso de clínicas): consentimiento expreso, borrado programado, Ley 1581.
- Copias de seguridad diarias de la base de datos; prueba de restauración mensual (automática).
- Registro de todo lo que hace cada agente (quién, qué, cuándo) para auditoría.

## 7. Orden de construcción (dentro del plan de 12 semanas, sin cambiarlo)
1. S2–4: plataforma central mínima (registro de clientes, bóveda, cola, panel básico) + Recepción 24/7 con su
   auditor y el nivel 1 de autocorrección. Se diseña multi-cliente desde el primer día aunque haya un solo cliente.
2. S5–8: oficina completa, niveles 2–4 de autocorrección, playbooks de Meta, motores de «clientes cero».
3. S8–10: playbooks de Google/YouTube y TikTok, automejora entre clientes con despliegue gradual.
4. S10–11: revisión de seguridad completa y prueba de carga (simular 500 clientes).
