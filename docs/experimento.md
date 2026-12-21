# Protocolo del primer experimento

[Volver al proyecto](../README.md) · [Diseño técnico](arquitectura.md)

**Hipótesis.** Con los mismos USD 100 iniciales, una estrategia de cruces de medias termina con mayor saldo neto que comprar y mantener BTC/USD, sin sufrir una caída máxima mayor. Los parámetros siguientes son propuestas para probar el software. No se han optimizado ni validado.

## 1. Preparar los datos

- Usar velas de una hora de una misma fuente, con fechas en UTC. Cada vela resume los precios de apertura, máximo, mínimo y cierre de esa hora y su volumen.
- Guardar fuente, intervalo, fecha de descarga, versión del código, configuración y huella SHA-256 del archivo. Conservar los datos originales localmente.
- Reservar los últimos 30 días completos del histórico para evaluación. Usar un periodo anterior de al menos 60 días para desarrollo. Fijar las fechas antes de evaluar.
- Incluir 21 velas previas a cada periodo para calcular las medias iniciales. No contabilizar ganancias ni operaciones durante esa preparación.
- Detener el ensayo histórico si faltan horas, hay duplicados o algún precio es inválido. No rellenar huecos con información posterior.

## 2. Tomar decisiones

Cada variante tiene su propio saldo de USD 100. Se permiten fracciones de BTC, una posición como máximo, sin endeudamiento ni ventas en corto.

1. Al cierre de cada hora, calcular las medias aritméticas de los últimos 7 y 21 cierres completos.
2. **Entrada.** Si la media de 7 pasa de estar por debajo o igual a la de 21 a quedar por encima, y hay solo efectivo, programar una compra con el saldo disponible, incluidos los costos.
3. **Salida.** Si la de 7 pasa de estar por encima o igual a la de 21 a quedar por debajo, y hay una posición, programar su venta completa.
4. **Espera.** En los demás casos, registrar la decisión y conservar la posición. Una media rápida que ya empezó por encima de la lenta no cuenta como cruce.
5. Simular la orden en la apertura de la siguiente vela. Una señal detectada al cierre no puede ejecutarse retroactivamente a ese mismo precio. Si la primera cotización disponible en tiempo real llega después, registrar su precio y demora reales.
6. Al final del periodo, descartar entradas pendientes y valorar toda posición abierta como una venta al último cierre con costos. Identificar este cierre contable por separado.

La referencia de **comprar y mantener** compra en la primera apertura evaluada y liquida con el mismo criterio final. La de **efectivo** conserva USD 100 sin intereses. Ambas usan el mismo calendario que la estrategia.

## 3. Incluir los costos

Como punto de partida, aplicar una comisión hipotética de **0,10 %** y un ajuste desfavorable de precio de **0,05 %** en cada compra y cada venta. El ajuste aproxima la diferencia entre el precio observado y el obtenido. Son supuestos del ensayo, no tarifas de un proveedor.

| Cálculo | Fórmula |
| --- | --- |
| Precio de compra | apertura × 1,0005 |
| Cantidad comprada | efectivo disponible ÷ (precio de compra × 1,001) |
| Precio de venta | precio de referencia × 0,9995 |
| Efectivo recibido | cantidad × precio de venta × 0,999 |

**Caso de control.** Si el precio de referencia se mantiene en USD 100 tanto al comprar como al vender, empezar con USD 100 deja aproximadamente **USD 99,70**. Una estrategia puede acertar la dirección del mercado y aun así perder dinero si el movimiento es pequeño. Mantener precisión decimal en los cálculos y redondear solo al presentar.

Repetir la comparación con costos nulos y con ambos costos duplicados. Publicar los tres escenarios juntos. Si se usan ejecuciones simuladas de un proveedor, separar su resultado del ajuste local para evitar cobrar dos veces el mismo concepto.

## 4. Evaluar y decidir

| Indicador | Qué registrar |
| --- | --- |
| Resultado neto | Saldo final menos USD 100, en dólares y como porcentaje del saldo inicial |
| Caída máxima | Mayor descenso porcentual del patrimonio desde su máximo previo, incluyendo el saldo inicial y valorando posiciones abiertas a cada cierre |
| Diferencia frente a mantener | Rentabilidad neta de la estrategia menos la de comprar y mantener, en puntos porcentuales |
| Operaciones | Pares de compra y venta, porcentaje ganador después de costos, ganancia media y pérdida media |
| Calidad del ensayo | Horas esperadas y observadas, pausas, órdenes rechazadas y costos acumulados |

Si no se cerró ninguna operación, indicar que la tasa de aciertos no aplica. Si la estrategia pierde menos que mantener pero termina por debajo de USD 100, informar la pérdida absoluta.

Conservar el resultado aunque contradiga la hipótesis. Si se cambian las reglas después de ver el tramo reservado, registrar una versión nueva y validarla en otro periodo sin usar. Antes de iniciar los 30 días en tiempo real, verificar la contabilidad y los controles de reinicio del [plan técnico](arquitectura.md).

## 5. Seguimiento durante 30 días

Mantener las reglas fijas. Si falta una vela cerrada, se desconoce el estado de una orden o el saldo no cuadra, pausar nuevas órdenes y registrar el incidente. Reanudar solo al reconciliar los datos. No inventar ejecuciones durante una desconexión. Si quedan huecos sin resolver, marcar el informe como incompleto.

Al finalizar, guardar la comparación, la curva de patrimonio y el registro de decisiones. El siguiente paso será revisar errores y repetir en otros periodos. Ningún resultado habilita operaciones con dinero real.
