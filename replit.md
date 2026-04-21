# Quantum-Enhanced Blockchain System

## Project Overview

This is an advanced quantum-enhanced blockchain system that integrates theoretical quantum cryptography with practical blockchain implementation. The system demonstrates enhanced security through:

- **BB84 Quantum Key Distribution (QKD)** protocol simulation
- **CRYSTALS-Dilithium** post-quantum cryptographic signatures
- **Quantum Random Number Generation** with entropy quality assessment
- **Real-time blockchain operations** with quantum-enhanced mining
- **Comprehensive monitoring dashboard** for all quantum and blockchain metrics
- **PayPal Wallet Integration** with deposits, P2P transfers, and withdrawals
- **Local Username/Password Authentication** with automatic quantum wallet generation

## Architecture

### System Layers

```
┌─────────────────────────────────────────────────────────┐
│          APPLICATION LAYER (React SPA + REST API)      │
├─────────────────────────────────────────────────────────┤
│        BLOCKCHAIN LAYER (Core, Mining, Consensus)      │
├─────────────────────────────────────────────────────────┤
│       QUANTUM CRYPTOGRAPHY LAYER (QKD + Signatures)    │
├─────────────────────────────────────────────────────────┤
│   ENTROPY LAYER (Quantum RNG + Quality Assessment)     │
├─────────────────────────────────────────────────────────┤
│   NETWORK LAYER (WebSocket + Node Management)          │
├─────────────────────────────────────────────────────────┤
│           STORAGE LAYER (In-Memory for MVP)            │
└─────────────────────────────────────────────────────────┘
```

### Technology Stack

**Frontend:**
- React with TypeScript
- Wouter for routing
- TanStack Query for data fetching
- Recharts for data visualization
- Shadcn UI components with Tailwind CSS
- IBM Plex Sans & Mono fonts (Carbon Design System inspired)

**Backend:**
- Node.js with Express
- TypeScript
- WebSocket for real-time updates
- PostgreSQL with Drizzle ORM for persistent storage
- Custom quantum cryptography implementations
- PayPal SDK (@paypal/paypal-server-sdk) for payment processing
- Local authentication with SHA-256 password hashing and express-session

## Project Structure

```
├── client/                 # Frontend application
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   │   ├── ui/       # Shadcn UI primitives
│   │   │   ├── app-sidebar.tsx
│   │   │   ├── metric-card.tsx
│   │   │   ├── status-badge.tsx
│   │   │   ├── theme-provider.tsx
│   │   │   └── theme-toggle.tsx
│   │   ├── pages/        # Route pages
│   │   │   ├── dashboard.tsx      # Main metrics & monitoring
│   │   │   ├── blocks.tsx         # Block explorer
│   │   │   ├── transactions.tsx   # Transaction management
│   │   │   ├── quantum.tsx        # Quantum metrics (BB84, Dilithium)
│   │   │   ├── network.tsx        # Network nodes
│   │   │   ├── analytics.tsx      # Performance analytics
│   │   │   └── not-found.tsx
│   │   ├── lib/          # Utilities
│   │   └── App.tsx       # Main app with routing
│   └── index.html
├── server/                # Backend application
│   ├── routes.ts         # API routes & WebSocket
│   ├── storage.ts        # Storage interface & implementation
│   └── vite.ts           # Vite dev server config
├── shared/               # Shared types and schemas
│   └── schema.ts         # Data models (Drizzle schemas + TypeScript types)
└── design_guidelines.md  # UI/UX design specifications
```

## Data Models

### Core Entities

1. **QuantumKey** - BB84 protocol key distribution records
   - Alice/Bob basis and bits
   - Sifted and final keys
   - QBER (Quantum Bit Error Rate)
   - Eavesdropping detection

2. **EntropyRecord** - Quantum random number generation
   - Random bits
   - Quality score and Shannon entropy
   - Timestamp

3. **Transaction** - Blockchain transactions
   - From/to addresses
   - Amount
   - Quantum signature and public key
   - Entropy ID reference
   - Status (pending/verified/failed)

4. **Block** - Blockchain blocks
   - Index, timestamp, hash
   - Transactions array
   - Previous hash, nonce, difficulty
   - Quantum metadata (entropy ID, signature count, QBER average)
   - Merkle root

5. **NetworkNode** - P2P network participants
   - Node ID and address
   - Status and last seen
   - Block height
   - Quantum key count

6. **PerformanceMetrics** - System performance tracking
   - TPS, block time, QBER averages
   - Quantum key generation rate
   - Signature/verification timing
   - Active nodes count

7. **User** - User accounts with local authentication
   - Unique user ID (UUID)
   - Username, email, and hashed password (SHA-256)
   - Automatically generated quantum wallet address (format: QW + 40 hex chars)
   - Wallet balance for deposits/transfers/withdrawals

8. **PaymentTransaction** - Payment processing records
   - User ID reference
   - Type (deposit/withdrawal)
   - Amount and currency
   - PayPal order ID and payout batch ID
   - Razorpay order ID and payment ID (for UPI payments)
   - Quantum signature fields (signature, public key, entropy ID)
   - Status tracking (pending/completed/failed)

9. **WalletHistory** - Complete transaction history
   - User ID reference
   - Transaction type (deposit/transfer/withdrawal)
   - Amount with before/after balance tracking
   - Related payment transaction reference
   - Timestamp and description

## Key Features

### Dashboard
- Real-time metrics (TPS, block height, active nodes, QBER)
- Live transaction feed with quantum signature status
- Mining status with entropy quality indicators
- 24-hour TPS and QBER trend charts

### Block Explorer
- Paginated block list with quantum metadata
- Detailed block view with all transactions
- QBER status badges
- Quantum signature verification indicators

### Transaction Management
- Create quantum-signed transactions
- Select CRYSTALS-Dilithium security level (2, 3, or 5)
- Transaction pool visualization
- Search and filter capabilities
- Status tracking (pending/verified/failed)

### Quantum Metrics
- **BB84 QKD Status:**
  - Qubit generation rate monitoring
  - Basis distribution (Rectilinear vs Diagonal)
  - QBER history with threshold visualization
  - Eavesdropping detection events

- **CRYSTALS-Dilithium Performance:**
  - Key generation timing
  - Signature generation timing
  - Verification timing
  - Security level distribution
  - Success rate tracking

- **Entropy Quality:**
  - Real-time quality score
  - Shannon entropy assessment
  - Quality history charts

### Network Nodes
- Node status monitoring (online/syncing/offline)
- Block height synchronization tracking
- Quantum key counts
- Consensus state visualization
- Average latency metrics

### Analytics
- Transaction throughput over time
- Block mining time progression
- Quantum operations performance trends
- Network activity metrics
- Multi-axis charts for comprehensive analysis

### Wallet & Payments
- **Wallet Dashboard:**
  - Display wallet balance and quantum address
  - Copy address to clipboard functionality
  
- **Deposit System:**
  - **PayPal Integration** (International):
    - Secure PayPal integration with server-side verification
    - Creates PayPal order on backend
    - Opens PayPal sandbox for payment approval
    - Captures and verifies payment before crediting wallet
    - Amount validation prevents arbitrary balance manipulation
  
  - **UPI Integration** (India) with Quantum Security:
    - Razorpay payment gateway supporting UPI, Google Pay, PhonePe, Paytm
    - Every UPI transaction is quantum-signed with CRYSTALS-Dilithium
    - Security level 3 (512-bit lattice parameters) for post-quantum protection
    - Server-side signature verification before wallet credit
    - Quantum entropy generation for each transaction
    - Dual verification: Razorpay signature + CRYSTALS-Dilithium signature
    - **⚠️ IMPORTANT - Test Mode Limitation:**
      - Razorpay TEST mode keys only work with Razorpay test payment methods
      - Real UPI apps (GPay/PhonePe/Paytm) will show "invalid user payment address" error in TEST mode
      - For testing: Use Razorpay's test cards/UPI (not real payment apps)
      - For live payments: Complete Razorpay KYC verification and use LIVE API keys
  
- **Peer-to-Peer Transfers:**
  - Send funds to other wallet addresses
  - Creates blockchain transactions with quantum signatures
  - Balance validation and insufficient funds checking
  - Updates both sender and recipient balances atomically
  
- **Withdrawal System:**
  - Withdraw funds to PayPal account
  - Balance verification before withdrawal
  - PayPal payout batch creation
  - Transaction history tracking
  
- **Transaction History:**
  - Complete activity log of all wallet operations
  - Shows before/after balance for each transaction
  - Related payment transaction references
  - Timestamps and detailed descriptions

## Design System

- **Color Scheme:** Based on Carbon Design System principles
- **Typography:** IBM Plex Sans (UI) and IBM Plex Mono (code/data)
- **Theme:** Dark mode by default with light mode support
- **Components:** Professional, data-dense layouts with clear hierarchy
- **Charts:** Consistent color palette using HSL variables
- **Interactions:** Subtle hover/active states, smooth transitions

## API Endpoints (To be implemented)

- `GET /api/dashboard/stats` - Dashboard statistics
- `GET /api/transactions` - All transactions
- `GET /api/transactions/recent` - Recent transactions
- `GET /api/transactions/pool-stats` - Pool statistics
- `POST /api/transactions` - Create new transaction
- `GET /api/blocks` - All blocks
- `GET /api/mining/status` - Current mining status
- `GET /api/quantum/bb84-status` - BB84 QKD metrics
- `GET /api/quantum/dilithium-performance` - Dilithium performance
- `GET /api/quantum/entropy-quality` - Entropy quality metrics
- `GET /api/network/nodes` - Network nodes
- `GET /api/network/stats` - Network statistics
- `GET /api/analytics/*` - Various analytics endpoints

## WebSocket Events (To be implemented)

- `transaction:new` - New transaction created
- `block:mined` - New block mined
- `mining:progress` - Mining progress update
- `qber:alert` - QBER threshold exceeded
- `node:status` - Node status change

## Development Status

### Phase 1: Schema & Frontend ✅
- Complete data model definitions
- All UI components built
- Responsive design implemented
- Dark/light theme support
- Comprehensive data visualization

### Phase 2: Backend (In Progress)
- Quantum cryptography implementations
- Blockchain core logic
- API endpoints
- WebSocket server
- Storage layer

### Phase 3: Integration (Pending)
- Connect frontend to backend
- Real-time updates via WebSocket
- End-to-end testing
- Performance optimization

## Running the Application

```bash
npm install
npm run dev
```

The application will start on port 5000 with:
- Frontend: Vite dev server
- Backend: Express API server
- WebSocket: Real-time communication

## Security Considerations

- BB84 protocol provides quantum-safe key distribution
- CRYSTALS-Dilithium provides post-quantum signature security
- Entropy quality monitoring ensures cryptographic strength
- QBER monitoring detects potential eavesdropping
- All signatures verified before block inclusion
- Local authentication with SHA-256 password hashing
- Session-based authentication with PostgreSQL session store
- PayPal integration with server-side verification
- Razorpay/UPI payments secured with CRYSTALS-Dilithium quantum cryptography
- Dual-layer payment verification: Provider signature + Quantum signature

## Future Enhancements

- Persistent database integration (PostgreSQL)
- Full P2P network implementation (50+ nodes)
- Privacy amplification for BB84 keys
- Formal security proof validation
- Advanced fork resolution with quantum weighting
- Parallel processing optimization (80+ TPS target)
- Error correction protocols

---

**Project Type:** Research & Development - Quantum Blockchain
**Last Updated:** 2025
