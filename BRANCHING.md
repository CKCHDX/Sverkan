# Sverkan Branch Strategy

## Overview

The Sverkan repository uses a component-based branching strategy. Each major component of the platform has its own development branch, allowing teams to work independently while maintaining integration points.

## Branch Structure

### Component Branches

Each Sverkan component has a dedicated long-lived branch:

1. **`sverkan-id`** - Identity and authentication system
   - BankID integration
   - Digital wallet
   - Session management
   - API for all authentication flows

2. **`sverkan-edu`** - Education platform
   - Student portal
   - Teacher command center
   - Assignment management
   - Klar integration

3. **`sverkan-social`** - Social networking platform
   - Verified social network
   - Group management
   - Event calendar
   - Community features

4. **`sverkan-city`** - Marketplace and local services
   - Trusted marketplace
   - Service booking
   - Housing management
   - Circular economy tools

5. **`sverkan-secure`** - Cloud storage and collaboration
   - Encrypted file storage
   - Collaboration suite (Docs, Sheets, Slides)
   - Secure sharing
   - Swedish data sovereignty

6. **`sverkan-gov`** - Government services integration
   - Citizen services
   - Document management
   - Democratic participation
   - Municipal integration

### Main Branch

The `main` branch serves as the integration point and contains:
- Overall project documentation
- Architecture overview
- Shared component specifications
- Cross-component integration documentation
- Release planning

**Note:** The main branch does not contain working code, only documentation and structure. All development happens in component branches.

## Development Workflow

### Working on a Component

1. **Checkout the component branch**
   ```bash
   git checkout sverkan-edu  # or any other component
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/assignment-grading
   ```

3. **Develop and test**
   - Make your changes
   - Write tests
   - Ensure all tests pass

4. **Submit a pull request**
   - PR should target the component branch (not main)
   - Include description and testing notes
   - Request review from component maintainers

5. **Merge to component branch**
   - After approval, merge to component branch
   - Delete feature branch

### Cross-Component Integration

When a feature requires changes across multiple components:

1. **Create feature branches in each component**
   ```bash
   git checkout sverkan-edu
   git checkout -b feature/shared-documents
   
   git checkout sverkan-secure
   git checkout -b feature/shared-documents
   ```

2. **Coordinate development**
   - Work on both branches in parallel
   - Ensure APIs are compatible
   - Test integration locally

3. **Submit coordinated PRs**
   - Link PRs in descriptions
   - Merge in dependency order
   - Test integration after merge

## Branch Protection

### Component Branches (Protected)
- Require pull request reviews
- Require status checks to pass
- No direct commits to component branches
- No force pushes

### Main Branch (Protected)
- Require pull request reviews
- Only documentation updates allowed
- No code deployments from main

## Release Strategy

### Component Releases

Each component can be released independently:

1. Tag the component branch with version
   ```bash
   git tag sverkan-edu-v1.2.3
   ```

2. Deploy component to staging
3. Run integration tests
4. Deploy to production

### Platform Releases

For coordinated platform releases:

1. Tag compatible versions across components
2. Create release notes in main branch
3. Deploy all components in sequence
4. Run full platform integration tests

## Continuous Integration

### Component CI

Each component branch has its own CI pipeline:
- Run unit tests
- Run integration tests
- Build component
- Deploy to component staging environment

### Integration CI

Main branch has platform integration tests:
- Test cross-component APIs
- Test authentication flow across services
- Test data sharing between components
- Performance testing

## Migration from Traditional Git Flow

The Sverkan project uses component branches instead of the traditional Git Flow because:

1. **Independent Development:** Teams can work without blocking each other
2. **Microservices Architecture:** Each component is a separate service
3. **Scalability:** Easy to add new components
4. **Clear Ownership:** Each team owns their component branch
5. **Faster Releases:** Components can be released independently

## Best Practices

### Do's
- ✅ Keep component branches up-to-date with latest changes
- ✅ Write comprehensive tests before merging
- ✅ Document API changes that affect other components
- ✅ Coordinate with other teams for cross-component features
- ✅ Tag releases with semantic versioning

### Don'ts
- ❌ Don't commit directly to component branches
- ❌ Don't merge main into component branches (documentation only)
- ❌ Don't break API contracts without coordination
- ❌ Don't skip code review
- ❌ Don't deploy without testing

## Component Maintainers

Each component has designated maintainers:

- **Sverkan ID:** Identity team
- **Sverkan Edu:** Education team
- **Sverkan Social:** Social team
- **Sverkan City:** Marketplace team
- **Sverkan Secure:** Security team
- **Sverkan Gov:** Government services team

## Questions?

For questions about the branching strategy:
- Review this document
- Check component-specific README files
- Contact the platform architecture team
- Open an issue for clarification

---

**One Country. One System. Clear Branches.**
