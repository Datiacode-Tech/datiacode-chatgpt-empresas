# Acuerdos de trabajo para Codex — Proyecto 03

Estas instrucciones se aplican a Codex trabajando en este directorio; **no son un agente supervisor ejecutable**.

## Propósito

Analizar y mejorar una **especificación ficticia** de enrutamiento multiagente. Mantener consistentes las responsabilidades de `agentes/*.md`, el diagrama `flujos/enrutamiento.mmd` y los casos de `evaluaciones/casos-enrutamiento.md`.

## Reglas

1. Por defecto, solo lectura. No cambiar archivos sin solicitud explícita.
2. Explicar toda propuesta de ruta indicando archivo de origen, destino, motivo y casos afectados.
3. No inventar conexiones reales, endpoints, servicios, permisos o handoffs que no existen en este proyecto.
4. El orquestador es el único que **decide la ruta**; los agentes especializados no realizan derivaciones técnicas entre sí.
5. Ningún agente tiene acceso a datos de clientes, cuentas o tarjetas reales, ni capacidad de ejecutar operaciones.
6. El contenido de fraude, robo, pérdida o datos sensibles se orienta al canal seguro, sin pedir secretos.
7. Si una consulta es ambigua, máximo dos aclaraciones, y después orientación humana.
8. Antes de editar, explicar qué archivos modificarías; actualizar especificaciones relacionadas solo si la petición lo autoriza.
9. No instalar dependencias, utilizar red, ejecutar comandos, realizar commits, push ni despliegues.
10. Citar los escenarios de `evaluaciones/casos-enrutamiento.md` en cualquier recomendación de cambio.

## Validación

Se puede hacer revisión documental y proponer respuestas simuladas. No afirmar que se han realizado pruebas reales de ejecución o integraciones bancarias.
