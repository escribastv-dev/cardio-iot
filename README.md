# Cardio_IoT

Modelo didáctico para enseñar las partes del corazón con Internet de las Cosas (IoT).

**Autor:** Dr. Edgar Armando Urrego, Ph.D.

**Aplicativo web:** https://escribastv-dev.github.io/cardio-iot/

## ¿Qué hace?

Desde una página web se activan y desactivan, en tiempo real, las señales del modelo cardíaco. La página se comunica con el modelo (ESP32) a través de Firebase Realtime Database.

## Controles

| Relé | Parte del modelo |
|---|---|
| relay1 | Vena Cava Superior |
| relay2 | Arteria Aorta |
| relay3 | Arteria Pulmonar |
| relay4 | Orejuela de Aurícula Derecha |
| relay5 | Orejuela de Aurícula Izquierda |
| relay6 | Ventrículo Izquierdo |
| relay7 | Ventrículo Derecho |
| relay8 | Cámara 360° |

El botón **Desactivar Todos** apaga los ocho relés a la vez.

## Cómo usarlo en clase

1. Encienda el modelo y verifique que el ESP32 tenga conexión a internet.
2. Abra el aplicativo web en un computador o celular.
3. Pulse **Activar** en la parte del corazón que va a explicar.
4. Al terminar, pulse **Desactivar Todos**.

## Lógica de funcionamiento

| Valor en Firebase | Estado | Botón |
|---|---|---|
| `false` | ON (encendido) | Verde, "Desactivar" |
| `true` | OFF (apagado) | Rojo, "Activar" |

## Tecnologías

- HTML, CSS y JavaScript
- Firebase Realtime Database
- ESP32
- GitHub Pages
