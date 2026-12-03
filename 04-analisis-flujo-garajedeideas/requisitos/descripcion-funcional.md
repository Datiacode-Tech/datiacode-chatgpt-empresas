# Descripción funcional provisional — NO APROBADA

Este documento no contiene requisitos de negocio validados. Resume el caso gráfico suministrado para que los alumnos puedan plantear preguntas y comprobar decisiones.

## Contexto representado
Un usuario accede a Blue, expresa interés por contratar una suscripción y responde o considera preguntas sobre tipo, número de personas, duración y preferencias. Se muestran decisiones sobre atención especializada, disponibilidad para el perfil y suscripción activa, además de opciones básica, avanzada, alternativas y comparativa. Puede aparecer un handoff a asistencia humana.

## Preguntas para negocio / UX / Data

| ID | Aspecto | Pregunta pendiente | Responsable por confirmar |
|---|---|---|---|
| Q-01 | Recogida | ¿Qué preguntas son obligatorias y cuáles son opcionales? | UX / Negocio |
| Q-02 | Atención especializada | ¿Qué condiciones activan la atención especializada y cómo se gestiona? | Negocio / Data |
| Q-03 | Disponibilidad | ¿Qué fuente valida la disponibilidad según perfil? | Negocio / Data |
| Q-04 | Suscripción activa | ¿Qué rutas exactas siguen el sí y el no? | UX / Negocio |
| Q-05 | Comparativa | ¿Qué atributos y fuentes permiten comparar opciones? | Negocio / UX |
| Q-06 | Retornos | ¿Desde qué nodos se vuelve a mostrar opciones? | UX |
| Q-07 | Handoff | ¿Qué información y contexto se transferirían al equipo humano? | Data / Negocio |
| Q-08 | Restricciones | ¿Qué controles legales, de privacidad o seguridad corresponden? | Legal / Seguridad |
| Q-09 | Componentes | ¿Qué chips, links, botones o tablas deben representarse en el entregable? | UX / Diseño |
| Q-10 | Finalización | ¿Navegar a la sección de suscripciones concluye este flujo? | UX / Producto |
| Q-11 | No elección | ¿Qué ocurre si el usuario no selecciona ninguna opción? | UX / Negocio |
| Q-12 | Accesibilidad | ¿Cuáles son las alternativas textuales y los requisitos de lectura de componentes? | UX / Accesibilidad |

## Criterios de revisión propuestos (no normativa)
- Poder seguir un camino desde entrada hasta salida, o identificarlo explícitamente como pendiente.
- Etiquetar decisiones y rutas; no interpretar colores sin consultar la leyenda.
- Diferenciar mensaje del asistente, acción del usuario, comprobación y componente visual.
- Registrar preguntas abiertas sin convertir hipótesis en requisitos.
- No confundir mostrar una opción o navegar a una sección con suscribir o contratar realmente.
