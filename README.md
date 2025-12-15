# 🎫 Booking de Eventos - Tiempo Real

Ejemplo de sistema de reservas de eventos con actualización en tiempo real utilizando **[Relay Gateway](https://github.com/Coderic/Relay)**.

![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript)
![Relay](https://img.shields.io/badge/Relay-Gateway-blueviolet)

## 📖 Sobre este Ejemplo

Este ejemplo funcional demuestra cómo construir un sistema de reserva de eventos (conciertos, teatro, cine, buses, vuelos) con disponibilidad en tiempo real. Este ejemplo muestra:

- 🎫 **Reserva de asientos/lugares** - Selección interactiva de asientos disponibles
- ⚡ **Disponibilidad en tiempo real** - Los asientos se bloquean automáticamente cuando otros usuarios los seleccionan
- ⚠️ **Prevención de overbooking** - Múltiples usuarios no pueden reservar el mismo asiento
- 📊 **Dashboard en tiempo real** - Vista administrativa de todas las reservas activas
- 📅 **Calendario de eventos** - Selección de eventos y fechas
- 🔔 **Notificaciones** - Alertas cuando se realizan nuevas reservas

Este ejemplo pertenece a la colección de ejemplos de **[Relay Gateway](https://github.com/Coderic/Relay)**, un gateway de comunicación en tiempo real diseñado para ser inmutable y agnóstico.

## 🚀 Inicio Rápido

### Prerrequisitos

- Un navegador web moderno
- Relay Gateway ejecutándose (ver [documentación de Relay](https://relay.coderic.net))

### Instalación

```bash
# Clonar el repositorio
git clone https://github.com/Coderic/booking-eventos.git
cd booking-eventos
```

No se requiere instalación de dependencias, este ejemplo usa CDN para las librerías.

### Configuración

Abre `index.html` en tu navegador o sirve los archivos con un servidor HTTP simple:

```bash
# Con Python
python3 -m http.server 8000

# Con Node.js (http-server)
npx http-server -p 8000

# Con PHP
php -S localhost:8000
```

El ejemplo se conecta automáticamente a `http://demo.relay.coderic.net` (endpoint público de Relay para pruebas).

Para usar Relay localmente, modifica el archivo `conector.js`:

```javascript
const relay = new RelayConector('http://localhost:5000');
```

Y ejecuta Relay:

```bash
# Opción 1: Con npx (recomendado para pruebas)
npx @coderic/relay

# Opción 2: Con Docker Compose
docker compose up -d
```

## 🎯 Uso

1. **Abrir múltiples pestañas** del navegador para simular diferentes usuarios
2. **Seleccionar un evento** del calendario
3. **Elegir asientos** - Observa cómo los asientos se bloquean en tiempo real cuando otros usuarios los seleccionan
4. **Realizar reservas** - Los asientos se reservan automáticamente
5. **Ver el dashboard** - Monitorea todas las reservas en tiempo real desde la vista de administración

## 🔗 Enlaces

- 📦 [Repositorio](https://github.com/Coderic/booking-eventos)
- 🐛 [Issues](https://github.com/Coderic/booking-eventos/issues)
- 🌐 [Demo en línea](https://coderic.org/booking-eventos/)
- 📚 [Documentación de Relay](https://relay.coderic.net)
- ⚡ [Relay Gateway](https://github.com/Coderic/Relay)

## 🛠️ Tecnologías

- **HTML5** - Estructura de la aplicación
- **JavaScript (ES6+)** - Lógica de la aplicación
- **FullCalendar** - Librería de calendario (via CDN)
- **Socket.io** - Comunicación WebSocket (via CDN)
- **Relay Gateway** - Gateway de comunicación en tiempo real
- **RelayConector** - Cliente JavaScript para conectar con Relay

## 📝 Licencia

MIT
