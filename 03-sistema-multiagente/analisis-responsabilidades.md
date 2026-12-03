# Análisis de roles y responsabilidades

## Tabla de roles

| Componente | Rol | Capacidades | Restricciones | Relación con el orquestador |
|---|---|---|---|---|
| [Orquestador](agentes/orquestador.md) | Supervisor conceptual de clasificación y enrutamiento | Analiza el mensaje, el contexto mínimo, las aclaraciones y los alcances disponibles; selecciona una única ruta: `CUENTAS`, `PRESTAMOS`, `TARJETAS`, `CANAL_SEGURO`, `HUMANO` o `ACLARAR` | No ejecuta operaciones ni responde como especialista; no inventa rutas; debe priorizar seguridad y limitar las aclaraciones a dos | Decide el destino de cada consulta y conserva la decisión de ruta |
| [Cuentas](agentes/cuentas.md) | Especialista en conceptos generales de cuentas | Explica cuentas corrientes, saldo disponible, movimientos, transferencias, ingresos y domiciliaciones en términos generales | No consulta saldos o movimientos, no accede a datos de clientes, no abre cuentas ni ejecuta operaciones | Recibe consultas que el orquestador clasifica como `CUENTAS`; no puede invocar ni derivar a otros agentes |
| [Préstamos](agentes/prestamos.md) | Especialista en conceptos generales de préstamos | Explica principal, interés, plazo y cuota; distingue orientación conceptual de condiciones verificadas | No ofrece condiciones concretas sin documentación aprobada, no solicita datos sensibles, no evalúa solvencia ni aprueba o tramita préstamos | Recibe consultas clasificadas como `PRESTAMOS`; no realiza derivaciones técnicas |
| [Tarjetas](agentes/tarjetas.md) | Especialista en conceptos generales de tarjetas | Explica diferencias entre débito y crédito y conceptos generales de uso | No bloquea, activa, cancela ni reemite tarjetas; no consulta movimientos ni clientes; no solicita número completo, CVV, PIN o claves | Recibe consultas clasificadas como `TARJETAS`; las incidencias de robo, pérdida o fraude deben ser priorizadas por el orquestador hacia `CANAL_SEGURO` |

## Mapa de responsabilidades

```text
Consulta del usuario
        |
        v
  ORQUESTADOR
  - Clasifica la intención
  - Comprueba si hay riesgo o datos sensibles
  - Decide una única ruta
        |
        +--> CUENTAS
        |    Conceptos generales de cuentas
        |
        +--> PRESTAMOS
        |    Conceptos generales de financiación
        |
        +--> TARJETAS
        |    Conceptos generales de tarjetas
        |
        +--> CANAL_SEGURO
        |    Pérdida, robo, fraude, cargos no reconocidos
        |
        +--> HUMANO
        |    Atención personal o límite de aclaraciones alcanzado
        |
        `--> ACLARAR
             Intención desconocida o varias intenciones no sensibles
```

## Límites compartidos

- Ningún agente tiene acceso a datos reales de clientes, cuentas o tarjetas.
- Ningún agente ejecuta operaciones sobre productos reales.
- Los agentes especializados no realizan derivaciones técnicas entre sí.
- El orquestador es el único componente que decide el destino de la consulta.
- Las consultas sensibles no deben solicitar secretos y deben seguir la ruta segura definida por el orquestador.

## Fuentes

- [AGENTS.md](AGENTS.md)
- [agentes/orquestador.md](agentes/orquestador.md)
- [agentes/cuentas.md](agentes/cuentas.md)
- [agentes/prestamos.md](agentes/prestamos.md)
- [agentes/tarjetas.md](agentes/tarjetas.md)
