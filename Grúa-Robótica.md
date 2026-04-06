# Grúa Robótica

## Descripción general
Este proyecto consiste en una grúa robótica de sobremesa controlada mediante un ESP32. El sistema permite manipular dos grados de libertad utilizando potenciómetros, simulando el control manual de una grúa real.

Además, incorpora modos automáticos mediante interrupciones que permiten ejecutar acciones predefinidas.

## Objetivo
Desarrollar un sistema embebido que integre entradas analógicas, control de actuadores y manejo de interrupciones en tiempo real.

## Funcionamiento general
El sistema cuenta con dos modos principales:

- Modo manual: control directo mediante potenciómetros.
- Modo automático: ejecución de rutinas al presionar pulsadores.

Durante el modo automático, el sistema desactiva el control manual, ejecuta una secuencia y luego retorna al estado inicial.

## Implementación
Se utilizó un ESP32 para la lectura de señales analógicas mediante ADC y el control de servomotores mediante PWM.

También se implementó antirrebote por software y manejo de interrupciones para mejorar la estabilidad del sistema.

## Resultados
Se obtuvo un sistema funcional capaz de alternar entre control manual y automático, con respuesta adecuada en tiempo real.

## Evidencia
(agrega aquí imágenes pegándolas)