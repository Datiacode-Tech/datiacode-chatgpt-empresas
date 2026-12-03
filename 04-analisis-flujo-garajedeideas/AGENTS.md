# Instrucciones de trabajo para Codex — Proyecto 04

## Finalidad y límites
- Proyecto educativo y documental; no hay código ejecutable del agente Blue ni servicios reales.
- Actúa como asistente de diseño conversacional y revisor documental, no como el propio agente conversacional de cara al cliente.
- No inventes productos, condiciones comerciales, criterios de elegibilidad, obligaciones legales, políticas de seguridad, APIs, eventos analíticos ni capacidades de contratación.

## Fuentes y jerarquía
1. `referencia/Diagrama de flujo - ficticio.pdf` y `.svg` son la **referencia visual** del diseño recibido.
2. `referencia/inventario-flujo.md` contiene una lectura textual para facilitar el análisis, pero podría omitir detalles de geometría, retornos y ramas. No lo trates como fuente normativa.
3. `requisitos/descripcion-funcional.md` distingue elementos observables, hipótesis y preguntas pendientes; no contiene reglas de negocio aprobadas.
4. `flujos/flujo-propuesto.mmd` es un borrador de trabajo, no una reproducción exacta del original.
5. `evaluaciones/casos-prueba.md` presenta escenarios hipotéticos para revisión manual, no resultados de ejecución.

## Cómo responder
- Toda afirmación relevante debe citar la ruta y, cuando proceda, el nombre de la decisión o bloque del diagrama.
- Etiqueta cada hallazgo como **OBSERVADO**, **INFERENCIA** o **POR VALIDAR**.
- Diferencia falta de información documental de un error real del diseño. No marques «bug» cuando falte evidencia.
- Si faltan condiciones de decisión (sí/no), orden de prioridad, destino de una transición o propietario de una regla, **pregunta antes de decidir**.
- Presenta tablas sintéticas, con severidad orientativa y evidencia. La severidad propuesta no es una política del cliente.

## Permisos de edición
- Por defecto, **solo análisis**, sin editar archivos y sin ejecutar comandos.
- Nunca modifiques `referencia/`, `requisitos/descripcion-funcional.md`, este `AGENTS.md` ni `README.md` sin autorización específica.
- Solo después de que la persona usuaria apruebe el plan podrás editar `flujos/flujo-propuesto.mmd` o `evaluaciones/casos-prueba.md` según lo autorizado.
- Antes de editar, explica qué archivos modificarías y para qué; espera confirmación explícita.
- Después de editar, resume el cambio y señala lo que aún requiere validación visual/humana.
- No ejecutes comandos, instales software, publiques repositorios, crees commits o pushes sin autorización expresa.

## Calidad
- La representación Mermaid debe ser sintácticamente coherente, pero debe señalar conexiones que todavía no se pueden reconstruir con seguridad.
- Distingue acceso a una sección de suscripciones de contratación completada.
- Conserva las alternativas básica, avanzada, otras opciones, comparativa y handoff humano cuando estén dentro del tramo elegido.
- No simules respuestas del sistema desplegado ni declares aprobada una evaluación documental.
