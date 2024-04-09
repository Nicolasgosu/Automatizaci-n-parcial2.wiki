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
## Validación
a continuación, se puede observar la validación del HMI en Codesys:


[![image](https://github.com/Nicolasgosu/Automatizaci-n-parcial2/blob/main/miniatura_Codesys.webp)](https://youtu.be/i72kwncpTdo)


y aquí el prototipo físico en funcionamiento



https://github.com/Nicolasgosu/Automatizaci-n-parcial2/assets/71670329/8d5e3ee8-9512-4749-aacb-a001add4929c


