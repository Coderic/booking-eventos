# 🎫 Booking de Eventos - Tiempo Real

Ejemplo de sistema de reservas de eventos con actualización en tiempo real utilizando [Relay Gateway](https://github.com/NeftaliYagua/Relay).

![Demo](https://img.shields.io/badge/demo-online-green)

## 🚀 Inicio Rápido

### Prerrequisitos

1. Tener Relay Gateway ejecutándose en `http://localhost:5000`

```bash
# Opción 1: Con Docker Compose (recomendado)
cd infraestructura && docker compose up -d

# Opción 2: Directo con npx
npx relay-gateway
```

### Ejecutar el ejemplo

```bash
# Clonar este repositorio
git clone https://github.com/Coderic/relay-ejemplo-booking-eventos.git
cd relay-ejemplo-booking-eventos

# Servir los archivos estáticos
npx serve -p 8002
```

Abre http://localhost:8002 en tu navegador.

## 📖 Características

- **Calendario de eventos**: Vista mensual con disponibilidad
- **Selección de asientos**: Interfaz visual para elegir asientos
- **Sincronización en tiempo real**: Los asientos reservados se bloquean instantáneamente
- **Panel de administración**: Gestión de reservas y ventas

### Estados de asientos

- 🟢 **Disponible** - Libre para reservar
- 🟡 **Reservado** - En proceso de compra (temporalmente bloqueado)
- 🔴 **Vendido** - Ya fue comprado

## 💻 Cómo funciona

```javascript
// Conectar a Relay
const relay = new RelayConector('http://localhost:5000');
await relay.conectar();

// Reservar asiento (bloqueo temporal)
relay.enviarATodos({
  tipo: 'asiento_reservado',
  eventoId: 'concierto-1',
  asiento: 15,
  sessionId: miSessionId
});

// Confirmar compra
relay.enviarATodos({
  tipo: 'compra_confirmada',
  eventoId: 'concierto-1',
  asientos: [15, 16, 17]
});

// Escuchar cambios en tiempo real
relay.on('relay', (data) => {
  if (data.tipo === 'asiento_reservado') {
    // Bloquear asiento visualmente
    bloquearAsiento(data.asiento);
  }
});
```

## 🎯 Casos de uso

Este ejemplo demuestra patrones aplicables a:

- 🎸 **Conciertos y festivales**
- 🎭 **Teatro y espectáculos**
- 🎬 **Cines**
- 🚌 **Buses y transporte**
- ✈️ **Vuelos**
- 🏨 **Hoteles**

## 📁 Estructura

```
├── index.html      # Interfaz cliente/admin
├── conector.js     # Cliente Relay para navegador
├── package.json
└── README.md
```

## 🔗 Enlaces

- [Relay Gateway](https://github.com/NeftaliYagua/Relay)
- [Documentación](https://neftaliyagua.github.io/Relay/)
- [Otros ejemplos](https://github.com/Coderic?q=relay-ejemplo)

## 📄 Licencia

MIT © [Coderic](https://github.com/Coderic)

