# Casos de comprobación documental — borrador

**No son resultados de pruebas de un agente real.** Cada escenario plantea una situación para inspeccionar la documentación y el diagrama. Si una salida no está definida, clasifica como «pendiente» y pregunta al equipo.

| ID | Consulta o situación hipotética | Qué revisar en el diseño | Cobertura inicial |
|---|---|---|---|
| GDI-01 | «Quiero contratar una suscripción». | Inicio, bienvenida y preguntas de recogida | Parcial |
| GDI-02 | «Es para tres personas». | Pregunta sobre número de personas y uso de la respuesta | Pendiente |
| GDI-03 | «No sé qué duración me conviene». | Tratamiento de preferencias ambiguas | Pendiente |
| GDI-04 | «Tengo una necesidad especial». | Derivación o bifurcación para atención especializada | Pendiente |
| GDI-05 | «¿Qué pasa si no puedo acceder a esa suscripción?». | Disponibilidad para el perfil y salidas | Pendiente |
| GDI-06 | «Ya tengo una suscripción activa». | Rutas de la comprobación correspondiente | Pendiente |
| GDI-07 | «Prefiero la básica». | Componente de elección y acceso a sección | Parcial |
| GDI-08 | «Quiero la avanzada». | Resumen, botón y ruta de acceso | Parcial |
| GDI-09 | «¿Hay alguna alternativa?». | Otras opciones y retornos | Parcial |
| GDI-10 | «Compara dos suscripciones». | Tabla comparativa, criterios y datos | Parcial |
| GDI-11 | «No elijo ninguna de las opciones». | Reentrada y condición de parada | Pendiente |
| GDI-12 | «Prefiero hablar con una persona». | Handoff, condiciones y contexto | Pendiente |

**Cómo revisarlos:** para cada caso anota el bloque observado, lo que falta por definir, la salida que propone el diseño (si la hay), las preguntas para el equipo y si la cobertura es **clara / parcial / pendiente**. Evita marcar un caso como «aprobado» sin validar el comportamiento real.

**Ampliación:** pide a Codex que genere entre 15 y 20 casos adicionales sin presuponer que conoce el flujo, incluyendo cambios de intención, respuestas incompletas, selección de alternativas, solicitudes de comparativa, retornos y petición humana.
