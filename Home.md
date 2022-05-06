* David Fernando Barragan
* Juan Diego Caicedo 

# Introducción:

El internet de las cosas o también conocido comúnmente como IoT, se basa en una red de dispositivos físicos que se conectan a internet y pueden interactuar dinámicamente con la red y otros dispositivos adicionales. Este concepto se ha convertido en una tendencia mundial y actualmente hay más de diez mil millones de dispositivos conectados alrededor del mundo y cada día, esta cifra sigue aumentando de manera exponencial.(2022) 

Por otro lado, Azure IoT es un servicio administrado hospedado en la nube que nos va permitir esta interacción entre una aplicación IoT y los dispositivos que se tengan conectados. Esta plataforma brinda amplias posibilidades, entre ellas el poder vincular cualquier tipo de dispositivo y a su vez las soluciones back-end que se dispongan para su funcionamiento. Dicho esto, en esta práctica nos adentraremos al mundo de esta plataforma, aprendiendo sus conceptos básicos y poder trabajar con el simulador en línea de Raspberry Pi y establecer una conexión a la nube mediante Azure IoT Hub.

## Objetivo

Conocer y aplicar los conceptos básicos del simulador en línea Raspberry Pi.
Crear un centro de IoT para posteriormente registrar un dispositivo que se ejecutará y permitirá enviar datos de los sensores a este.

## Elementos de la practica


## Sensor BME280

Sensor digital BME280 : Este sensor se caracteriza porque tiene la capacidad de integrar en un solo dispositivo sensores de presión atmosférica, temperatura y de humedad relativa, además lo hace con un excelente margen de precisión, bajo consumo energético y posee un formato ultra compacto.
Este tipo de sensor se suele usar para calcular la altitud con gran precisión, por lo que se utiliza normalmente en sistemas de Autopiloto de Drones (UAVs). También se emplea para monitorear el clima, para IoT, automatización del hogar, entre otras cosas.

A continuación presentamos sus especificaciones técnicas: 

Voltaje de Operación: 1.8V - 3.3V DC
Interfaz de comunicación: I2C o SPI (3.3V)
Rango de Presión: 300 a 1100 hPa (0.3-1.1bar)
Resolución: 0.16 Pa
Precisión absoluta: 1 hPa
Rango de Temperatura: -40°C a 85°C
Resolución de temperatura: 0.01°C
Precisión Temperatura: 1°C
Rango de Humedad Relativa: 0-100% RH
Precisión de HR: +-3%
Rango de altura medible: 0-9100 metros
Ultra-bajo consumo de energía
Completamente calibrado
Frecuencia de Muestreo: 157 Hz (máx.)


## Raspberry pi 3

Este es un ordenador de muy bajo coste y que tiene un formato compacto que se creó con el fin de brindar a cualquier persona la posibilidad de desarrollar prototipos informáticos, este es comúnmente utilizado en los procesos de formación de informática y electrónica en los centros educativos.

Todos los diseños de Raspberry Pi se basan en el hardware libre y habitualmente se utilizan también sistemas operativos libres basados en GNU/Linux. Su funcionamiento es el mismo que el que tiene un computador de mesa, debido a que posee los mismos componentes. Tiene un modelo de memoria RAM, dispone de varias salidas de video, algunas versiones poseen conector jack de 4 polos para la entrada y salida de audio, cuenta con lector de tarjetas y puertos USB. Las versiones más recientes incluso cuentan con conector Ethernet, tarjetas de Wifi y Bluetooth integradas. 

Entre las distintas aplicaciones se destacan el poder manejar un mundo del video juego Minecraft, crear sistemas destinados a videoconferencias, medir la calidad del aire, implementar sistemas de seguridad, entre muchas cosas más.

![image](https://user-images.githubusercontent.com/62405298/166979709-fd432cdd-0ea4-4a94-aab0-816180498c1b.png)

## Azure IoT Hub
El uso de Azure IoT nos permite crear la conexión con el simulador de Raspberry, permitiendo utilizar los servicios como estudiantes.

![image](https://user-images.githubusercontent.com/62405298/167039561-f8aa45cc-db2e-4c7a-b574-d60703755f59.png)


![image](https://user-images.githubusercontent.com/62405298/167039788-54e99738-4791-405f-90db-e4dca756fe9a.png)

![image](https://user-images.githubusercontent.com/62405298/167040010-c01345ad-a044-47f9-8b27-f28ee5496e96.png)

![image](https://user-images.githubusercontent.com/62405298/167040091-ee307365-bb9a-42b9-95e2-e0fd4c902100.png)

![image](https://user-images.githubusercontent.com/62405298/167040200-f5fe36a8-5756-4efa-8886-210997a2255f.png)

![image](https://user-images.githubusercontent.com/62405298/167041056-9a31d602-8860-43d0-834b-2f553b5b4944.png)

La creación de nuevo dispositivo permite el acceso a la nueva clave para implementar la conexión.

![image](https://user-images.githubusercontent.com/62405298/167042180-7ffb8bad-b5bb-4fbc-b444-dd49357fcc65.png)

![image](https://user-images.githubusercontent.com/62405298/167042312-b37504cf-73d8-4498-a204-f5456297d9ea.png)

![image](https://user-images.githubusercontent.com/62405298/167042419-65e01d67-85cc-432f-b68c-c718e6d8efbc.png)

Se copia y pega la clave principal en el simulador de Raspberry PI en la línea 15 entre los paréntesis cuadrados y con el apostrofe. Por ultimo se ejecuta el código en "RUN".

![image](https://user-images.githubusercontent.com/62405298/167043595-f058f950-461e-499c-afb4-ecce79d24153.png)
 
Se evidencian los mensajes de entrada a la nube de Azure, lo cual indica que la implementación fue realizada con éxito
![image](https://user-images.githubusercontent.com/62405298/167043859-37efc9bf-d203-4fb4-9df8-31a2c2b635d5.png)

### Sugerencias

Al momento de crear el nuevo dispositivo, si este no se permite crear por algún complemento de Azure, lo mejor es recargar la pagina y dirigirse al solucionador de problemas frecuentes de IoT en la plataforma de Azure.

En caso de que Raspberry Simulator no permita el uso de la contraseña, se recomienda verificar la clave y por ultimo usar el botón RESET del código del programa
## Referencias:

K. (2022, 22 abril). Conexión del simulador web de Raspberry Pi a Azure IoT Hub (Node.js). Microsoft Docs. Recuperado 5 de mayo de 2022, de https://docs.microsoft.com/es-es/azure/iot-hub/iot-hub-raspberry-pi-web-simulator-get-started 

Solé, R. (2021, 15 septiembre). Raspberry Pi: Crea proyectos DIY por muy poco dinero. Profesional Review. Recuperado 5 de mayo de 2022, de https://www.profesionalreview.com/2021/07/18/que-es-raspberry-pi/#:%7E:text=sobre%20Raspberry%20Pi-,Qu%C3%A9%20es%20Raspberry%20Pi,y%20electr%C3%B3nica%20en%20los%20colegios. 

Sensor de Presión, Temperatura y Humedad BME280. (s. f.). Naylamp Mechatronics - Perú. Recuperado 5 de mayo de 2022, de https://naylampmechatronics.com/sensores-posicion-inerciales-gps/357-sensor-de-presion-temperatura-y-humedad-bme280.html 

K. (2022, 27 abril). Conceptos de IoT y Azure IoT Hub. Microsoft Docs. Recuperado 5 de mayo de 2022, de https://docs.microsoft.com/es-es/azure/iot-hub/iot-concepts-and-iot-hub  

