# Trading

¿Una estrategia automática termina con más dinero que comprar y mantener el mismo activo, una vez descontados los costos? ¿Cuánto llega a perder en el camino?

Este proyecto busca responder ambas preguntas con experimentos reproducibles sobre acciones de EE. UU. y criptomonedas. Las memecoins tendrán un seguimiento separado para estudiar si sería posible vender al precio observado.

**Estado actual · Diseño inicial.** El repositorio contiene documentación. Todavía no hay un bot ejecutable, cuentas conectadas ni resultados. Todos los saldos y órdenes previstos son ficticios.

## Primera prueba propuesta

Empezaremos con **USD 100 virtuales** y datos horarios de BTC/USD. Compararemos una regla sencilla de medias móviles con dos alternativas que parten del mismo saldo y cubren el mismo periodo.

| Variante | Qué hace | Qué permite comprobar |
| --- | --- | --- |
| Efectivo | Conserva los USD 100 | Si hubo ganancia o pérdida en dólares |
| Comprar y mantener | Compra al inicio y vende al final | Qué habría pasado sin elegir momentos de entrada y salida |
| Estrategia | Compra y vende según cruces de medias | Si las decisiones compensan los costos adicionales |

Primero repetiremos la prueba sobre datos históricos. Después, con las reglas fijadas de antemano, observaremos **30 días de mercado en tiempo real** en simulación. El informe incluirá el saldo final neto, la peor caída desde un máximo y cada decisión tomada. Un mes sirve para descubrir fallos operativos y obtener una primera medición. Una ganancia aislada no demuestra rentabilidad futura.

## Plan de trabajo

| Etapa | Entregable | Cómo sabremos que funciona |
| --- | --- | --- |
| 1. Simulador local | Motor en Python, datos de prueba y reporte | El cálculo manual coincide con el programa, sin internet ni claves |
| 2. Validación histórica | Comparación de las tres variantes con datos reservados | Repetir el experimento reproduce operaciones, costos y saldos |
| 3. Mercado en tiempo real | Prueba de 30 días, registro en PostgreSQL y ejecución con Docker Compose | Un reinicio conserva el saldo y evita órdenes duplicadas |
| 4. Ampliación | Acciones, otros criptoactivos y observación de memecoins | Cada mercado tiene sus propios datos, horarios y supuestos de ejecución |
| 5. Evaluación de IA | Comparación de la misma estrategia con y sin filtro de IA | Se puede medir el aporte del filtro después de descontar su costo |

El panel web y las alertas de Telegram se incorporarán cuando el registro de operaciones sea confiable. Quedan fuera del alcance inicial el dinero real, las billeteras conectadas, el apalancamiento y los servicios de pago.

## Documentación

- [Protocolo del experimento](docs/experimento.md) · Reglas de entrada y salida, costos, controles y ejemplo de cálculo.
- [Diseño técnico y primera entrega](docs/arquitectura.md) · Componentes, datos, integraciones y pruebas de aceptación.

**Primer paso de desarrollo** — Construir un simulador local que lea un CSV de ejemplo, procese las velas en orden y genere un informe verificable. No hace falta abrir una cuenta para empezar.
