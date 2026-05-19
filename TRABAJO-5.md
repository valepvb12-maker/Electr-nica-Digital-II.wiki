# Trabajo 5 - Sistema de Monitoreo Biomédico con ESP32

## Descripción general

Este proyecto consiste en el desarrollo de un sistema de monitoreo biomédico utilizando un ESP32, sensores, buzzer, botón de pánico, servidor web y comunicación mediante Telegram.

El sistema permite monitorear temperatura, humedad y movimiento en tiempo real, además de generar alertas automáticas cuando los valores salen de los límites establecidos.

---

## Objetivo

Desarrollar un sistema de monitoreo utilizando ESP32, aplicando conceptos de adquisición de datos, comunicación WiFi, sensores, generación de alertas, servidor web y comunicación remota mediante Telegram.

---

## Metodología

### Lectura de temperatura y humedad

Se utilizó el sensor DHT22 para medir temperatura y humedad en tiempo real.

El sistema verifica constantemente si los valores se encuentran dentro de los umbrales definidos.

---

### Detección de movimiento

Se implementó el sensor MPU6050 para medir aceleración y detectar movimiento.

El sistema clasifica el estado en:

- Reposo
- Movimiento detectado
- Movimiento brusco

dependiendo del cambio en la aceleración.

---

### Sistema de alertas

El sistema genera diferentes tipos de alertas:

- Alerta de temperatura
- Alerta de humedad
- Alerta combinada
- Movimiento detectado
- Movimiento brusco
- Botón de pánico

Cada alerta activa el buzzer y envía notificaciones mediante Telegram.

---

### Comunicación WiFi

El ESP32 se conecta a una red WiFi para permitir:

- Comunicación con Telegram
- Creación del servidor web
- Monitoreo remoto

---

### Telegram

Se utilizó un bot de Telegram para enviar alertas y responder consultas del usuario.

Los comandos implementados son:

- /temp
- /hum
- /mov
- /umbrales

---

### Página web

El ESP32 funciona como servidor web y muestra en tiempo real:

- Temperatura
- Humedad
- Estado del movimiento
- Estado de alarma
- Umbrales configurados

La página se actualiza automáticamente cada pocos segundos.

---

### Botón de pánico

Se agregó un botón de pánico que permite activar manualmente una alerta crítica.

Cuando es presionado:

- Suena el buzzer
- Se actualiza el estado de alarma
- Se envía un mensaje a Telegram

---

## Resultados

Se logró desarrollar un sistema biomédico funcional utilizando ESP32, sensores y comunicación inalámbrica.

El sistema permite monitoreo en tiempo real, generación automática de alertas, comunicación remota mediante Telegram y visualización de datos desde una página web.

---

## Conclusiones

El proyecto permitió aplicar conceptos de sensores, programación en tiempo real, comunicación WiFi, protocolos de comunicación, servidores web y automatización de alertas.

También se evidenció la importancia de organizar el código mediante funciones, estados y manejo de eventos para mejorar el funcionamiento y mantenimiento del sistema.

---

## Evidencia

Las imágenes, vídeos y documentación del funcionamiento del sistema se encuentran disponibles en el repositorio del proyecto.