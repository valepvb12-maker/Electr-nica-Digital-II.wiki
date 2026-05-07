# Trabajo 4 - Juego Dodger con ESP32

## Descripción general
Este proyecto consiste en el desarrollo de un videojuego utilizando una ESP32, una pantalla OLED, botones, buzzer y un led.

El juego permite controlar un personaje que debe esquivar obstáculos que aparecen en pantalla. Además, cuenta con diferentes modos de juego, sonidos y aumento progresivo de dificultad.

---

# Objetivo
Desarrollar un videojuego interactivo utilizando la ESP32, aplicando conceptos de programación, control de estados, manejo de entradas y salidas digitales, temporización y visualización gráfica en una pantalla OLED.

---

# Metodología

## Control del jugador
El movimiento del jugador se realiza mediante botones configurados como entradas pull-up. El personaje puede desplazarse verticalmente dentro de los límites de la pantalla.

## Generación de obstáculos
Los obstáculos aparecen de manera aleatoria y se desplazan hacia la izquierda de la pantalla. La velocidad y frecuencia de aparición aumentan con el tiempo.

## Modos de juego
Se implementaron tres modos de juego:

- Clásico
- Tiempo
- Hardcore

Cada modo modifica la dificultad y comportamiento general del juego.

## Sistema de disparos
En el modo hardcore se agregaron disparos que permiten destruir obstáculos y aumentar el puntaje.

## Detección de colisiones
El sistema detecta colisiones entre el jugador y los obstáculos, finalizando la partida cuando ocurre un choque.

## Visualización
Toda la información del juego se muestra en tiempo real mediante la pantalla OLED, incluyendo jugador, obstáculos, puntaje y tiempo.

## Sonido
Se utilizó un buzzer para generar sonidos durante diferentes acciones del juego, como disparos, selección de opciones y colisiones.

---

# Resultados
Se logró desarrollar un juego funcional en ESP32 con diferentes modos de juego, obstáculos dinámicos, sonidos y aumento progresivo de dificultad.

El sistema responde en tiempo real y permite la interacción mediante botones y visualización gráfica en pantalla OLED.

---

# Conclusiones
El proyecto permitió aplicar conceptos de programación en tiempo real, manejo de pantallas OLED, control de entradas digitales y organización de código mediante funciones y estados.

También se evidenció la importancia de estructurar correctamente el programa para facilitar su funcionamiento y mantenimiento.

---

# Evidencia
Las imágenes y videos del montaje y funcionamiento del sistema se encuentran disponibles en el repositorio del proyecto.