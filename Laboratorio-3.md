Trabajo 3 - Sistema avanzado de medición de reflejos

Descripción general

Este proyecto implementa un sistema de adquisición de señal biomédica utilizando un microcontrolador ESP32.

El sistema permite capturar una señal analógica proveniente de un sensor ECG, convertirla a formato digital mediante el ADC interno y aplicar diferentes técnicas de filtrado digital para mejorar su calidad.

Objetivo

Desarrollar un sistema capaz de adquirir, procesar y visualizar una señal biomédica en tiempo real, integrando conceptos de conversión analógica-digital, frecuencia de muestreo y procesamiento digital de señales.

Metodología

Adquisición de señal

Se utiliza el ADC del ESP32 configurado a 12 bits para capturar la señal analógica del sensor ECG, obteniendo valores digitales entre 0 y 4095.

Frecuencia de muestreo

Se establece una frecuencia de muestreo de 200 Hz, lo que permite cumplir con el criterio de Nyquist para señales biomédicas como el ECG.

Filtrado digital

Se implementan tres tipos de filtros:

Filtro de promedio móvil: suaviza la señal mediante el promedio de varias muestras.
Filtro de mediana: elimina picos de ruido.
Filtro exponencial (IIR): combina valores actuales y anteriores para reducir fluctuaciones.
Los filtros pueden activarse individualmente o en cascada.

Procesamiento

Los datos adquiridos son procesados en tiempo real, aplicando los filtros seleccionados y permitiendo comparar la señal cruda con la señal filtrada.

Resultados

Se obtuvo una señal ECG más limpia y estable gracias al uso de filtros digitales. Además, se logró identificar los picos correspondientes a los latidos del corazón mediante un sistema de detección basado en umbral.

Conclusiones

El proyecto permitió integrar conceptos fundamentales de electrónica digital y procesamiento de señales, logrando un sistema funcional de medición biomédica en tiempo real.

Se evidenció la importancia del filtrado digital para mejorar la calidad de las señales adquiridas y facilitar su análisis.
