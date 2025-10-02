# Decisiones de negocio basadas en datos.
Como analista en un e-commerce, priorizarás 9 hipótesis con ICE y RICE (explicando cambios) y luego limpiarás datos y analizarás un test A/B con orders y visits. Medirás conversión y ticket medio, detectarás outliers (percentiles), probarás significancia estadística y decidirás: ganador, sin diferencia o continuar.

# Parte 1: Priorización de hipótesis
Calculamos ICE (Impact × Confidence / Effort) y RICE (Reach × Impact × Confidence / Effort) para las 9 hipótesis.

Top ICE:
Descuentos por cumpleaños (ICE = 16.2)
Nuevos canales de tráfico (ICE ≈ 13.3)
Formulario de suscripción en páginas principales (ICE = 11.2)

Top RICE:
Formulario de suscripción (RICE = 112.0)
Bloques de recomendación de producto (RICE = 56.0)
Nuevos canales de tráfico (RICE = 40.0)
Aprendizaje: Al incluir el alcance, RICE mueve hipótesis con impacto más global hacia arriba en el ranking, incluso si su impacto individual o confianza era menor.

# Parte 2: Análisis del test A/B

Preparación:
Eliminamos usuarios que aparecían en ambos grupos y convertimos fechas.
Gráficos clave

Ingreso acumulado: B supera a A, con un pico muy marcado a mitad del experimento.
AOV acumulado: B mantiene un valor medio de pedido superior tras el día 18, pero sin significancia.
Diferencia relativa AOV: B llega a +50 % en su punto más alto.
Tasa de conversión diaria: B está consistentemente por encima de A.
Dispersión de pedidos por usuario y de revenue mostraron outliers, definidos en el 99 % de percentil.
Tests estadísticos

Conversión:
Raw: p = 0.0169 (< 0.05)
Filtrado: p = 0.0059 (< 0.05)
⇒ B convierte significativamente más.
AOV:
Raw: p = 0.4043 (> 0.05)
Filtrado: p = 0.7035 (> 0.05)
⇒ No hay evidencia de diferencia en el valor medio de pedido.


# Conclusiónes:
Haciendo balance:

Conversión
Raw: p = 0.0169 (< 0.05)

Filtrada (sin “power users” ni outliers): p = 0.0059 (< 0.05)
La tasa de conversión de B es significativamente mayor tanto en bruto como tras filtrar.
AOV (Average Order Value)

Raw: p = 0.4043 (> 0.05)

Filtrada: p = 0.7035 (> 0.05)
No hay evidencia estadística de diferencia en el valor medio de los pedidos.

Decisión y siguientes pasos:
1. Parar la prueba y desplegar la variante B como nueva experiencia por su mayor tasa de conversión, sin pérdida de valor medio de pedido.
2. Monitorizar de cerca métricas clave tras el lanzamiento (conversión, ingreso, AOV) y preparar alertas ante posibles regresiones.
3. Retomar la siguiente hipótesis priorizada (según RICE) para diseñar el próximo A/B test y continuar iterando.

# Comentario general (1ra Iteracion)
Hiciste un buen trabajo con las visualizaciones, los cálculos y los ejercicios propuestos los has resuelto muy bien planteando conclusiones claras sobre los resultados obtenidos en cada paso.
Planteaste muy buenas conclusiones en base a tus datos que es un punto importante que deben tener tus proyectos, como Data Analyst debes buscar apoyar en la toma de decisiones basadas en datos.

Saludos!



