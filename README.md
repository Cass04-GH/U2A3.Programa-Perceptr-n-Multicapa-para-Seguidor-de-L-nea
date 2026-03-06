# U2A3 - Robot Seguidor de Línea con MLP

## Descripción

Este proyecto implementa un robot seguidor de línea utilizando un modelo de Inteligencia Artificial basado en un **Perceptrón Multicapa (MLP)**.

El robot utiliza tres sensores de línea para detectar la posición relativa de la trayectoria y dos motores diferenciales para ajustar su movimiento. Las lecturas de los sensores son procesadas por una red neuronal que genera las velocidades de los motores.

El sistema fue simulado en **Proteus** y ejecutado en un **Arduino**.

---

# Arquitectura del Modelo

El modelo implementado es una red neuronal **MLP (Multi Layer Perceptron)** con la siguiente arquitectura:

Entrada:  
3 neuronas  
- Sensor izquierdo  
- Sensor central  
- Sensor derecho  

Capa oculta:  
4 neuronas  

Salida:  
2 neuronas  
- Motor izquierdo  
- Motor derecho  

## Link de simulacion
https://drive.google.com/file/d/1l1Gh1FGfTYHVq8jcUv_6wzqB7YUAOtIQ/view?usp=drivesdk
