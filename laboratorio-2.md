Grúa Robótica Controlada

Descripción general

Este proyecto consiste en el diseño e implementación de una grúa robótica de sobremesa con 2 grados de libertad, controlada mediante un microcontrolador ESP32. El sistema permite operar la grúa de forma manual usando potenciometros, además de ejecutar movimientos automáticos mediante interrupciones.

El objetivo principal es simular el funcionamiento de una grúa real, integrando control analógico, procesamiento digital y actuadores.

Objetivos
* Implementar control manual usando entradas analógicas.
* Controlar servomotores mediante señales PWM.
* Usar interrupciones para ejecutar acciones automáticas.
* Diseñar un sistema interactivo con retroalimentación visual y sonora.

Componentes del sistema

* Entradas
2 potenciómetros:
Rotación de la base
Elevación del brazo
2 pulsadores con interrupción

* Procesamiento
Microcontrolador ESP32
Conversión ADC (10 y 12 bits)
Generación de PWM para servos
Manejo de interrupciones
Lógica de estados (modo manual / automático)

* Salidas
2 servomotores:
Base
Brazo
LED verde (modo manual)
LED rojo (modo automático)
Buzzer (alerta sonora)

* Funcionamiento del sistema
1. Modo manual

El usuario controla la grúa mediante los potenciómetros.
El ESP32 lee las señales analógicas y las convierte en PWM para mover los servos en tiempo real.
El LED verde indica que el sistema está en este modo.

2. Modo automático (retorno)

Al presionar un pulsador:

Se desactiva el control manual
La grúa regresa a su posición inicial
Se activa el LED rojo y el buzzer

3. Modo automático (secuencia)

Al presionar el segundo pulsador:

Se ejecuta una rutina de movimientos predefinidos
Al finalizar, vuelve al estado anterior


* Lógica del sistema

El sistema funciona mediante:

Lectura continua de entradas analógicas
Conversión de valores a ángulos
Uso de interrupciones para cambiar de estado
Variables de control (flags) para definir el modo activo

* Conclusión

El proyecto integra conceptos de electrónica digital como:

ADC
PWM
interrupciones
control de actuadores

Logrando un sistema interactivo, funcional y cercano a aplicaciones reales industriales.