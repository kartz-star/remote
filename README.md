# 📺 TV Remote Control Application

A modern Next.js web application for discovering and controlling nearby televisions via Bluetooth or WiFi network connections.

## Features

✨ **Device Discovery**
- Discover TVs via Bluetooth connectivity
- Scan WiFi network for connected smart TVs
- Real-time device status monitoring
- Display signal strength and connection information

🎮 **Remote Control Features**
- Power on/off and shutdown commands
- Sleep timer configuration (1-180 minutes)
- Volume control (up, down, mute/unmute)
- Channel selection and navigation
- Menu navigation (up, down, left, right, OK, back)
- Input source switching

🔌 **Connection Management**
- Easy device pairing and connection
- Multiple device support
- Real-time connection status updates
- Disconnect and reconnect functionality

## Technology Stack

- **Framework**: Next.js 16.2.5
- **Language**: TypeScript
- **Styling**: Tailwind CSS 4
- **UI Components**: Custom React components
- **APIs**: Web Bluetooth API, standard HTTP for WiFi discovery

## Getting Started

### Prerequisites

- Node.js 18+ and npm
- Modern browser with Web Bluetooth API support (for Bluetooth functionality)

### Installation

```bash
# Clone or navigate to the project directory
cd tv-remote-control

# Install dependencies
npm install

# Start the development server
npm run dev
```

Open [http://localhost:3001](http://localhost:3001) in your browser to see the application.

## Usage

### Discovering Devices

1. **Bluetooth Discovery**: Click "Search Bluetooth" to discover TVs via Bluetooth
   - Your browser will show a device selection dialog
   - Select the TV you want to connect to

2. **WiFi Discovery**: Click "Search WiFi" to scan your network
   - The app will scan common IP addresses for smart TVs
   - Discovered devices will appear in the device list

### Controlling a TV

1. Select a device from the device list
2. Click "Connect" to establish a connection
3. Once connected, use the remote control panel to:
   - Control power and sleep settings
   - Adjust volume
   - Change channels
   - Navigate menus
   - Set input sources

## Project Structure

```
src/
├── app/
│   └── page.tsx                 # Main application page
├── components/
│   ├── DeviceDiscovery.tsx      # Device discovery UI
│   ├── DeviceList.tsx           # Connected devices list
│   └── RemoteControl.tsx        # Remote control interface
├── hooks/
│   ├── useDeviceDiscovery.ts    # Device discovery hook
│   └── useRemoteControl.ts      # Remote control hook
└── lib/
    ├── deviceService.ts         # Device management service
    └── remoteControlService.ts  # Remote command service
```

## Available Scripts

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Run ESLint
npm run lint
```

## API Reference

### Device Service

```typescript
// Discover Bluetooth devices
await deviceService.discoverBluetoothDevices()

// Discover WiFi devices
await deviceService.discoverWiFiDevices()

// Connect to a device
await deviceService.connectToDevice(deviceId)

// Disconnect from a device
await deviceService.disconnectFromDevice(deviceId)

// Get all devices
deviceService.getDevices()

// Subscribe to device changes
deviceService.subscribe(callback)
```

### Remote Control Service

```typescript
// Send a command
await remoteControlService.sendCommand(deviceId, command)

// Set sleep timer
await remoteControlService.setSleepTimer(deviceId, minutes)

// Shutdown device
await remoteControlService.shutdownDevice(deviceId)

// Set volume
await remoteControlService.setVolume(deviceId, level)

// Change channel
await remoteControlService.changeChannel(deviceId, channel)
```

## Browser Compatibility

- ✅ Chrome/Edge 56+ (with Bluetooth support)
- ✅ Firefox 55+ (with Bluetooth support)
- ✅ Safari 14.1+ (with Bluetooth support on macOS/iOS)
- ✅ WiFi discovery works on all modern browsers

## Limitations & Future Improvements

- WiFi discovery currently scans common IP ranges; consider implementing mDNS for automatic discovery
- Bluetooth connection requires Web Bluetooth API support
- Command execution is currently simulated; implement actual TV-specific protocols (HDMI-CEC, LIRC, etc.)
- Add persistent device pairing history
- Implement voice control commands
- Add custom macro recording
- Support for additional TV brands and protocols

## Security Considerations

- This application requires user permission for Bluetooth access
- WiFi discovery only works on the local network
- No remote commands are sent over the internet
- All connections are local only

## Contributing

Feel free to fork and submit pull requests for any improvements!

## License

MIT

## Support

For issues, questions, or suggestions, please create an issue in the repository.

