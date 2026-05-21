**1. Introducción**

Este proyecto consiste en el desarrollo de un sistema IoT basado en ESP32 capaz de monitorear variables ambientales y detectar movimiento en tiempo real.

El sistema integra sensores de temperatura, humedad y aceleración, permitiendo supervisión local mediante un servidor web y monitoreo remoto utilizando Telegram.

Además, se implementó un sistema de alertas multimodal que permite notificar condiciones anormales de manera visual, sonora y remota.

**2. Objetivo del proyecto**

Diseñar e implementar un sistema de monitoreo utilizando ESP32 que permita adquirir datos ambientales y detectar movimiento, ofreciendo visualización y notificación en tiempo real.

**3. Características principales**

* Monitoreo de temperatura.
* Monitoreo de humedad relativa.
* Detección de movimiento.
* Comunicación Wi-Fi.
* Servidor web embebido.
* Integración con Telegram.
* Alertas automáticas.
* Sistema de buzzer.
* Supervisión remota.


**4. Hardware utilizado**

ESP32

Microcontrolador principal encargado del procesamiento de datos, manejo de sensores y comunicación Wi-Fi.


Sensor DHT11/DHT22

Utilizado para medir:

Temperatura
Humedad relativa
Sensor MPU6050

Sensor acelerómetro y giroscopio utilizado para detectar movimiento y cambios de posición.

Buzzer

Permite generar alertas sonoras cuando ocurre una condición crítica.

Pulsador

Utilizado como botón de interacción o control del sistema.

**5. Software utilizado**

* MicroPython
* Thonny IDE
* Telegram Bot API
* Librerías Wi-Fi
* Librerías I2C
* Librería SSD1306 (si se utilizó OLED)
* Librería MPU6050

**6. Arquitectura del sistema**

El sistema funciona mediante la adquisición continua de datos de sensores conectados al ESP32.

Los datos son:

* Procesados por el microcontrolador.
* Mostrados en el servidor web.
* Enviados mediante Telegram.
* Evaluados para activar alertas.

**7. Funcionamiento general**

Inicialización

* El ESP32 inicia automáticamente.
* Se conecta a la red Wi-Fi.
* Se inicializan los sensores.
* Se inicia el servidor web.
* Se habilita el bot de Telegram.

Monitoreo continuo

El sistema realiza lectura constante de:

* Temperatura
* Humedad
* Movimiento

Evaluación de condiciones

Las variables son comparadas con umbrales definidos para detectar condiciones anormales.


Activación de alertas

Cuando una variable supera el límite establecido:

Se activa el buzzer.
Se muestra una alerta web.
Se envía un mensaje por Telegram.


**8. Comunicación**

* Comunicación Wi-Fi
Permite conectar el ESP32 a internet y habilitar el monitoreo remoto.

Servidor web: 
Muestra en tiempo real

Temperatura
Humedad
Estado del movimiento
Estado de alarmas
Telegram

El usuario puede:

Consultar variables.
Recibir alertas.
Supervisar el sistema remotamente.


**9. Interfaz de usuario**

La interfaz fue diseñada para facilitar la interacción y supervisión del sistema.

* Interfaz web

Permite visualizar:

Variables ambientales
Estado del sistema
Alarmas activas

* Interfaz Telegram

Permite interacción remota mediante comandos simples.

Ejemplos:

Consultar temperatura
Consultar humedad
Consultar movimiento


**10. Sistema de alertas**

 Alertas ambientales
* Temperatura alta
* Temperatura baja
* Humedad alta
* Humedad baja

 Alertas de movimiento
* Movimiento detectado
* Movimiento brusco

Tipos de alerta
* Visual
Mostrada en el servidor web.

* Sonora
Generada por el buzzer.

* Remota
Enviada mediante Telegram.


**11. Estructura del código**

El programa se divide en módulos encargados de:

Configuración Wi-Fi
Lectura de sensores
Comunicación Telegram
Servidor web
Manejo de alertas
Procesamiento del MPU6050


**12. Resultados obtenidos**

Se logró implementar correctamente un sistema funcional de monitoreo y supervisión remota utilizando ESP32.

El sistema permitió:

* Monitoreo en tiempo real.
* Visualización web.
* Detección de movimiento.
* Envío automático de alertas.