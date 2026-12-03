# Inventario textual del diagrama ficticio de Victoria

Fuente visual: `Diagrama de flujo - ficticio.pdf` / `.svg`, compartido por Victoria (Garaje de Ideas, 1 de diciembre de 2026). Esta transcripción de trabajo **no sustituye** el diagrama; las líneas y flechas pueden ser más complejas que esta enumeración.

## Elementos claramente visibles (OBSERVADO)

### Inicio y recogida de preferencias
- «Usuario accede a Blue».
- «Blue saluda al usuario. (Mensaje y chips de bienvenida)».
- «Usuario expresa que quiere contratar una suscripción».
- Bloque de preguntas: «¿Qué tipo de suscripción busca?», «¿Para cuántas personas?», «¿Qué duración prefiere?» y «¿Tiene alguna preferencia o necesidad especial?».

### Decisiones representadas mediante rombos
- «¿La solicitud requiere atención especializada?».
- «¿La suscripción está disponible para el perfil del usuario?».
- «¿Ya tiene una suscripción activa?».
- «¿Busca básica o avanzada?».

### Mensajes y opciones
- «Handoff Asistencia Humana».
- «El asistente muestra cómo consultar las opciones de suscripción» y «Link a Ver opciones de suscripción».
- «El asistente muestra la opción que mejor encaja con lo que busca».
- «El asistente presenta otras opciones disponibles».
- «El asistente muestra información sobre la opción que mejor se ajusta a las preferencias del usuario».
- «El usuario no elige ninguna de las opciones».
- «El usuario elige la suscripción básica» → mensaje con indicaciones de acceso a la suscripción básica → «Acceso a la sección de suscripciones».
- «El usuario elige la suscripción avanzada» → explicación de pasos y opciones, «Resumen de la suscripción» y «Botón para continuar» → «Acceso a la sección de suscripciones».
- «El usuario elige otra opción de suscripción» → información para continuar, «Resumen de la suscripción» y «Botón para continuar» → «Acceso a la sección de suscripciones».
- «El usuario quiere comparar dos o más opciones de suscripción» → «El asistente muestra una tabla comparativa» / «Tabla comparativa».

### Leyenda visual
- El diagrama distingue visualmente acceso, mensajes de Blue, comportamiento del usuario, comprobaciones del agente, condiciones, componentes visuales, rutas SÍ/NO, dudas, posibles desviaciones, casos de uso, comunicación, continuación y handoff.
- Existen **flechas de retorno** desde algunos recorridos al área de opciones. Conviene revisar visualmente dónde empieza y termina cada una.

## No deducir sin confirmación (POR VALIDAR)
- Si las preguntas del bloque inicial son obligatorias, opcionales, secuenciales o dinámicas.
- El **orden exacto** y la precedencia entre los rombos: atención especializada, disponibilidad y suscripción activa.
- El significado y destino exactos de las salidas sí/no en todos los rombos; una flecha gráfica no basta para deducir una regla de negocio.
- Qué datos permiten decidir elegibilidad/disponibilidad para un perfil; no hay catálogo o API en este proyecto.
- Cuándo y cómo se realiza el handoff humano, qué contexto se transfiere y qué se muestra al usuario.
- Qué significa «no elige ninguna opción» y a qué punto retorna.
- Si el «Acceso a la sección de suscripciones» es únicamente navegación (parece serlo) o si hay otras acciones posteriores fuera del diagrama.
- Qué comprobaciones legales, de seguridad o accesibilidad exige la organización: el ejemplo no las formaliza.
- Qué criterios definen «mejor opción» o qué datos permiten construir una tabla comparativa.

## Uso recomendado
Selecciona un tramo verificable (inicio → recogida de preferencias → una decisión → una salida). Antes de dibujarlo en Mermaid, formula preguntas y registra en `requisitos/descripcion-funcional.md` las respuestas que el equipo **apruebe**. En esta práctica no modifiques el documento original de preguntas: conserva las respuestas como notas o resultados pendientes de validación.
