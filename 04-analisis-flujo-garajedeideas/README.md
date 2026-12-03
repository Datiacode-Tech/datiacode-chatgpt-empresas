# Proyecto 04 · Análisis de flujo de Garaje de Ideas

**Práctica documental de diseño conversacional con VS Code y Codex.**

## Objetivo
Analizar un diagrama ficticio compartido por Garaje de Ideas, identificar decisiones, retornos, componentes visuales y preguntas pendientes; construir con revisión humana una representación parcial en Mermaid; y elaborar casos de comprobación documental.

**El proyecto NO es una implementación de Blue, ni incluye un agente bancario ejecutable, ni integra sistemas reales.** No demuestra que exista un servicio o un proceso de contratación automatizado. La documentación se basa exclusivamente en el ejemplo proporcionado.

## Alcance del trabajo
1. Inspecciona la imagen de referencia (`referencia/Diagrama de flujo - ficticio.pdf` o `.svg`).
2. Lee `referencia/inventario-flujo.md` y `requisitos/descripcion-funcional.md`; separa observaciones y decisiones por confirmar.
3. Solicita a Codex un análisis documental **sin editar**.
4. Modela SOLO el tramo seleccionado; antes de escribir cambios, revisa el plan y autoriza explícitamente la edición de `flujos/flujo-propuesto.mmd`.
5. Revisa los casos de `evaluaciones/casos-prueba.md`, amplíalos y clasifica la cobertura como clara / parcial / pendiente.

## Material para el alumnado
La guía del alumno incluye cinco prompts de Codex, sus objetivos, verificaciones y entregables. La guía del formador añade una secuencia docente, preguntas y respuestas esperadas.

## Precaución al usar SVG y PDF con Codex
El SVG original representa el texto mediante trazados gráficos, por lo que su lectura como código SVG no garantiza que Codex pueda recuperar las etiquetas. El inventario Markdown es una transcripción de trabajo, **no una especificación aprobada ni una copia exhaustiva de las conexiones**. Contrasta cada conclusión con el diagrama visual.

## Entregables
- Inventario de hallazgos con distinción «observado / inferido / pendiente».
- Diagrama parcial Mermaid revisado y cambios visibles en VS Code.
- Matriz de casos de comprobación documental, con preguntas abiertas para negocio, diseño y Data.

No se necesitan datos personales de clientes ni llamadas a APIs. No edites las fuentes originales.
