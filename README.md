# Pisonet Kiosk System

A complete coin-operated PC management solution for internet cafés (pisonet shops). Manage users, credits, promos, and security with ease.

## Overview

Pisonet Kiosk System is a full-featured solution that transforms ordinary PCs into coin-operated gaming stations. Players insert coins, log into their accounts, and enjoy timed gaming sessions. The system includes a central server for management and client applications for each PC.

## Features

### Core Features
- **Coin Integration** - Hardware coin acceptor support with automatic credit conversion
- **Real-time Timer** - Live countdown with visual warnings and system tray support
- **User Management** - Account registration, login, and credit management
- **Admin Panel** - Complete management dashboard for all settings
- **Promo System** - Daily free credits, attendance streaks, and coin rewards
- **Shop Hours** - Automated open/close times with warnings
- **Announcements** - Scrolling marquee for player notifications
- **Pricing Display** - Real-time coin rates on lockscreen

### Security Features
- Task Manager blocking
- Command Prompt protection
- Registry Editor protection
- Security monitor (auto-restarts on bypass attempts)
- Account sharing prevention
- Power recovery (credit preserved after power loss)

### Theme System
- **Base** - Clean and professional default theme
- **Zenitsu** - Thunder breathing inspired with lightning effects
- **Cyberpunk** - Purple neon with glitch effects
- **Neon** - Cyan and magenta glow

### Sound Alerts
- Welcome sound on session start
- Warning sound on low credit
- Coin sound on coin insertion

## System Architecture
┌─────────────────────────────────────┐
│ SERVER PC │
│ PisonetServerLauncher.exe │
│ PisonetServer.exe (Flask+SQLite) │
└──────────────────┬──────────────────┘
│ HTTP (port 5000)
┌───────────┼───────────┐
▼ ▼ ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│ CLIENT PC 1 │ │ CLIENT PC 2 │ │ CLIENT PC 3 │
│ Kiosk + Coin│ │ Kiosk + Coin│ │ Kiosk + Coin│
└─────────────┘ └─────────────┘ └─────────────┘


## Installation

### Server PC Setup
1. Download `PisonetServer.rar`
2. Extract to a folder
3. Run `PisonetServerLauncher.exe`
4. Click "Start" to start the server
5. Note the server IP address displayed

### Client PC Setup
1. Download `PisonetClient.rar`
2. Download `CH341SER.rar` (coin acceptor driver)
3. Extract both to a folder
4. Install the CH340 driver
5. Run `PisonetClientLauncher.exe`
6. Enter the server IP address
7. Select the COM port for coin acceptor
8. Click "Apply" then "Start"

## System Requirements

| Component | Server PC | Client PC |
|-----------|-----------|-----------|
| OS | Windows 10/11 (64-bit) | Windows 10/11 (64-bit) |
| CPU | Dual-core or higher | Intel Core i3 or higher |
| RAM | 4 GB minimum | 8 GB minimum |
| Network | LAN (Ethernet recommended) | LAN/WiFi |

## Default Credentials

### Admin Panel
- Username: `admin`
- Password: `admin123`

### Maintenance Admin
- Username: `admin_maintenance`
- Password: `admin123`

### Test User
- Username: `test`
- Password: `1234`

## How It Works

1. **Login/Register** - Player logs into their account
2. **Dashboard** - Shows credit balance and available promos
3. **Insert Coin** - Coin acceptor activates, player adds credit
4. **Play Now** - Player clicks Play Now with available credit
5. **Timer Session** - Countdown starts, player uses the PC
6. **Logout** - Manual logout or auto-logout when credit expires

## Promos

### Daily Free Credit
- Play X minutes → Get Y free minutes
- Configurable in admin panel

### Attendance Streak
- Login X consecutive days → Get Y free minutes
- Configurable in admin panel

### Coin Rewards
- Insert ₱X → Get Y free minutes (2 tiers)
- Configurable in admin panel

## Security

The system includes multiple layers of protection:
- Task Manager disabled for players
- Command Prompt disabled
- Registry Editor disabled
- Security monitor detects bypass attempts
- Auto-restart PC if security is compromised

## Coin Acceptor Support

- **Chip**: CH340 USB-to-Serial
- **Interface**: USB to RS232
- **Control**: RTS/DTR pins
- **Pulse Detection**: DSR pin
- **Driver**: CH341SER (included in download)

## Contributing

Contributions are welcome! Please feel free to submit pull requests.

## License

This project is proprietary software. All rights reserved.

## Contact

For inquiries and support:
- Email: contact@pisonet.com
- Support Hours: Monday - Saturday, 9AM - 6PM

## Version History

### Version 1.0.0 (2025)
- Initial release
- Complete kiosk system
- 4 themes
- 3 promo types
- Security features
- Launcher applications
- Sound alerts

---

© 2025 Pisonet Kiosk System. All rights reserved.
