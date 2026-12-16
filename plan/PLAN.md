# Plan vivo: Floor24 (nombre de trabajo)

> **Regla de foco.** El centro del proyecto es: oficina de agentes de IA para empresas, en inglés y español,
> con público propio y un buen servicio; se entra con la Recepción 24/7 y se crece a la oficina completa.
> La idea nació de la de Jonathan, pero no se trata de competirle a él.
> Toda idea nueva entra como **módulo** de esa oficina o va a `plan/IDEAS.md` (ideas en espera).
> Nunca reemplaza el centro ni mueve las prioridades vigentes sin decisión de los dos socios.

Oficina de agentes de IA para empresas. Este archivo es el plan vigente. Lo actualiza a diario el
reevaluador automático; cada cambio queda explicado en `plan/HISTORIAL.md`. Las versiones en PDF para
los socios están en la raíz del repositorio (`Floor24-propuesta-socios-v3.pdf` es la última).

## Socios
- **Jeffrey Archibold**: socio técnico (producto, agentes, infraestructura, seguridad).
- **Ricardo Beltrán**: socio financiero, administrativo y comercial (sociedad, contabilidad, contratos, ventas).
- Negociación societaria: Ricardo propuso 60/40 (16-dic); hay una contrapropuesta en
  `Floor24-contrapropuesta-socios.pdf`. Se cierra sobre la marcha, a más tardar antes de que Ricardo se traslade
  a Paraguay (mediados de abril de 2027). Ojo: los porcentajes van en los estatutos de la SAS (ver preguntas abiertas).

## Referencia que inspiró la idea (no es el objetivo competirle)
"La Oficina Virtual" de Jonathan (Colombia, solo español): COP 50–60 M de instalación + 10–11 M/mes.
7 agentes (desarrollo, diseño, ventas, WhatsApp, redes, YouTube, campañas). Su web de muestra para un cliente:
cinteligroup.com (React + Vite + Tailwind, scroll animado, videos hechos con IA).

## Producto
Asistentes de IA que hacen el trabajo de atención, ventas, redes, diseño, desarrollo web, pauta y video.
Panel web + app + WhatsApp. El cliente aprueba lo importante.
**Arquitectura en `plan/ARQUITECTURA.md`:** plataforma compartida con cada cliente aislado (no un servidor por
cliente), consumo de Claude con topes y ahorro por diseño, agentes que se autodiagnostican, autocorrigen,
autoauditan y automejoran por niveles, y playbooks expertos de pauta para Meta, Google/YouTube y TikTok.
Jeffrey instala y atiende solo la plataforma central; no opera clientes. Complementos: oficina en pixel art, ciberseguridad.
Producto de entrada: **Recepción 24/7** (WhatsApp + web + seguimiento de clientes).
Agentes de contenido: estratega, **director de guiones** (ganchos, guion por escena, texto de voz, instrucciones
de imagen y subtítulos), productor de video, voz, editor, revisor de marca, publicador y analista.

## Qué puestos reemplaza (detalle en `plan/DEPARTAMENTOS.md`)
**Frente principal: desarrollo de software** (webs, apps, integraciones, automatizaciones, pruebas y mantenimiento);
un ingeniero cuesta ~COP 7,7 M/mes con prestaciones en Colombia, ~3.580 € en España y ~USD 14.730 en EE. UU.
Casi del todo además: atención, community manager, contenido, diseño, pauta, video corto y SEO. En buena parte:
prospección (no el cierre de ventas grandes), asistente administrativo y reportes. Futuro (no se vende todavía):
auxiliar contable (el contador público sigue firmando), tesorería, TI básico, apoyo de RR. HH. y legal.
Regla: solo se vende como reemplazo lo que ya funciona.

## Clientes cero: los primeros usuarios somos nosotros
Antes de vender, la oficina trabaja para negocios reales de los socios. Son plantillas (módulos) del plan Pro que
luego se venden a clientes del mismo tipo; no son productos aparte.
1. **E-commerce de Jeffrey → módulo «Motor e-commerce».** Evaluador de producto (ya existe una skill de validación
   de productos) → constructor automático de landing page → generador de videos de anuncio (director de guiones) →
   ejecutor de campañas (lo que copiemos de SaleADS) → Recepción 24/7 en WhatsApp para confirmar pedidos y atender.
   Sigue el modelo de enseñanza «de Julián» que Jeffrey ya tiene (pendiente: documentar cuál es).
2. **Ventas high-ticket de Ricardo → módulo «Motor de leads high-ticket».** Ricardo es closer de una firma que lleva
   pacientes del exterior a clínicas dentales de Latinoamérica. Anuncios segmentados (aprendiendo de SaleADS) →
   landing → agente de WhatsApp que califica (tratamiento, presupuesto, fechas, disposición a viajar) → agenda la
   llamada de cierre con Ricardo → recordatorios y seguimiento. Cuidados: Meta limita la segmentación y los eventos
   de conversión en temas de salud y por nivel de ingresos (verificar al montar); datos de salud son sensibles
   (Ley 1581 en Colombia; consentimiento expreso); no prometer resultados médicos; aclarar con el empleador de
   Ricardo si su firma sería cliente piloto pagado.
Orden: no cambia el plan. Primero Recepción 24/7 (sirve a los dos motores); los motores se arman en S5–8 junto con
la oficina completa, y sus resultados son nuestros primeros casos de venta.

## Marketing propio (detalle en `plan/MARKETING-PROPIO.md`)
Somos nuestro primer cliente: los agentes hacen nuestro contenido y anuncios, y los anuncios llevan a WhatsApp,
donde contesta nuestra Recepción 24/7. Redes abiertas desde el 19-dic-2026 para crear expectativa (idea de Ricardo). Holo (13-ene, 1 mes) y SaleADS (1-feb, 1 mes) se pagan para investigar
competencia, aprender sus reglas de pauta y copiar la idea de cada función (no su código, textos ni marca; leer
antes sus términos). Un video diario en Instagram/TikTok/Shorts desde el 18-ene; inglés desde el 8-mar.
Meta Ads: CO USD 10 + ES 15/día desde el 8-feb; + EE. UU. 30/día desde el 1-mar. TikTok Ads solo si el orgánico
funciona (mínimo ≈ USD 1.500/mes). Presupuesto ene–mar: recomendado ≈ USD 2.500, mínimo ≈ USD 1.450.

## Reglas que no se negocian
1. Anthropic: **decidido (16-dic): la oficina se construye sobre la API directa de Anthropic**, y cada cliente conecta
   su propia clave de API, que gasta sus propios tokens. Nunca cuentas de Claude Code por usuario ni suscripciones Pro/Max
   para atender clientes. Si el producto corre Claude Code o el Agent SDK, cada cliente paga su consumo con su
   propia cuenta de Anthropic (no revendemos ni intermediamos consumo). Pendiente: confirmar con ventas de Anthropic
   si existe una vía para incluir el consumo en nuestra tarifa.
2. WhatsApp solo por la vía oficial de Meta (Cloud API). Primero un intermediario oficial (360dialog o Twilio),
   luego registro como Tech Provider. Nada de asistentes de propósito general (prohibidos desde el 15-ene-2026).
3. No usar el nombre ni la marca de Claude/Anthropic en el producto. No copiar textos ni materiales de Jonathan.
4. Pentesting solo con autorización escrita del cliente y sobre sus propios sistemas.

## Precios
Fórmula: precio mensual = % del costo mensual del equipo que reemplazamos en ese país (salario + cargas del
empleador) × ajuste de percepción. Inicial 30%, Pro 25%, Agencia 20%. Ajuste: Colombia ×1,3; Dubái ×1,1; resto ×1.
Instalación = 2 meses (Inicial) o 3 meses (Pro, Agencia).

| Mercado | Inicial (instal. · mes) | Pro (instal. · mes) | Agencia (instal. · mes) |
|---|---|---|---|
| Colombia (COP) | 3,4 M · 1,7 M | 19,5 M · 6,5 M | 30 M · 10 M |
| EE. UU. (USD) | 4.500 · 2.250 | 27.000 · 9.000 | 42.750 · 14.250 |
| Canadá (CAD) | 4.200 · 2.100 | 21.750 · 7.250 | 35.250 · 11.750 |
| España (EUR) | 2.100 · 1.050 | 11.000 · 3.650 | 17.250 · 5.750 |
| Alemania / UE norte (EUR) | 3.300 · 1.650 | 16.500 · 5.500 | 27.000 · 9.000 |
| Dubái, futuro (AED) | 7.000 · 3.500 | 39.750 · 13.250 | 64.500 · 21.500 |

Aparte, el cliente paga directo: consumo de IA (Inicial USD 50–100, Pro 200–300, Agencia 600–900 al mes),
mensajes de WhatsApp a Meta y su pauta.

## Límites mensuales por paquete
| | Inicial | Pro | Agencia |
|---|---|---|---|
| Marcas | 1 | 1 | 5 |
| Números WhatsApp | 1 | 2 | 5 |
| Conversaciones | 1.500 | 5.000 | 15.000 |
| Prospectos contactados | — | 500 | 2.000 |
| Publicaciones | 12 | 30 | 100 |
| Piezas gráficas | 10 | 40 | 150 |
| Videos cortos con voz | — | 8 | 30 |
| Minutos de voz (Fish Audio) | 30 | 120 | 500 |
| Proyectos de desarrollo | cambios menores | 1 a la vez | 3 en paralelo |
| Campañas de pauta | — | 3 | 10 |
| Usuarios | 2 | 5 | 15 |
| Soporte | 48 h | 12 h | 4 h |

## Costos
- Inversión inicial: computador comprado en EE. UU. (USD 1.130–1.600; recomendado HP OmniBook Ultra 14,
  Ryzen AI 9 HX 375, 32 GB, 1 TB+), SAS (COP 0,2–1,4 M), dominios (USD 100–200/año), Apple Developer (99/año),
  Google Play (25), un mes de Holo y SaleADS (80–110), marca y abogado (por cotizar).
- Gasto fijo: USD 580–1.025 al mes (Claude Max 200, API para demos 100–200, GPU 50–150, contador 30–140,
  Fish Audio 15–100, Higgsfield 49–59 (desde el 18-ene), servidores 20–60, Workspace 30, dominios 25, Claude Pro 20,
  Google AI Pro 20, ChatGPT Plus 0–20).
- Marketing propio ene–mar: ≈ USD 2.500 (recomendado) o 1.450 (mínimo); la mayor parte es pauta en Meta.
  Fondo de arranque sugerido: USD 7.000–9.000.

## Mercados y metas del año 1
Colombia y España primero; EE. UU. y Canadá desde el mes 3; Dubái después.
Meta al mes 12: 15 clientes (~USD 72.000/mes recurrentes). Conservador: 7 clientes (~USD 32.000/mes).

## Plan de 12 semanas (desde el 16-dic-2026)
1. S1–2: sociedad, cuentas, nombre, dominio, web propia.
2. S2–4: Recepción 24/7. Semana 4: empezar a vender y primer piloto.
3. S5–8: oficina completa (panel, app, desarrollo, diseño).
4. S8–10: anuncios, video, voz y redes para clientes (los nuestros ya corren desde la S5).
5. S10–11: pixel art, ciberseguridad, inglés y español.
6. S12: lanzamiento internacional.
El calendario día a día está en `plan/GUIA-PASO-A-PASO.pdf`.

## Herramientas técnicas elegidas
Catálogo completo, con estrellas, licencias y decisión por agente: `plan/SKILLS.md`.
Plataforma compartida con cajas aisladas por cliente, agentes en Managed Agents de Anthropic (o contenedores propios con el Agent SDK si no sirve); skills de diseño: taste-skill, ui-ux-pro-max, frontend-design (oficial),
Hallmark, Impeccable, emil-design-eng; memoria: claude-mem; ahorro de tokens: headroom; mapa de código: graphify;
automejora de skills: one-skill-to-rule-them-all; video: Higgsfield o Wan en GPU alquilada; voz: Fish Audio.
No usar: OmniRoute (modelos gratuitos de terceros) ni system_prompts_leaks.

## Preguntas abiertas
- Propuesta para decidir entre socios: como el desarrollo es frente principal, ¿crear un paquete o complemento
  «Equipo de desarrollo» con la misma fórmula (por ejemplo, 30% del costo de un ingeniero × ajuste de país:
  ~COP 3 M/mes en Colombia, ~1.075 €/mes en España, ~USD 4.400/mes en EE. UU.)? No se cambian precios sin decisión.
- Si la negociación societaria se cierra después, ¿se constituye la SAS el 21-dic con porcentajes provisionales
  (cambiarlos luego exige traspaso de acciones y puede tener costo tributario) o se aplaza la SAS a enero?
- ¿Cuál es exactamente «el modelo de Julián» para e-commerce?
- ¿Anthropic permite incluir el consumo en nuestra tarifa con algún acuerdo? Preguntar también si cambia al usar la
  API directa o Managed Agents en vez de Claude Code o el Agent SDK.
- Tarifas exactas de WhatsApp por país (Meta cambió las de servicio en oct-2026).
- Precio de SaleADS y si los términos de Holo y SaleADS prohíben usarlos para crear un producto competidor.
- Costo real por demo agendada en Colombia y España (se mide en febrero).
- Auditoría de la API de publicación de TikTok y revisión de la app de Meta.
- Disponibilidad de marca y dominio para el nombre final.
- Cómo cobrar a clientes del exterior desde una SAS colombiana (Wise, pasarelas locales) hasta tener LLC + Stripe.
