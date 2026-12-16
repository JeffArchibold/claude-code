# Marketing propio: vendemos Floor24 con Floor24

Idea central: nuestra propia empresa es el primer cliente de la oficina. Los mismos agentes que vamos a vender
hacen nuestro contenido, nuestros anuncios y atienden a quien nos escribe. Cada prospecto que nos contacta
**vive el producto** antes de comprarlo: el anuncio lo lleva a WhatsApp y le contesta nuestra Recepción 24/7.

Versión del 16-dic-2026. Lo actualiza el reevaluador diario junto con `plan/PLAN.md`.

## 1. Holo y SaleADS: para qué los pagamos

| | Holo (tryholo.ai) | SaleADS |
|---|---|---|
| Para qué | Investigar a la competencia y producir piezas de anuncios a partir de una web | Crear, lanzar y optimizar campañas con IA |
| Cuándo se paga | Mié 13-ene-2027 → 1 mes | Lun 1-feb-2027 → 1 mes (justo antes de nuestra primera campaña) |
| Precio | USD 48/mes (plan Starter, mensual). Plan de 6 meses ≈ USD 20/mes, pero no lo necesitamos | No encontramos precio público; referencia anterior ≈ USD 59/mes. Confirmar al pagar |
| Qué sacamos | 1) Análisis de Jonathan, de agencias de IA en CO/ES/EE. UU. y de los mismos Holo y SaleADS. 2) Sus primeras piezas para nuestros anuncios. 3) La ficha de cada función para copiarla | 1) Sus reglas de presupuesto, públicos y cuándo apagar o escalar. 2) Nuestra primera campaña montada con ellos. 3) La ficha de cada función para copiarla |

Fuentes de precio: [Enrich Labs, reseña de Holo (nov-2026)](https://www.enrichlabs.ai/blog/holo-ai-review),
[That Marketing Buddy](https://thatmarketingbuddy.com/pricing/holo). SaleADS: sin fuente pública.

### Cómo copiamos sus funciones (sin meternos en problemas)
1. **Antes de pagar, leer sus términos de uso.** Muchas plataformas prohíben usar el servicio «para construir un
   producto que compita». Si lo prohíben, lo usamos solo para nuestro marketing y diseñamos nuestras funciones
   desde cero, sin documentar su funcionamiento interno.
2. Se copia la **idea de cada función** (qué recibe, qué entrega, cuánto tarda), nunca su código, sus textos,
   sus plantillas ni su marca. Nada de sacar sus instrucciones internas ni descargar su web en masa.
3. Para cada función se llena una ficha en `investigacion/competencia/` con: nombre, qué le das, qué te devuelve,
   tiempo, calidad (1–5), cómo lo haríamos con nuestros agentes y si va en Inicial, Pro o Agencia.
4. Al terminar el mes: cancelar la suscripción (poner recordatorio 2 días antes de la renovación).

## 2. El motor de contenido (los agentes de marketing)

```
Analista ──► Estratega de contenido ──► Director de guiones ──► Productor de video + Voz ──► Editor ──► Revisor ──► Publicador
   ▲                                                                                                            │
   └──────────────────────────── métricas diarias de Instagram, TikTok y anuncios ◄────────────────────────────┘
```

| Agente | Qué hace |
|---|---|
| Estratega de contenido | Arma el calendario semanal con lo que aprendió de Holo, SaleADS, tendencias y nuestras métricas |
| **Director de guiones** (nuevo) | Escribe cada video: gancho de 3 segundos (3 versiones), guion escena por escena, texto de la voz, instrucciones de imagen para cada escena, subtítulos, llamado a la acción. Revisa que no haya promesas falsas ni nombres de competidores |
| Productor de video | Genera las escenas con IA (Higgsfield; Wan en GPU alquilada cuando haya volumen) o graba pantalla del producto real |
| Voz | Narración en español y en inglés con Fish Audio |
| Editor | Une escenas, voz, subtítulos y música con licencia comercial; formatos 9:16 |
| Revisor de marca | Verifica tono, datos y derechos (música, imágenes). Nada sale sin pasar por aquí |
| Publicador | Programa en Instagram, TikTok, YouTube Shorts y Facebook |
| Analista | Mide cada mañana y le dice al estratega qué repetir y qué dejar |

El Director de guiones también trabaja para los clientes del plan Pro (8 videos al mes) y Agencia (30).
Para construirlo: buscar en nuestra biblioteca de skills una de guiones y ganchos para video corto; si ninguna sirve,
escribirla con `skill-creator`, alimentada con lo que aprendamos de Holo y SaleADS.

**Aprobación humana:** cada domingo Ricardo o Jeffrey aprueban el lote de la semana (15–20 minutos).
Nada se publica sin aprobación durante los primeros 2 meses.

## 3. Qué publicamos y cuándo

Cuentas: Instagram, TikTok, YouTube (Shorts) y Facebook, abiertas el 4-ene-2027 con la web.
Sugerencia adicional: LinkedIn de la empresa y de los dos socios (ahí están los dueños de empresas de EE. UU. y España).

| Formato | Frecuencia | Cómo se hace | Costo extra |
|---|---|---|---|
| Video corto (Reel = TikTok = Short) | 1 diario desde el lun 18-ene | 12 al mes grabando pantalla del producto real, 12 con escenas de IA, 6 con los socios en cámara | Higgsfield |
| Carrusel de Instagram | 3 por semana | Diseños hechos por el agente de diseño | 0 (Google AI Pro ya está pagado) |
| Historias | diarias | Repost, encuestas, detrás de escena | 0 |
| Versión en inglés | desde el lun 8-mar (lanzamiento internacional) | Los mismos videos con voz en inglés (Fish Audio) y subtítulos, en cuentas en inglés | 0 extra |

Temas (pilares):
1. **Demos reales**: «mira cómo el agente responde a las 2 a. m.», la oficina en pixel art trabajando.
2. **Cuentas claras**: lo que cuesta un equipo de 7 personas en tu país frente a la oficina.
3. **Construyendo en público**: el día a día de dos socios armando la empresa.
4. **Educativo**: trucos de IA para dueños de negocio.
5. **Casos**: testimonios de los pilotos (desde marzo).

Créditos de video: cada video con IA lleva 3–5 escenas; con repeticiones son unos 60 créditos por video.
12 videos ≈ 720 créditos → alcanza el plan Plus (1.200 créditos, USD 59/mes; USD 47 si se paga anual).
Fuente: [Higgsfield, precios](https://higgsfield.ai/blog/higgsfield-pricing-explained),
[Krea](https://www.krea.ai/blog/higgsfield-pricing-explained-2026-unlimited-credits-and-real-monthly-costs).

Aviso técnico: TikTok solo deja publicar en público desde una app propia después de una auditoría de su API.
Mientras tanto se publica a mano o con una herramienta de programación ya aprobada.

## 4. Anuncios pagados

Regla: el anuncio no manda a un formulario, manda a **WhatsApp**, donde contesta nuestra Recepción 24/7,
califica al prospecto y le agenda la demo. El anuncio ya es la demo.

| Mes | Meta Ads (Instagram + Facebook) | TikTok Ads |
|---|---|---|
| Ene | Nada. Solo contenido orgánico | Nada |
| Feb (desde lun 8) | Colombia USD 10/día + España USD 15/día | Nada |
| Mar | + EE. UU. USD 30/día (dueños de negocio hispanos) desde el lun 1 | Nada |
| Abr en adelante | Mover dinero al país con menor costo por demo agendada | Prueba solo si el orgánico de TikTok funciona: mínimo USD 50/día por campaña y USD 20/día por grupo (≈ USD 1.500/mes) |

Referencias de costo (EE. UU., no hay datos públicos confiables para Colombia y España; los mediremos nosotros):
servicios para empresas ≈ USD 17 por contacto; software para empresas USD 80–220 por contacto; mil impresiones USD 8–22.
Fuentes: [WordStream 2026](https://www.wordstream.com/blog/facebook-ads-benchmarks-2026),
[27Five](https://27five-website.pages.dev/blog/b2b-meta-ads-benchmarks-cpl-cpc-roas),
[GrowthSpree](https://www.growthspreeofficial.com/blogs/meta-ads-benchmarks-2026-b2b-saas-b2b-cpm-cpc-cpl-vertical),
[TikTok, presupuestos mínimos](https://ads.tiktok.com/help/article/budget).

Reglas de pauta mientras llegan las de SaleADS (práctica estándar; se reemplazan por las suyas al pagarlo):
- 3–5 piezas por grupo de anuncios; dejar 7 días sin tocar.
- Medir **costo por demo agendada**, no por mensaje.
- Apagar la pieza que cueste más del doble del promedio; subir 20% cada 3 días la que funcione.
- Cada semana entran 2 piezas nuevas del motor de contenido.

## 5. Presupuesto (USD)

| | Ene | Feb | Mar | Total |
|---|---|---|---|---|
| **Recomendado** | | | | |
| Holo | 48 | — | — | 48 |
| SaleADS | — | 59 | — | 59 |
| Higgsfield Plus | 59 | 59 | 59 | 177 |
| Meta Ads | 0 | 525 | 1.705 | 2.230 |
| Total | 107 | 643 | 1.764 | **2.514** |
| **Mínimo** | | | | |
| Holo + SaleADS | 48 | 59 | — | 107 |
| Higgsfield (Starter ene–feb, Plus mar) | 19 | 19 | 59 | 97 |
| Meta Ads (CO 5 + ES 10/día en feb; + EE. UU. 15/día en mar) | 0 | 315 | 930 | 1.245 |
| Total | 67 | 393 | 989 | **1.449** |

Fish Audio (USD 15/mes) y Google AI Pro ya estaban en el gasto fijo.

Efecto en el fondo de arranque: con el escenario recomendado, el fondo sugerido pasa de USD 4.500–6.500 a
**USD 7.000–9.000**. Con el mínimo, a USD 6.000–8.000.

Cuándo se paga solo: un cliente Inicial en Colombia deja ≈ USD 1.940 en 3 meses (instalación + 2 meses), más que
el escenario mínimo. Un cliente Pro en España deja ≈ USD 12.000 solo de instalación: casi 5 veces el recomendado.

## 6. Metas de audiencia (son metas, no predicciones)
Al 12-mar-2027: 90 videos publicados, 1.000 seguidores en Instagram, 2.000 en TikTok, 20 demos agendadas desde
redes y anuncios, 2 clientes cerrados por esta vía. Si a fin de febrero el costo por demo pasa de USD 150,
se para la pauta y se revisa el mensaje.

## Pendiente de verificar
- Precio actual de SaleADS y si sus términos permiten lo que queremos hacer.
- Términos de uso de Holo (cláusula de competencia).
- Costos reales por contacto en Colombia y España (los medimos en febrero).
- Auditoría de la API de publicación de TikTok y revisión de la app de Meta para mensajes de Instagram.
