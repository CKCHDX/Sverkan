# Sverkan ID - The Key

## Overview

Sverkan ID is the foundational identity layer for the entire Sverkan ecosystem. It provides secure, verified digital identity for all Swedish citizens, replacing passwords with seamless authentication.

## Core Features

### 1. Verified Digital Identity
- **Native BankID Integration:** Leverage Sweden's trusted BankID system for authentication
- **One Identity, All Services:** Single sign-on for all Sverkan services and partner government sites
- **Zero Passwords:** Eliminate password fatigue and security risks

### 2. Digital Wallet
Store and manage your essential documents securely:
- Driver's License
- CSN Student Card
- Library Card
- Vaccination Records
- National ID
- Health Insurance Card

### 3. Privacy & Security
- **End-to-End Encryption:** All identity data is encrypted at rest and in transit
- **Swedish Sovereignty:** Data stored exclusively on Swedish soil
- **GDPR Compliant:** Full transparency and control over your personal data
- **Biometric Support:** Face ID and fingerprint authentication on supported devices

## Technical Architecture

### Authentication Flow
1. User initiates login to any Sverkan service
2. Sverkan ID prompts for BankID authentication
3. BankID verifies user identity
4. Sverkan ID issues secure session token
5. User is seamlessly authenticated across all services

### APIs
- `/auth/login` - Initiate authentication
- `/auth/verify` - Verify BankID token
- `/auth/session` - Manage user sessions
- `/wallet/documents` - Access digital documents
- `/wallet/add` - Add new documents
- `/profile` - User profile management

## Security Standards

- **OAuth 2.0 / OpenID Connect** for authorization
- **JWT tokens** with short expiration times
- **Multi-factor authentication** with BankID
- **Audit logging** for all authentication events
- **Rate limiting** to prevent brute force attacks

## Integration

Sverkan ID can be integrated into any service using our SDK:

```javascript
import { SverkanID } from '@sverkan/id-sdk';

const auth = new SverkanID({
  clientId: 'your-client-id',
  redirectUri: 'your-callback-url'
});

// Initiate login
auth.login();

// Get current user
const user = await auth.getCurrentUser();
```

## Development Setup

```bash
# Install dependencies
npm install

# Configure environment
cp .env.example .env

# Start development server
npm run dev

# Run tests
npm test
```

## Roadmap

- [x] BankID integration
- [x] Digital wallet foundation
- [ ] Support for more document types
- [ ] EU Digital Identity Wallet compatibility
- [ ] Biometric authentication
- [ ] Hardware security key support

---

**Sverkan ID: Your key to Sweden's digital future.**
