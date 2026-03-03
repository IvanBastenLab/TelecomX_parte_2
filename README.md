Se desarrollaron modelos predictivos capaces de prever qué clientes tienen mayor probabilidad de cancelar sus servicios.

Objetivos del Desafío

Se prepararon los datos para el modelado (tratamiento, codificación, normalización).

Se realizo análisis de correlación y selección de variables.

Se hicieron 2 modelos de clasificación.

Se evaluo el rendimiento de los modelos con métricas.

Interpretacion de los resultados, incluyendo la importancia de las variables.

Se concluyo una estratégica señalando los principales factores que influyen en la cancelación.



Funcionamiento

✅ Preprocesamiento de datos para Machine Learning
✅ Construcción y evaluación de modelos predictivos
✅ Interpretación de resultados y entrega de insights
✅ Comunicación técnica con enfoque estratégico

#*Informe de Predicción de Cancelación de Clientes*
##1. Modelos evaluados

Regresión Logística (con normalización)

• 	Métricas equilibradas en precisión y recall.

• 	Menor riesgo de overfitting, pero puede subestimar relaciones no lineales.

• 	Transparente: permite interpretar coeficientes y dirección del impacto de cada variable.

Árbol de Decisión
• 	Captura relaciones no lineales y reglas complejas.

• 	Riesgo de overfitting si no se controla la profundidad.

• 	Fácil de visualizar, pero menos estable en generalización.

• 	Random Forest (modelo adicional)

• 	Mejora la robustez frente al overfitting.

• 	Proporciona importancias de variables más confiables.

• 	Buen balance entre precisión y recall, con capacidad de manejar interacciones.


2. Variables más relevantes
Regresión Logística (coeficientes)

• 	Tiempo con la empresa: coeficiente negativo → mayor antigüedad reduce la probabilidad de cancelación.

• 	Costo de envío: coeficiente positivo → costos altos incrementan la probabilidad de cancelación.

• 	Satisfacción del cliente (ratings): coeficiente negativo → mayor satisfacción reduce cancelación.

• 	Ingresos del cliente: coeficiente positivo → ciertos segmentos de ingresos muestran mayor propensión a cancelar (posible sensibilidad al precio).
Random Forest (importancia de variables)

• 	Satisfacción del cliente: la variable más influyente en la predicción.

• 	Costo de envío: segunda más importante, afecta directamente la decisión de cancelar.

• 	Frecuencia de compras: clientes con baja frecuencia tienen mayor riesgo de cancelar.

• 	Tiempo con la empresa: también relevante, aunque menos que en la regresión logística.


3. Comparación de desempeño

• 	Regresión Logística: mejor para explicar y comunicar resultados a stakeholders.

• 	Random Forest: mejor desempeño predictivo, captura relaciones complejas y ofrece mayor precisión en la clasificación.

• 	Árbol de Decisión: útil como modelo base, pero mostró señales de overfitting si no se ajustan parámetros.


4. Análisis crítico

• 	Overfitting: detectado en el Árbol de Decisión, causado por alta complejidad. Ajustes recomendados: limitar , usar poda, o aumentar datos de entrenamiento.

• 	Underfitting: posible en la Regresión Logística si las relaciones no son lineales. Ajustes recomendados: incluir interacciones entre variables o probar modelos más complejos.

• 	Random Forest: balancea ambos problemas, siendo el modelo más robusto en este caso.


5. Estrategias de retención basadas en resultados
1. Reducir costos de envío: ofrecer envíos gratuitos o descuentos en segmentos sensibles al precio.

2. Mejorar la satisfacción del cliente: invertir en atención al cliente, calidad del producto y experiencia de compra.
3. Programas de fidelización: recompensar la antigüedad y frecuencia de compra con beneficios exclusivos.
4. Segmentación inteligente: identificar clientes con baja frecuencia o ingresos específicos y aplicar campañas personalizadas.
5. Intervenciones tempranas: usar el modelo predictivo para detectar clientes en riesgo y ofrecer incentivos antes de que cancelen.


Conclusión:

El Random Forest se posiciona como el modelo más sólido para predecir cancelaciones, mientras que la Regresión Logística aporta claridad interpretativa. 
Los factores clave son satisfacción del cliente, costos de envío, frecuencia de compras y antigüedad con la empresa. 
Las estrategias de retención deben enfocarse en mejorar la experiencia del cliente y reducir barreras económicas.

Tecnologias utilizadas
Google Colab
