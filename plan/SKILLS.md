# Catálogo de skills de Floor24

Versión del 16-dic-2026. Datos verificados hoy en GitHub (estrellas, licencia, última actualización). El
investigador diario revisa novedades y el reevaluador actualiza este archivo.

## Cómo se escoge una skill (las 5 pruebas)
1. **Popular y viva:** muchas estrellas y actualizada en los últimos 30 días. Ojo: las estrellas se pueden inflar;
   no bastan solas.
2. **Licencia que permite usarla en un producto que vendemos:** MIT o Apache sí. Sin licencia, CC-BY sin
   atribución, AGPL o «NOASSERTION» → solo como referencia para escribir la nuestra.
3. **Revisión de seguridad antes de instalar:** una skill son instrucciones que el agente obedece; una maliciosa
   puede robar claves. Se lee completa y se pasa por un escáner de skills. Se fija la versión (no se actualiza sola).
4. **Prueba con nuestros casos:** se mide contra la batería de pruebas del agente; entra solo si mejora el resultado.
5. **En español e inglés:** si solo funciona en inglés, se adapta.

## Base de todos los agentes
| Skill | Estrellas | Licencia | Actualizada | Para qué | Decisión |
|---|---|---|---|---|---|
| anthropics/skills (oficial) | 208.631 | ver por skill | 04-dic | skill-creator, frontend-design, pruebas de apps web, documentos | **Usar** |
| anthropics/claude-plugins-official | 50.002 | Apache-2.0 | 16-dic | Directorio oficial de plugins revisados | **Usar** como primera fuente |
| obra/superpowers | 339.023 | MIT | 15-dic | Método de trabajo: planear, probar, revisar antes de entregar | **Usar** en el agente de desarrollo |
| addyosmani/agent-skills | 125.224 | MIT | 03-dic | Ingeniería de nivel producción | **Usar** en desarrollo |
| affaan-m/ECC | 323.793 | MIT | 16-dic | Rendimiento del agente, memoria, seguridad | Evaluar (muy grande; tomar piezas) |
| thedotmack/claude-mem | 123.103 | Apache-2.0 | 16-dic | Memoria entre sesiones | **Usar** (memoria por cliente) |
| headroomlabs-ai/headroom | 82.163 | Apache-2.0 | 16-dic | Comprime lo que llega al modelo (dice ~20% menos tokens; medirlo) | **Usar** |
| JuliusBrussee/caveman | 127.029 | Apache-2.0 | 16-dic | Respuestas más cortas, menos tokens | Evaluar en agentes internos (no en textos al cliente) |
| Graphify-Labs/graphify | 161.642 | Apache-2.0 | 13-dic | Mapa consultable del código y documentos | **Usar** en mantenimiento |
| rebelytics/one-skill-to-rule-them-all | 4.207 | CC-BY-4.0 | 15-dic | Meta-skill que mejora las skills con las correcciones | **Usar** con atribución (automejora) |
| Kulaxyz/self-learning-skills | 925 | MIT | 14-sep | Convierte lo aprendido en skills nuevas | Evaluar |
| vercel-labs/skills | 43.900 | MIT | 16-dic | Instalador y gestor de skills | **Usar** para versionar |
| multica-ai/andrej-karpathy-skills | 241.513 | sin licencia | 20-abr | Reglas de comportamiento | Solo referencia |

## Auditor y calidad
| Skill / herramienta | Estrellas | Licencia | Actualizada | Para qué | Decisión |
|---|---|---|---|---|---|
| promptfoo/promptfoo | 28.498 | MIT | 16-dic | Batería de pruebas de agentes y pruebas de ataque | **Usar** (evals y despliegue gradual) |
| langfuse/langfuse | 38.701 | MIT núcleo (revisar partes «ee») | 16-dic | Ver cada paso, costo y calidad por cliente | **Usar** (autohospedado) |
| cdmx-in/security-review | 49 | MIT | 07-dic | Corre escáneres reales (Semgrep, gitleaks, Trivy, ZAP) | **Usar** en el auditor de código |
| huifer/skill-security-scan | 176 | MIT | 29-dic-2025 | Revisa skills antes de instalarlas | **Usar** (prueba 3) |
| blader/humanizer | 81.360 | MIT | 13-dic | Quita el «tono de IA» de los textos | **Usar** (adaptar a español) |

## Diseño y web
| Skill | Estrellas | Licencia | Actualizada | Decisión |
|---|---|---|---|---|
| nextlevelbuilder/ui-ux-pro-max-skill | 164.417 | MIT | 16-dic | **Usar** |
| Leonxlnx/taste-skill | 129.880 | ver repo | 16-dic | **Usar** si la licencia lo permite |
| pbakaus/impeccable | 127.195 | Apache-2.0 | 16-dic | **Usar** (revisión crítica de diseño) |
| Nutlope/hallmark | 70.748 | MIT | 11-nov | **Usar** (salida más original) |
| emilkowalski/skills | 65.931 | MIT | 13-dic | **Usar** (animación y detalle) |
| oil-oil/oil-ui | 4.653 | MIT | 16-dic | Evaluar (varias direcciones de diseño) |
| tt-a1i/archify | 111.320 | Apache-2.0 | 16-dic | Diagramas para el cliente: evaluar |

## Marketing, contenido y SEO
| Skill | Estrellas | Licencia | Actualizada | Decisión |
|---|---|---|---|---|
| coreyhaines31/marketingskills | 66.682 | MIT | 16-dic | **Usar** (CRO, copy, SEO, analítica) |
| AgriciDaniel/claude-seo | 36.016 | MIT | 16-dic | **Usar** (SEO técnico) |
| zubair-trabzada/geo-seo-claude | 12.353 | MIT | 16-dic | **Usar** (aparecer en buscadores de IA) |
| boringmarketer/boring-marketing-skills | 1.067 | MIT | 17-nov | Evaluar (posicionamiento, páginas, ads) |
| nexscope-ai/eCommerce-Skills | 1.718 | MIT | 04-dic | Evaluar para el motor e-commerce |
| Ryze-AI-Adgent/marketing-engineering-skills | 9.546 | sin licencia | 03-dic | Solo referencia (49 skills de Google y Meta Ads) |

## Pauta (el «trafficker monstruo»)
Los playbooks propios (ver `plan/ARQUITECTURA.md` §5) son el corazón; estas piezas los alimentan.
| Skill / conector | Estrellas | Licencia | Actualizada | Decisión |
|---|---|---|---|---|
| googleads/google-ads-mcp (oficial de Google) | 1.310 | Apache-2.0 | 14-dic | **Usar** |
| Conector oficial de Meta Ads (Marketing API) | — | — | — | **Usar** la API oficial; los conectores de terceros solo como referencia |
| irinabuht12-oss/google-ads-meta-ads-mcp | 9.278 | MIT | 27-oct | Referencia (autor no verificado) |
| pipeboard-co/meta-ads-mcp | 1.415 | NOASSERTION | 01-dic | Solo referencia |
| mathiaschu/meta-ads-analyzer | 484 | MIT | 26-feb | Evaluar (fase de aprendizaje, diagnóstico experto) |
| YSY-99/meta-ads-api-field-guide | 20 | MIT | 14-abr | Evaluar (frenos de seguridad para no gastar de más) |
| TheMattBerman/google-ads-copilot | 244 | MIT | 07-dic | Evaluar (auditorías y borrador→aplicar) |
| AdsMCP/tiktok-ads-mcp-server | 56 | MIT | 06-dic | Referencia; TikTok por su API oficial |
| zubair-trabzada/ai-ads-claude | 306 | MIT | 08-abr | Referencia de estrategia |
| proxy-intell/facebook-ads-library-mcp | 340 | MIT | 08-dic | Evaluar (investigar anuncios de la competencia del cliente) |

## Ventas y atención
| Skill | Estrellas | Licencia | Actualizada | Decisión |
|---|---|---|---|---|
| zubair-trabzada/ai-sales-team-claude | 1.652 | MIT | 27-mar | Evaluar (calificación BANT/MEDDIC para el motor high-ticket) |
| gtmagents/gtm-agents | 475 | Apache-2.0 | 03-abr | Evaluar |
| WhatsApp | — | — | — | Solo la **Cloud API oficial**. No usar WAHA, whatsapp-mcp ni similares: usan WhatsApp Web y violan la regla 2 del plan |
| YannisKiefer/dark-psychology-skills | 119 | MIT | 12-dic | **No usar** (manipulación) |

## Video y director de guiones
| Skill | Estrellas | Licencia | Actualizada | Decisión |
|---|---|---|---|---|
| Vincentwei1021/video-shotcraft | 27.406 | Apache-2.0 | 14-dic | **Usar** (promos con Remotion, 124 recetas de toma) |
| doorlessai/stickman-video-director | 12.089 | MIT | 16-dic | Evaluar (guion → video animado) |
| blotato/contentskills | 843 | MIT | 14-dic | Evaluar (guiones, edición, publicación) |
| Melvynx/video-agent-skills | 319 | MIT | 13-dic | Evaluar (Shorts, Reels, TikTok) |
| iart-ai/motion-skills | 3.208 | MIT | 09-dic | Evaluar (tipografía en movimiento) |
| remotion-dev/remotion | 79.820 | licencia propia | 16-dic | Usar; **empresas de más de 3 personas pagan licencia** (verificar al crecer) |
| zhuyansen/awesome-claude-video-skills | 3.916 | — | 16-dic | Lista de 180 repos para seguir |

## Listas para vigilar (no se instalan, se consultan)
ComposioHQ/awesome-claude-skills (81.742), hesreallyhim/awesome-claude-code (60.145),
sickn33/agentic-awesome-skills (51.593, 3.823 skills), alirezarezvani/claude-skills (31.341, 410 skills).

## Siguiente paso
En la semana 2–4, para cada skill marcada **Usar**: revisión de seguridad, prueba con 10 casos reales y fijar la
versión. Las marcadas «Evaluar» se prueban cuando se construya su agente (S5–10).
