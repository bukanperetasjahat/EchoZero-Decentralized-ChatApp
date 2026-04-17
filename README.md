# EchoZero - Technical Documentation

**Version:** 1.1.2
**Date:** 2024
**Application:** Anonymous P2P Communication Terminal
**Platform:** Cross-platform (Windows, macOS, Linux)

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [System Architecture](#system-architecture)
3. [Core Components](#core-components)
4. [Technical Specifications](#technical-specifications)
5. [Features & Functionality](#features--functionality)
6. [Security Architecture](#security-architecture)
7. [Network Communication](#network-communication)
8. [Data Flow](#data-flow)
9. [API Reference](#api-reference)
10. [Deployment](#deployment)
11. [Performance Considerations](#performance-considerations)
12. [Troubleshooting](#troubleshooting)

---

## Executive Summary

### Overview

EchoZero is a secure, anonymous peer-to-peer communication application built on Electron framework, leveraging the Tor network for privacy-preserving communications. The application provides a terminal-style interface for encrypted messaging between peers without requiring centralized servers.

### Key Capabilities

- **Anonymous Communication:** All traffic routed through Tor network
- **P2P Architecture:** Direct peer-to-peer connections via Hidden Services
- **Zero Trust:** No central authority or server infrastructure
- **Cross-Platform:** Native applications for Windows, macOS, and Linux
- **Persistent Identity:** Stable .onion addresses across sessions
- **Real-time Messaging:** Instant message delivery over Tor circuits

### Technology Stack

| Component      | Technology            | Version |
|----------------|-----------------------|---------|
| Framework      | Electron              | 28.0.0  |
| Runtime        | Node.js               | 16+     |
| Anonymity      | Tor                   | Latest  |
| Proxy Protocol | SOCKS5                | v5      |
| UI             | HTML5/CSS3/JavaScript | ES6+    |
| Packaging      | electron-builder      | 24.9.1  |

---

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     EchoZero Application                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐         ┌──────────────┐                  │
│  │   Renderer   │◄───────►│     Main     │                  │
│  │   Process    │   IPC   │   Process    │                  │
│  │  (UI Layer)  │         │ (Core Logic) │                  │
│  └──────────────┘         └──────┬───────┘                  │
│                                  │                          │
│                          ┌───────┴─────────┐                │
│                          │                 │                │
│                    ┌─────▼─────┐     ┌─────▼─────┐          │
│                    │    Tor    │     │    TCP    │          │
│                    │  Daemon   │     │  Server   │          │
│                    └─────┬─────┘     └─────┬─────┘          │
│                          │                 │                │
└──────────────────────────┼─────────────────┼────────────────┘
                           │                 │
                    ┌──────▼──────┐   ┌──────▼──────┐
                    │ Tor Network │   │  Local Port │
                    │  (SOCKS5)   │   │    12345    │
                    └──────┬──────┘   └──────┬──────┘
                           │                 │
                    ┌──────▼─────────────────▼──────┐
                    │    Hidden Service Network     │
                    │  (.onion address routing)     │
                    └───────────────────────────────┘
```

### Process Architecture

#### Main Process (Node.js)
- **Responsibility:** Core application logic, system operations
- **Components:**
  - Tor daemon management
  - TCP server for incoming connections
  - SOCKS5 client for outgoing connections
  - IPC message handling
  - File system operations

#### Renderer Process (Chromium)
- **Responsibility:** User interface and interaction
- **Components:**
  - Terminal-style UI rendering
  - User input handling
  - State management
  - IPC communication with main process

#### Preload Script (Bridge)
- **Responsibility:** Secure API exposure
- **Components:**
  - Context-isolated API bridge
  - IPC channel definitions
  - Security validation

---

## Core Components

### 1. Tor Daemon Manager

**File:** `main.js` (lines 88-330)

**Purpose:** Manages Tor process lifecycle and Hidden Service configuration

**Key Functions:**

```javascript
async function startTorDaemon(config)
```
- Spawns Tor binary as child process
- Configures Hidden Service parameters
- Monitors bootstrap progress
- Returns .onion address when ready

**Configuration:**
```javascript
{
  socksPort: 9050,        // SOCKS proxy port
  controlPort: 9051,      // Control port
  virtualPort: 8080,      // Hidden Service virtual port
  localPort: 12345        // Local TCP server port
}
```

**Tor Arguments:**
```bash
--SocksPort 9050
--ControlPort 9051
--DataDirectory ./tor_data
--HiddenServiceDir ./tor_data/hidden_service
--HiddenServicePort 8080 127.0.0.1:12345
--Log notice stdout
--CookieAuthentication 0
--DisableDebuggerAttachment 0
```

**State Management:**
- `torProcess`: Child process reference
- `torReady`: Boolean flag for readiness
- `onionAddress`: Generated .onion address

**Bootstrap Monitoring:**
- Watches stdout for "Bootstrapped 100%"
- Detects SOCKS listener initialization
- Reads hostname file for .onion address
- 60-second timeout for startup

### 2. TCP Server (P2P Server)

**File:** `main.js` (lines 360-490)

**Purpose:** Accepts incoming connections via Hidden Service

**Implementation:**

```javascript
async function startServerSocket()
```

**Features:**
- Listens on 127.0.0.1:12345
- Handles multiple simultaneous connections
- Assigns unique peer IDs
- Emits IPC events for all peer activities

**Connection Lifecycle:**

1. **Connection Established:**
   - Generate unique peer ID
   - Store in `connectedPeers` Map
   - Send welcome message
   - Emit 'connected' event to renderer

2. **Data Reception:**
   - Parse incoming data
   - Emit 'message' event to renderer
   - Log to console

3. **Connection Closed:**
   - Remove from `connectedPeers`
   - Emit 'disconnected' event
   - Clean up resources

**Data Structure:**
```javascript
connectedPeers = Map {
  'peer_id': {
    socket: Socket,
    address: '127.0.0.1:xxxxx',
    connectedAt: Date,
    id: 'peer_id'
  }
}
```

### 3. SOCKS5 Client (P2P Client)

**File:** `main.js` (lines 520-650)

**Purpose:** Establishes outgoing connections through Tor

**Implementation:**

```javascript
async function connectToPeer(onionAddress, message)
```

**Process Flow:**

1. **Validation:**
   - Verify .onion address format
   - Check Tor is running
   - Validate message content

2. **SOCKS Connection:**
   ```javascript
   const socketInfo = await SocksClient.createConnection({
     proxy: {
       host: '127.0.0.1',
       port: 9050,
       type: 5
     },
     destination: {
       host: 'target.onion',
       port: 8080
     },
     command: 'connect'
   });
   ```

3. **Message Transmission:**
   - Send message over SOCKS socket
   - Wait for response (3-second timeout)
   - Close connection
   - Return result to renderer

**Error Handling:**
- Connection timeout
- Invalid address
- Tor not running
- Network errors

### 4. IPC Communication Layer

**File:** `preload.js`

**Purpose:** Secure bridge between main and renderer processes

**Security Features:**
- Context isolation enabled
- Node integration disabled
- Sandboxed renderer process
- Controlled IPC channels

**Exposed API:**

```javascript
window.electronAPI = {
  tor: {
    start(config),
    stop(),
    getStatus(),
    onStatusUpdate(callback)
  },
  server: {
    start(),
    stop(),
    getStatus()
  },
  client: {
    connectToPeer(onionAddress, message)
  },
  peer: {
    onUpdate(callback)
  }
}
```

**IPC Channels:**

| Channel             | Direction       | Purpose             |
|---------------------|-----------------|---------------------|
| `tor:start`         | Renderer → Main | Start Tor daemon    |
| `tor:stop`          | Renderer → Main | Stop Tor daemon     |
| `tor:status`        | Renderer → Main | Get Tor status      |
| `tor:status-update` | Main → Renderer | Tor status changed  |
| `server:start`      | Renderer → Main | Start TCP server    |
| `server:stop`       | Renderer → Main | Stop TCP server     |
| `server:status`     | Renderer → Main | Get server status   |
| `peer:connect`      | Renderer → Main | Connect to peer     |
| `peer:update`       | Main → Renderer | Peer event occurred |

### 5. User Interface Layer

**Files:** `index-chat.html`, `renderer-chat.js`

**Design Philosophy:** Terminal-style hacker aesthetic

**UI Components:**

1. **Status Panel:**
   - Tor connection status
   - Server status
   - .onion address display
   - Copy address button

2. **Control Panel:**
   - Tor start/stop buttons
   - Server start/stop buttons

3. **Contacts Manager:**
   - Add contact form
   - Contact list display
   - Contact selection

4. **Chat Interface:**
   - Message history
   - Message input
   - Send button

5. **Peers Panel:**
   - Active connections list
   - Peer information

**State Management:**

```javascript
const state = {
  torRunning: false,
  serverRunning: false,
  myOnionAddress: null,
  contacts: [],
  selectedContact: null,
  messages: [],
  connectedPeers: []
};
```

**Styling:**
- Monospace font (Share Tech Mono)
- Green-on-black color scheme (#00ff41 on #0a0e27)
- CRT scanline effect
- Glowing text shadows
- Terminal-style borders

---

## Technical Specifications

### System Requirements

**Minimum:**
- **OS:** Windows 10, macOS 10.13, Linux (GLIBC 2.28+)
- **CPU:** Dual-core processor
- **RAM:** 4 GB
- **Storage:** 500 MB free space
- **Network:** Internet connection for Tor

**Recommended:**
- **OS:** Windows 11, macOS 12+, Ubuntu 20.04+
- **CPU:** Quad-core processor
- **RAM:** 8 GB
- **Storage:** 1 GB free space
- **Network:** Broadband connection

### Network Specifications

**Ports Used:**

| Port  | Protocol | Purpose        | Binding   |
|-------|----------|----------------|-----------|
| 9050  | SOCKS5   | Tor proxy      | 127.0.0.1 |
| 9051  | TCP      | Tor control    | 127.0.0.1 |
| 12345 | TCP      | P2P server     | 127.0.0.1 |
| 8080  | Virtual  | Hidden Service | .onion    |

**Firewall Requirements:**
- Outbound: Allow Tor to connect to Tor network
- Inbound: No ports need to be opened (Hidden Service handles routing)

### File System Structure

```
electron-tor-app/
├── bin/
│   └── tor                    # Tor binary
├── tor_data/                  # Tor data directory
│   ├── hidden_service/        # Hidden Service keys
│   │   ├── hostname           # .onion address
│   │   ├── hs_ed25519_secret_key
│   │   └── hs_ed25519_public_key
│   ├── cached-certs
│   ├── cached-microdesc-consensus
│   └── state
├── main.js                    # Main process
├── preload.js                 # Preload script
├── renderer-chat.js           # Renderer logic
├── index-chat.html            # UI
└── package.json               # Configuration
```

### Data Persistence

**LocalStorage (Renderer):**
- Contacts list (username + .onion address)

**File System (Main):**
- Tor Hidden Service keys (persistent .onion address)
- Tor state and cache files

**No Server Storage:**
- No messages stored on servers
- No user accounts or profiles
- No centralized database

---

## Features & Functionality

### 1. Anonymous Communication

**Implementation:**
- All traffic routed through Tor network
- 3-hop circuit for anonymity
- No IP address exposure
- End-to-end encrypted by Tor

**Technical Details:**
- Uses Tor's SOCKS5 proxy (port 9050)
- Hidden Service for receiving connections
- No DNS leaks (all resolution via Tor)
- No WebRTC leaks (disabled in Electron)

### 2. Hidden Service

**Purpose:** Provides stable .onion address for incoming connections

**Configuration:**
```
HiddenServiceDir ./tor_data/hidden_service
HiddenServicePort 8080 127.0.0.1:12345
```

**Key Generation:**
- ED25519 cryptographic keys
- Generated on first run
- Stored persistently
- Same .onion address across restarts

**Address Format:**
```
[56 characters].onion
Example: abc123def456ghi789jkl012mno345pqr678stu901vwx234yz.onion
```

### 3. Peer-to-Peer Messaging

**Architecture:** Direct peer-to-peer, no intermediary servers

**Message Flow (Outgoing):**
```
User Input → Renderer → IPC → Main Process → SOCKS5 Client
→ Tor Network → Peer's Hidden Service → Peer's TCP Server
→ Peer's Main Process → IPC → Peer's Renderer → Display
```

**Message Flow (Incoming):**
```
Peer's Message → Tor Network → Hidden Service → TCP Server
→ Main Process → IPC → Renderer → Display
```

**Message Format:**
- Plain text (UTF-8)
- Newline-terminated
- No encryption layer (Tor provides encryption)

### 4. Contact Management

**Storage:** Browser LocalStorage

**Data Structure:**
```javascript
{
  username: "Alice",
  onionAddress: "abc123...xyz.onion:8080"
}
```

**Operations:**
- Add contact (username + .onion address)
- List contacts
- Select contact for chat
- Delete contact (manual removal from localStorage)

### 5. Multi-Peer Support

**Server Capability:**
- Accepts multiple simultaneous connections
- Each peer gets unique ID
- Independent message streams
- Concurrent data handling

**Client Capability:**
- Connect to multiple peers sequentially
- One active connection at a time
- Connection pooling not implemented

### 6. Message Selection and Management

**Message Selection Mode:**
-- Toggle selection mode to enable multi-message operations
-- Visual feedback for selected messages (orange highlighting)
-- Select/deselect individual messages by clicking
-- Bulk operations on selected messages

**Message Deletion:**
-- Delete selected messages individually or in bulk
-- Confirmation required for deletion operations
-- Automatic chat history cleanup and persistence
-- Maintains message integrity for unselected messages

**Selection Controls:**
-- "SELECT MESSAGES" button to enter selection mode
-- "DELETE SELECTED" button showing count of selected messages
-- "CANCEL" button to exit selection mode without changes
-- Dynamic UI updates based on selection state

**Data Persistence:**
-- Selected messages are permanently removed from both UI and localStorage
-- Chat history is automatically updated after deletions
-- Contact-specific message history is maintained (only selected messages deleted)
-- No server-side message storage affected (messages are not stored on servers)
-- Deletion is irreversible - messages cannot be recovered once deleted

### 7. Real-Time Status Updates

**Event System:**
- IPC-based event broadcasting
- Main process → Renderer updates
- Real-time peer connection notifications
- Status change propagation

**Events:**
- `tor:status-update` - Tor state changes
- `peer:update` - Peer connection events
  - `connected` - New peer connected
  - `disconnected` - Peer disconnected
  - `message` - Message received
  - `error` - Error occurred

---

## Security Architecture

### Threat Model

**Protected Against:**
- IP address exposure
- Traffic analysis (via Tor)
- Man-in-the-middle attacks (Tor encryption)
- Server compromise (no servers)
- Metadata collection (no central authority)

**Not Protected Against:**
- Endpoint compromise (malware on user's machine)
- Timing attacks (Tor limitation)
- Global passive adversary (Tor limitation)
- Social engineering
- Physical access to device

### Security Layers

#### Layer 1: Tor Network
- **Encryption:** Multiple layers (onion routing)
- **Anonymity:** 3-hop circuit
- **Authentication:** Hidden Service authentication
- **Integrity:** Cryptographic verification

#### Layer 2: Electron Security
- **Context Isolation:** Enabled
- **Node Integration:** Disabled in renderer
- **Sandbox:** Enabled for renderer
- **CSP:** Content Security Policy enforced

#### Layer 3: IPC Security
- **Controlled Channels:** Whitelist of allowed IPC channels
- **Input Validation:** All IPC messages validated
- **No Direct Access:** Renderer cannot access Node.js APIs
- **Preload Bridge:** Secure API exposure only

#### Layer 4: Network Security
- **Local Binding:** All services bind to 127.0.0.1
- **No External Exposure:** No ports open to internet
- **SOCKS5 Only:** All external connections via Tor
- **No DNS Leaks:** All resolution via Tor

### Cryptographic Components

**Tor Hidden Service:**
- **Algorithm:** ED25519 (elliptic curve)
- **Key Size:** 256 bits
- **Purpose:** Hidden Service identity

**Tor Circuit Encryption:**
- **Layers:** 3 (entry, middle, exit/rendezvous)
- **Algorithm:** AES-256-CTR
- **Key Exchange:** Curve25519

### Privacy Features

**No Logging:**
- No message logs stored
- No connection logs
- No user activity tracking
- Console logs only (development)

**No Metadata:**
- No timestamps stored
- No read receipts
- No typing indicators
- No online status

**No Identifiers:**
- No user accounts
- No email addresses
- No phone numbers
- Only .onion addresses

---

## Network Communication

### Tor Network Integration

**Bootstrap Process:**

1. **Initialization:**
   ```
   [Tor] Bootstrapped 0%: Starting
   [Tor] Bootstrapped 5%: Connecting to directory server
   [Tor] Bootstrapped 10%: Finishing handshake with directory server
   ```

2. **Directory Download:**
   ```
   [Tor] Bootstrapped 25%: Loading networkstatus consensus
   [Tor] Bootstrapped 50%: Loading authority certificates
   [Tor] Bootstrapped 75%: Loading relay descriptors
   ```

3. **Circuit Building:**
   ```
   [Tor] Bootstrapped 90%: Establishing a Tor circuit
   [Tor] Bootstrapped 100%: Done
   ```

**Typical Bootstrap Time:**
- First run: 30-60 seconds
- Subsequent runs: 10-30 seconds
- Depends on network conditions

### SOCKS5 Protocol

**Connection Establishment:**

```
Client → SOCKS5 Proxy (127.0.0.1:9050)
  1. Version negotiation
  2. Authentication (none required)
  3. Connection request
  4. Proxy connects to destination via Tor
  5. Data transfer begins
```

**Implementation:**
```javascript
const { SocksClient } = require('socks');

const socketInfo = await SocksClient.createConnection({
  proxy: {
    host: '127.0.0.1',
    port: 9050,
    type: 5  // SOCKS5
  },
  destination: {
    host: 'target.onion',
    port: 8080
  },
  command: 'connect'
});
```

### Hidden Service Protocol

**Service Publication:**

1. **Key Generation:**
   - Generate ED25519 key pair
   - Derive .onion address from public key

2. **Descriptor Creation:**
   - Create Hidden Service descriptor
   - Include introduction points
   - Sign with private key

3. **Publication:**
   - Upload descriptor to distributed hash table
   - Renew periodically

**Connection Establishment:**

1. **Client Side:**
   - Fetch Hidden Service descriptor
   - Build circuit to introduction point
   - Send rendezvous request

2. **Service Side:**
   - Receive rendezvous request
   - Build circuit to rendezvous point
   - Establish connection

3. **Data Transfer:**
   - Bidirectional encrypted communication
   - Through rendezvous point

### TCP Server Protocol

**Server Implementation:**

```javascript
const server = net.createServer((socket) => {
  // Handle connection
  socket.on('data', (data) => {
    // Process incoming data
  });
  
  socket.on('close', () => {
    // Handle disconnection
  });
});

server.listen(12345, '127.0.0.1');
```

**Message Protocol:**
- **Format:** Plain text, newline-terminated
- **Encoding:** UTF-8
- **Max Size:** No hard limit (TCP handles fragmentation)
- **Delimiter:** `\n` (newline)

---

## Data Flow

### Startup Sequence

```
1. Electron App Launch
   ↓
2. Main Process Initialization
   ↓
3. Create Browser Window
   ↓
4. Load Preload Script
   ↓
5. Load Renderer (index-chat.html)
   ↓
6. Renderer Initialization
   ↓
7. Auto-start Tor (renderer-chat.js)
   ↓
8. IPC: tor:start → Main Process
   ↓
9. startTorDaemon() execution
   ↓
10. Spawn Tor binary
   ↓
11. Monitor bootstrap progress
   ↓
12. Read .onion address
   ↓
13. IPC: Return result → Renderer
   ↓
14. Update UI with .onion address
   ↓
15. Auto-start TCP Server
   ↓
16. IPC: server:start → Main Process
   ↓
17. startServerSocket() execution
   ↓
18. Listen on port 12345
   ↓
19. IPC: Return result → Renderer
   ↓
20. Update UI: Server running
   ↓
21. Application Ready
```

### Message Send Flow

```
1. User types message
   ↓
2. User clicks "TRANSMIT" button
   ↓
3. sendMessage() function called
   ↓
4. Validate inputs
   ↓
5. Add message to local UI
   ↓
6. IPC: peer:connect → Main Process
   ↓
7. connectToPeer() execution
   ↓
8. Create SOCKS5 connection
   ↓
9. Connect to Tor proxy (127.0.0.1:9050)
   ↓
10. Tor builds circuit
   ↓
11. Connect to peer's .onion address
   ↓
12. Send message over socket
   ↓
13. Wait for response (3 seconds)
   ↓
14. Close connection
   ↓
15. IPC: Return result → Renderer
   ↓
16. Update UI with status
   ↓
17. Display response if received
```

### Message Receive Flow

```
1. Peer sends message to our .onion address
   ↓
2. Tor network routes to Hidden Service
   ↓
3. Hidden Service forwards to 127.0.0.1:12345
   ↓
4. TCP Server receives connection
   ↓
5. Generate unique peer ID
   ↓
6. Store in connectedPeers Map
   ↓
7. IPC: peer:update (connected) → Renderer
   ↓
8. Update UI: Show new peer
   ↓
9. Receive data on socket
   ↓
10. Parse message
   ↓
11. IPC: peer:update (message) → Renderer
   ↓
12. Add message to chat UI
   ↓
13. Update status display
```

---

## API Reference

### Main Process API

#### Tor Management

**`startTorDaemon(config)`**

Starts the Tor daemon with Hidden Service configuration.

**Parameters:**
```javascript
{
  socksPort: number,      // Default: 9050
  controlPort: number,    // Default: 9051
  virtualPort: number,    // Default: 8080
  localPort: number       // Default: 12345
}
```

**Returns:**
```javascript
Promise<{
  success: boolean,
  message: string,
  onionAddress: string,
  socksPort: number,
  controlPort: number,
  virtualPort: number,
  localPort: number,
  running: boolean,
  circuitEstablished: boolean
}>
```

**`stopTorDaemon()`**

Stops the Tor daemon gracefully.

**Returns:**
```javascript
Promise<{
  success: boolean,
  message: string
}>
```

**`getTorStatus()`**

Gets current Tor daemon status.

**Returns:**
```javascript
{
  success: boolean,
  running: boolean,
  circuitEstablished: boolean,
  onionAddress: string | null,
  socksPort: number
}
```

#### Server Management

**`startServerSocket()`**

Starts TCP server for incoming P2P connections.

**Returns:**
```javascript
Promise<{
  success: boolean,
  message: string,
  port: number,
  onionAddress: string,
  running: boolean
}>
```

**`stopServerSocket()`**

Stops TCP server and closes all connections.

**Returns:**
```javascript
Promise<{
  success: boolean,
  message: string
}>
```

**`getServerStatus()`**

Gets current server status.

**Returns:**
```javascript
{
  success: boolean,
  running: boolean,
  port: number,
  connectedPeers: number,
  peers: Array<{
    id: string,
    address: string,
    connectedAt: Date
  }>
}
```

#### Peer Connection

**`connectToPeer(onionAddress, message)`**

Connects to peer via Tor and sends message.

**Parameters:**
- `onionAddress` (string): Target .onion address with port
- `message` (string): Message to send

**Returns:**
```javascript
Promise<{
  success: boolean,
  message: string,
  onionAddress: string,
  sentMessage: string,
  response: string
}>
```

### Renderer API (via window.electronAPI)

#### Tor API

```javascript
// Start Tor
await window.electronAPI.tor.start(config);

// Stop Tor
await window.electronAPI.tor.stop();

// Get status
await window.electronAPI.tor.getStatus();

// Listen for status updates
const cleanup = window.electronAPI.tor.onStatusUpdate((status) => {
  console.log('Tor status:', status);
});
// Later: cleanup();
```

#### Server API

```javascript
// Start server
await window.electronAPI.server.start();

// Stop server
await window.electronAPI.server.stop();

// Get status
await window.electronAPI.server.getStatus();
```

#### Client API

```javascript
// Connect to peer
const result = await window.electronAPI.client.connectToPeer(
  'abc123...xyz.onion:8080',
  'Hello, peer!'
);
```

#### Peer Events API

```javascript
// Listen for peer events
const cleanup = window.electronAPI.peer.onUpdate((update) => {
  switch (update.event) {
    case 'connected':
      console.log('Peer connected:', update.data.peerId);
      break;
    case 'disconnected':
      console.log('Peer disconnected:', update.data.peerId);
      break;
    case 'message':
      console.log('Message received:', update.data.message);
      break;
    case 'error':
      console.log('Error:', update.data.error);
      break;
  }
});
// Later: cleanup();
```

---

## Deployment

### Development Deployment

**Prerequisites:**
```bash
# Install Node.js 16+
# Install npm

# Clone/download project
cd electron-tor-app

# Install dependencies
npm install

# Setup Tor binary
npm run setup-tor

# Run in development mode
npm start

# Run with DevTools
npm run dev
```

### Production Build

**Build for Current Platform:**
```bash
npm run build
```

**Build for Specific Platform:**
```bash
npm run build:win      # Windows
npm run build:mac      # macOS
npm run build:linux    # Linux
```

**Build for All Platforms:**
```bash
npm run build:all
```

**Output:**
```
dist/
├── EchoZero Setup 1.0.0.exe      # Windows installer
├── EchoZero 1.0.0.exe            # Windows portable
├── EchoZero-1.0.0.dmg            # macOS disk image
├── EchoZero-1.0.0-mac.zip        # macOS ZIP
├── EchoZero-1.0.0.AppImage       # Linux universal
├── echozero_1.0.0_amd64.deb      # Debian/Ubuntu
├── echozero-1.0.0.x86_64.rpm     # Fedora/RedHat
├── linux-unpacked/               # Linux portable directory
└── win-unpacked/                 # Windows portable directory
```

### Running Built Applications

#### Linux (Portable Directory)

After building with `npm run build:linux`, copy the `dist/linux-unpacked/` folder to your Linux system:

```bash
# Copy the entire folder to Linux system
# (using scp, rsync, USB drive, etc.)

# Navigate to the copied folder
cd /path/to/linux-unpacked/

# Make the executable file runnable
chmod +x echozero

# Run the application
./echozero
```

**Contents of linux-unpacked/:**
- `echozero` - Main executable
- `resources/` - Application resources and Tor binary
- `locales/` - Localization files
- Various Electron runtime files

#### Windows (Portable Directory)

After building with `npm run build:win`, copy the `dist/win-unpacked/` folder to your Windows system:

```cmd
REM Copy the entire folder to Windows system
REM (using network share, USB drive, etc.)

REM Navigate to the copied folder
cd C:\path\to\win-unpacked\

REM Run the application
EchoZero.exe
```

**Contents of win-unpacked/:**
- `EchoZero.exe` - Main executable
- `resources/` - Application resources and Tor binary
- `locales/` - Localization files
- Various Electron runtime files

**Note:** These portable directories work cross-platform and don't require installation. They contain everything needed to run the application, including the Tor binary.

### Distribution

**Methods:**

1. **Direct Distribution:**
   - Upload installers to file hosting
   - Provide download links
   - Users install directly

2. **GitHub Releases:**
   - Create GitHub release
   - Upload installers as assets
   - Users download from releases page

3. **Package Managers:**
   - Submit to Snap Store (Linux)
   - Submit to Flathub (Linux)
   - Submit to Homebrew (macOS)

**Checksums:**
```bash
# Generate SHA256 checksums
sha256sum dist/*

# Verify download
sha256sum -c checksums.txt
```

### Update Mechanism

**Current:** Manual updates (download new version)

**Future Considerations:**
- Electron auto-updater integration
- Update notification system
- Delta updates for efficiency

---

## Performance Considerations

### Resource Usage

**Memory:**
- Electron app: ~100-200 MB
- Tor process: ~50-100 MB
- Total: ~150-300 MB

**CPU:**
- Idle: <5%
- Tor bootstrap: 10-30%
- Message transmission: <10%

**Disk:**
- Application: ~50 MB
- Tor binary: ~10-20 MB
- Tor data: ~5-10 MB
- Total: ~65-80 MB

**Network:**
- Tor bootstrap: ~1-5 MB
- Idle: ~10-50 KB/s (Tor keep-alive)
- Message: ~1-10 KB per message

### Optimization Strategies

**Startup Time:**
- Tor binary caching
- Consensus caching
- Parallel initialization

**Message Latency:**
- Tor circuit reuse
- Connection pooling
- Message batching

**Memory Usage:**
- Message history limits
- Connection limits
- Garbage collection tuning

### Scalability

**Current Limits:**
- Concurrent connections: ~100 (TCP server)
- Message size: No hard limit
- Contact list: No hard limit (localStorage)

**Bottlenecks:**
- Tor circuit building (3-10 seconds)
- Hidden Service propagation (30-60 seconds)
- Single-threaded Node.js

**Scaling Strategies:**
- Worker threads for CPU-intensive tasks
- Connection pooling
- Message queuing
- Circuit prebuilding

---
## Download
- Whitepaper : https://hackie-techie.com/Whitepaper%20EchoZero.pdf
- Download Link : https://hackie-techie.com

---
## Troubleshooting

### Common Issues

#### 1. Tor Won't Start

**Symptoms:**
- "Failed to start Tor" error
- Timeout during bootstrap

**Causes:**
- Tor binary missing
- Ports already in use
- Firewall blocking
- Network issues

**Solutions:**
```bash
# Check Tor binary
ls -la bin/tor

# Make executable (Linux/macOS)
chmod +x bin/tor

# Test Tor manually
./bin/tor --version

# Check port availability
netstat -an | grep 9050
netstat -an | grep 9051

# Kill conflicting processes
lsof -ti:9050 | xargs kill -9
lsof -ti:9051 | xargs kill -9
```

#### 2. Can't Connect to Peer

**Symptoms:**
- "Connection failed" error
- Timeout when sending message

**Causes:**
- Peer's Tor not running
- Peer's server not started
- Invalid .onion address
- Network issues

**Solutions:**
- Verify peer's .onion address
- Confirm peer's server is running
- Wait for Hidden Service propagation (2-3 minutes)
- Check Tor logs for errors

#### 3. Hidden Service Not Accessible

**Symptoms:**
- Can't receive connections
- Peers can't connect to you

**Causes:**
- Server not started
- Tor not fully bootstrapped
- Firewall blocking local port

**Solutions:**
```bash
# Check server status
# Should show "SERVER ACTIVE ON PORT 12345"

# Check Tor logs
# Should show "Opened Socks listener"

# Test local server
nc 127.0.0.1 12345
```

#### 4. High Memory Usage

**Symptoms:**
- Application using >500 MB RAM

**Causes:**
- Memory leak
- Too many connections
- Large message history

**Solutions:**
- Restart application
- Limit connection count
- Clear message history
- Update to latest version

### Debug Mode

**Enable Debug Logging:**
```bash
# Run with DevTools
npm run dev

# Check console logs
# Press F12 or Ctrl+Shift+I
```

**Tor Debug Logs:**
```javascript
// In main.js, Tor stdout is logged to console
console.log('[Tor]', output);
```

**Network Debug:**
```bash
# Monitor Tor connections
netstat -an | grep 9050

# Monitor server connections
netstat -an | grep 12345

# Check Tor circuits
# (Requires Tor control port access)
```

---

## Appendix A: Configuration Files

### package.json

```json
{
  "name": "echozero",
  "version": "1.0.0",
  "description": "EchoZero - Anonymous P2P communication over Tor network",
  "main": "main.js",
  "scripts": {
    "start": "electron .",
    "dev": "electron . --dev",
    "setup-tor": "node setup-tor.js",
    "build": "electron-builder",
    "build:win": "electron-builder --win",
    "build:mac": "electron-builder --mac",
    "build:linux": "electron-builder --linux",
    "build:all": "electron-builder -mwl"
  },
  "build": {
    "appId": "com.echozero.app",
    "productName": "EchoZero",
    "directories": {
      "output": "dist",
      "buildResources": "build"
    },
    "files": [
      "main.js",
      "preload.js",
      "renderer-chat.js",
      "index-chat.html",
      "package.json"
    ],
    "extraResources": [
      {
        "from": "bin",
        "to": "bin",
        "filter": ["**/*"]
      }
    ]
  }
}
```

---

## Appendix B: Security Best Practices

### For Users

1. **Keep Software Updated:**
   - Update EchoZero regularly
   - Update Tor binary
   - Update operating system

2. **Verify Downloads:**
   - Check SHA256 checksums
   - Download from official sources only
   - Verify digital signatures

3. **Operational Security:**
   - Don't share .onion address publicly
   - Use strong device passwords
   - Enable full disk encryption
   - Use VPN in addition to Tor (optional)

4. **Message Security:**
   - Don't share sensitive information
   - Assume messages could be logged by peer
   - Use additional encryption for sensitive data

### For Developers

1. **Code Security:**
   - Regular security audits
   - Dependency vulnerability scanning
   - Input validation on all IPC messages
   - Sanitize all user inputs

2. **Build Security:**
   - Sign installers with code signing certificate
   - Provide checksums for all releases
   - Use reproducible builds
   - Verify Tor binary authenticity

3. **Update Security:**
   - Implement secure update mechanism
   - Sign updates cryptographically
   - Use HTTPS for update checks
   - Verify update signatures

---

## Appendix C: Glossary

**Terms:**

- **.onion Address:** Special-use top-level domain for Tor Hidden Services
- **Bootstrap:** Process of Tor connecting to the network
- **Circuit:** Path through Tor network (entry → middle → exit/rendezvous)
- **Context Isolation:** Electron security feature separating renderer from Node.js
- **Hidden Service:** Tor service accessible via .onion address
- **IPC:** Inter-Process Communication between Electron processes
- **Onion Routing:** Encryption technique using multiple layers
- **Rendezvous Point:** Tor relay where client and service meet
- **SOCKS5:** Proxy protocol used by Tor
- **Tor:** The Onion Router - anonymity network

**Acronyms:**

- **CSP:** Content Security Policy
- **ED25519:** Edwards-curve Digital Signature Algorithm
- **IPC:** Inter-Process Communication
- **P2P:** Peer-to-Peer
- **SOCKS:** Socket Secure
- **TCP:** Transmission Control Protocol
- **UI:** User Interface
- **UTF-8:** Unicode Transformation Format - 8-bit

---

## Appendix D: References

### Documentation

- **Electron:** https://www.electronjs.org/docs
- **Tor Project:** https://www.torproject.org/docs
- **Node.js:** https://nodejs.org/docs
- **SOCKS Protocol:** RFC 1928

### Libraries

- **electron:** https://github.com/electron/electron
- **electron-builder:** https://github.com/electron-userland/electron-builder
- **socks:** https://github.com/JoshGlazebrook/socks

### Security

- **Tor Security:** https://www.torproject.org/docs/documentation.html
- **Electron Security:** https://www.electronjs.org/docs/tutorial/security
- **OWASP:** https://owasp.org/

---

## Appendix E: Version History

### Version 1.0.0 (2025)

**Initial Release:**
- Tor daemon integration
- Hidden Service support
- P2P TCP server
- SOCKS5 client
- Terminal-style UI
- Contact management
- Real-time messaging
- Cross-platform installers

**Features:**
- Anonymous communication via Tor
- Persistent .onion addresses
- Multi-peer support
- Real-time status updates

**Platforms:**
- Windows 10/11 (x64)
- macOS 10.13+ (Intel & Apple Silicon)
- Linux (x64)

---

## Appendix F: Future Roadmap

### Planned Features

**Version 1.1:**
- File transfer support
- Group chat functionality
- Message encryption (additional layer)
- Read receipts (optional)
- Typing indicators (optional)

**Version 1.2:**
- Voice chat over Tor
- Video chat (experimental)
- Screen sharing
- Tor bridge support

**Version 2.0:**
- Distributed hash table for peer discovery
- Blockchain-based identity
- Decentralized contact list
- Multi-device sync

### Performance Improvements

- Circuit prebuilding
- Connection pooling
- Message compression
- Optimized Tor configuration

### Security Enhancements

- Perfect forward secrecy
- Deniable authentication
- Steganography support
- Anti-forensics features

---

## Appendix G: Contributing

### Development Setup

```bash
# Clone repository
git clone https://github.com/yourusername/echozero.git
cd echozero

# Install dependencies
npm install

# Setup Tor
npm run setup-tor

# Run in development
npm run dev
```

### Code Style

- **JavaScript:** ES6+
- **Indentation:** 2 spaces
- **Quotes:** Single quotes
- **Semicolons:** Required
- **Comments:** JSDoc style

### Testing

```bash
# Run tests (when implemented)
npm test

# Run linter
npm run lint

# Run security audit
npm audit
```

### Pull Request Process

1. Fork repository
2. Create feature branch
3. Make changes
4. Test thoroughly
5. Submit pull request
6. Wait for review

---

## Appendix H: License

### MIT License

```
Copyright (c) 2025 EchoZero

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## Appendix I: Support

### Community

- **GitHub Issues:** Report bugs and request features
- **Discussions:** Ask questions and share ideas
- **Wiki:** Community-maintained documentation

### Contact

- **Email:** bangwir@proton.me
- **Website:** https://hackie-techie.com
- **IG:** @bukanperetasjahat

### Commercial Support

For enterprise deployments and custom development:
- **Email:** bangwir@proton.me
- **Response Time:** 24-48 hours
- **Services:** Custom features, training, consulting

---

**Document Version:** 1.0.0  
**Last Updated:** 2025  
**Authors:** @bukanperetasjahat
**Status:** Complete

---

*End of Technical Documentation*
