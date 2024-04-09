# Parcial 2

## Contextualización
La empresa Lácteos Chía S.A. se dedica a la producción de productos derivados de la leche, 100% naturales, que comercializa en Chía.  Para el trienio 2023-2025, la empresa se ha propuesto aumentar su producción y competir en los mercados de Sabana Centro y Bogotá. Con este objetivo en mente, la empresa inició la automatización de los procesos dentro de la cadena de producción ubicada en Sopó, Cundinamarca. Para el año 2024, decidieron asignar un presupuesto específico para iniciar la automatización de su línea de etiquetado y codificación de cajas. Actualmente, este proceso se realiza de forma manual. Los operarios reciben las cajas provenientes del proceso de empaquetamiento de productos (Figura 1a). Un operario recoge cada caja y la coloca en una banda transportadora continua. Esta banda transportadora es activada manualmente por otro operario cada vez que termina de etiquetar y codificar una caja.  Para el etiquetado y codificación de, el operario dispone de un rollo con las etiquetas previamente codificadas e impresas. El operario despega la etiqueta del rollo y la pega en la parte superior de la caja (Figura 1b).  Posteriormente, activa nuevamente la banda transportadora y  procede con  la siguiente caja disponible. Finalmente, las cajas etiquetadas y codificadas pasan por un proceso de alistamiento y se despachan para su comercialización. Con la automatización, se busca aumentar la producción a 2000 lotes diario.

## Diseño
Tras analizar el problema Lo primero que hicimos fue buscar que soluciones ya se habían planteado para problemas similares, encontrando La etiquetadora [Weber® Alpha Compact](https://www.codepack.com/categoria/aplicadoras-de-etiquetas/) de la empresa  Codepack, la cual usamos como guía. Teniendo un ejemplo claro de la solución determinamos una lista de sensores y actuadores necesarios para su funcionamiento determinando necesarios: 
* Motores reductores 
* Sensor de proximidad (fc-51) 
* Cinta transportadora 
* Microcontrolador (Arduino que se usa como PLC) 
* Fuente de poder
* Controlador de motor l298 (que sirve de puente entre el Arduino y los motores que etiquetan)
* botones de inicio pausa
## Desarrollo e implementación
### Arduino y OpenPLC
Para el Arduino se creó el siguiente código en lógica Ladder

![Logica lader](https://github.com/Nicolasgosu/Automatizaci-n-parcial2/blob/main/logica%20lader%20p2.png)

el mismo consta de un Latch para permitir el inicio y la interrupción de la actividad utilizando el relé interno ir1 y una interfaz HMI que consta de 2 botones, la lectura del Sensor infrarrojo que determina cuando los motores de la etiquetadora deben funcionar y mientras este activado se movera la cinta transportadora. Las entradas y salidas están Dispuestas de acuerdo a la siguiente tabla:
| Variable | Ubicación | entrada o salida | pin de Arduino|
|----------|-----------|------------------|---------------|
| infrarrojo  | %IX0.0  | Entrada |    8     |
| Start | %IX0.1  | Entrada |    2     |
| Stop | %IX0.2  | Entrada |    3     |
| motorEtiquetadora| %IQ0.0  | salida |    4     |
| Transportadora| %IQ0.1  | salida |    7     |
| ir1| N/A  | interno |    N/A     |

mas información de las direcciones físicas de Arduino en OpenPLC [Aqui](https://autonomylogic.com/docs/2-4-physical-addressing/)

Durante el montaje no hubo mayor complicación:
![Evidencia montaje 1](https://github.com/Nicolasgosu/Automatizaci-n-parcial2/blob/main/WhatsApp%20Image%202024-04-09%20at%205.59.45%20AM%20(1).jpeg)
![Evidencia montaje 2](https://github.com/Nicolasgosu/Automatizaci-n-parcial2/blob/main/WhatsApp%20Image%202024-04-09%20at%205.59.45%20AM.jpeg)

### CodeSys
Para el Desarrollo en Codesys de la simulación y HMI animado inicialmente se iban a usar varios timers [TON](https://help.codesys.com/webapp/ton;product=codesys;version=3.5.11.0) para llevar el cambio entre estados, sin embargo, la salida de estos es de tipo TIME que es complicada de transformar en un tipo INT necesario para ["animar"](https://help.codesys.com/webapp/_visu_configure_rotation_and_translation;product=core_visualization;version=3.5.11.0) el HMI por lo que se optó por usar contadores [CTU](https://help.codesys.com/webapp/ctu;product=codesys;version=3.5.11.0) que funcionan con dicho tipo de variable y un reloj compuesto por un timer [TP](https://help.codesys.com/webapp/tp;product=codesys;version=3.5.11.0) que emite pulsos cada 16 ms.

La secuencia de acciones de La simulación es la siguiente

![diagrama_Acciones drawio](https://github.com/Nicolasgosu/Automatizaci-n-parcial2/assets/71670329/1b8c939a-0a74-4c4e-984d-8d0da47cb3bc)

## Validación
a continuación, se puede observar la validación del HMI en Codesys:


[![image](https://github.com/Nicolasgosu/Automatizaci-n-parcial2/blob/main/miniatura_Codesys.webp)](https://youtu.be/i72kwncpTdo)


y aquí el prototipo físico en funcionamiento



https://github.com/Nicolasgosu/Automatizaci-n-parcial2/assets/71670329/8d5e3ee8-9512-4749-aacb-a001add4929c


