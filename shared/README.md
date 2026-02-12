# Shared Components

## Overview

This directory contains shared components, libraries, and utilities used across all Sverkan services. The goal is to maintain consistency, reduce duplication, and ensure all services follow the same standards.

## Core Libraries

### 1. Design System
**Sverkan UI Component Library**

#### Brand Colors
```scss
$sverkan-blue: #005293;    // Primary brand color
$sverkan-gold: #FECB00;    // Accent color
$white: #FFFFFF;           // Background
$frosted-glass: rgba(255, 255, 255, 0.8); // Overlays
```

#### Components
- Buttons (primary, secondary, tertiary)
- Form inputs (text, select, checkbox, radio)
- Navigation (dock, breadcrumbs, tabs)
- Cards and containers
- Modals and dialogs
- Notifications and alerts
- Data tables
- Charts and visualizations

#### Typography
- **Primary Font:** Inter (web-safe, highly legible)
- **Headings:** 24px to 48px, bold
- **Body Text:** 16px, regular
- **Small Text:** 14px, for labels and captions

### 2. Authentication Library
**@sverkan/auth**

Shared authentication utilities for all services:

```javascript
import { SverkanAuth } from '@sverkan/auth';

// Initialize
const auth = new SverkanAuth({
  service: 'sverkan-edu',
  environment: 'production'
});

// Check authentication
const isAuthenticated = await auth.isAuthenticated();

// Get current user
const user = await auth.getCurrentUser();

// Logout
await auth.logout();
```

### 3. API Client
**@sverkan/api-client**

Standardized API communication:

```javascript
import { SverkanAPI } from '@sverkan/api-client';

const api = new SverkanAPI({
  baseUrl: process.env.API_BASE_URL,
  auth: true
});

// Make authenticated requests
const data = await api.get('/users/profile');
await api.post('/documents', { title: 'New Doc' });
```

### 4. State Management
**@sverkan/state**

Shared state management using modern patterns:

```javascript
import { createStore } from '@sverkan/state';

const store = createStore({
  user: null,
  settings: {},
  notifications: []
});

// Subscribe to changes
store.subscribe('user', (user) => {
  console.log('User changed:', user);
});
```

### 5. Utilities
**@sverkan/utils**

Common utility functions:

- Date formatting (Swedish locale)
- Currency formatting (SEK)
- Personal number validation
- Input sanitization
- Error handling
- Logging

```javascript
import { formatPersonNumber, formatCurrency } from '@sverkan/utils';

const formatted = formatPersonNumber('199001011234'); // 1990-01-01-1234
const price = formatCurrency(12345); // 12 345 kr
```

## Shared Services

### 1. Analytics Service
Track usage across all Sverkan services:

- Event tracking
- Page views
- User flows
- Performance monitoring
- Error reporting

Privacy-first: No third-party analytics, all data stays in Sweden.

### 2. Notification Service
Unified notification system:

- In-app notifications
- Push notifications
- Email notifications
- SMS notifications (critical only)

### 3. Feature Flags
Enable/disable features across services:

```javascript
import { featureFlags } from '@sverkan/feature-flags';

if (featureFlags.isEnabled('new-ui')) {
  // Use new UI
}
```

### 4. Translation Service
Multi-language support:

```javascript
import { t } from '@sverkan/i18n';

console.log(t('common.welcome')); // "Välkommen"
```

Supported languages:
- Swedish (sv-SE) - Primary
- English (en-US)
- Arabic (ar)
- Somali (so)
- Persian (fa)
- Finnish (fi)

## Development Standards

### Code Style
- **JavaScript/TypeScript:** ESLint with Sverkan config
- **CSS/SCSS:** Stylelint with Sverkan config
- **Formatting:** Prettier with consistent settings

### Testing
- **Unit Tests:** Jest
- **Integration Tests:** Playwright
- **E2E Tests:** Cypress
- **Coverage Target:** 80% minimum

### Documentation
- JSDoc for all public APIs
- README for each package
- Examples and usage guides
- API documentation generated from code

## Build & Deploy

### Package Management
All shared packages published to private npm registry:

```bash
npm install @sverkan/auth
npm install @sverkan/ui
npm install @sverkan/api-client
```

### Versioning
Semantic versioning (SemVer):
- Major: Breaking changes
- Minor: New features
- Patch: Bug fixes

### CI/CD
- Automated testing on every PR
- Automatic publishing on merge to main
- Changelog generation
- Version bumping

## Security Standards

### Code Security
- Regular dependency updates
- Automated vulnerability scanning
- Security headers enforced
- Input validation everywhere
- Output encoding/escaping

### Data Protection
- No sensitive data in logs
- Encryption for data at rest and in transit
- Secure session management
- CSRF protection
- XSS prevention

## Accessibility

All shared components must meet:
- WCAG 2.1 AA standards
- Keyboard navigation
- Screen reader support
- High contrast mode
- Focus indicators

## Performance

### Optimization Guidelines
- Code splitting for large modules
- Lazy loading for components
- Image optimization
- Caching strategies
- Bundle size monitoring

### Monitoring
- Core Web Vitals tracking
- Resource timing
- Long task detection
- Memory leak detection

## Contributing

### Adding New Shared Components

1. Discuss need with team
2. Create RFC (Request for Comments)
3. Implement with tests
4. Update documentation
5. Submit PR for review
6. Publish to registry after approval

### Requesting Changes

1. Open issue describing the need
2. Discuss with maintainers
3. Submit PR with changes
4. Ensure all tests pass
5. Update affected services

## Package Structure

```
shared/
├── packages/
│   ├── auth/           # Authentication library
│   ├── ui/             # UI component library
│   ├── api-client/     # API communication
│   ├── state/          # State management
│   ├── utils/          # Common utilities
│   ├── i18n/           # Internationalization
│   └── feature-flags/  # Feature flag system
├── docs/               # Documentation
├── examples/           # Usage examples
└── tools/              # Build tools and scripts
```

## Roadmap

- [x] Core UI components
- [x] Authentication library
- [x] API client
- [ ] Advanced analytics
- [ ] A/B testing framework
- [ ] Performance monitoring dashboard
- [ ] Automated accessibility testing
- [ ] Component playground/storybook
- [ ] Design tokens system
- [ ] Mobile component library (React Native)

---

**Shared Components: Building blocks for Sweden's digital future.**
