# Proyecto 03 — Diseño de un sistema conversacional multiagente

**Arquitectura ficticia, documental y no ejecutable.** Se inspira en el patrón de un supervisor que reconoce la intención y remite cada consulta a un agente especializado. El diseño de transferencia es **una propuesta para analizar**, no evidencia de que exista un handoff técnico implementado.

## Qué queremos comprender

- Qué decisiones toma el **orquestador** y cuáles corresponden a cada agente especializado.
- Cómo representar el **enrutamiento** de intenciones sin mezclar responsabilidades.
- Cómo describir las **entradas y salidas conceptuales** de una derivación.
- Cómo detectar casos ambiguos, solicitudes mixtas, incidencias sensibles y derivación a una persona.

## Estructura

| Ruta | Responsabilidad |
|---|---|
| `AGENTS.md` | Reglas de trabajo de Codex sobre estos archivos. |
| `agentes/orquestador.md` | Instrucciones conceptuales para clasificar y decidir rutas. |
| `agentes/cuentas.md` | Alcance informativo de cuentas. |
| `agentes/prestamos.md` | Alcance informativo de préstamos. |
| `agentes/tarjetas.md` | Alcance informativo de tarjetas. |
| `flujos/enrutamiento.mmd` | Diagrama Mermaid del árbol de enrutamiento. |
| `evaluaciones/casos-enrutamiento.md` | Mensajes sintéticos y destinos esperados. |

## Rutas de diseño

- `CUENTAS`: dudas generales de cuentas.
- `PRESTAMOS`: dudas generales de préstamos.
- `TARJETAS`: dudas generales de tarjetas.
- `CANAL_SEGURO`: fraude, pérdida, robo, acceso a operaciones o información sensible.
- `HUMANO`: solicitud de persona o ambigüedad persistente.

Las etiquetas son convenciones documentales de esta práctica. **No hay invocaciones a APIs, transferencias reales, colas, herramientas ni base de datos.**

## Orden recomendado

Leer `AGENTS.md` → orquestador → agentes especializados → Mermaid → casos de enrutamiento. Comprobar que cada ruta tiene destino y que ningún agente afirma haber realizado operaciones.

No se requiere Git ni ejecutar software.
