# Sverkan: The Digital Nation

**"Ett Land. Ett System. En Framtid."**  
*(One Country. One System. One Future.)*

## Overview

Sverkan is the unified operating layer for Sweden's digital life. It is a sovereign, secure, and seamless ecosystem that replaces fragmented foreign software with a single, powerful Swedish standard. Pre-installed on school and government devices, it connects every citizen—from students to professionals—in one protected digital world.

## The Purpose

To restore digital sovereignty and simplicity. Sverkan eliminates the chaos of managing dozens of apps (Teams, Google Classroom, Zoom, Slack) by unifying identity, communication, education, and services into one beautiful, secure interface that just works.

## Architecture: One App, Five Worlds

Sverkan is a single super-application with six distinct components that adapt to your role:

### 1. Sverkan ID (The Key)
**The Foundation:** Your verified digital identity.

- **No more passwords:** Seamless access to all Sverkan services
- **Seamless Access:** Log in instantly to all Sverkan services and partnered government sites using native BankID integration
- **Digital Wallet:** Securely holds your Driver's License, CSN card, Library card, and vaccination records

### 2. Sverkan Edu (The School)
**For Students:** A distraction-free learning hub. Assignments, grades, and schedules in one clear view.

- **For Teachers:** A powerful "Command Center." Push content to student screens, lock devices during exams, and grade assignments effortlessly
- **Klar Integration:** Built-in research tools powered by Klar Search, filtering out distractions and tracking

### 3. Sverkan Social (The Community)
**Verified Connection:** A clean, safe social network where every user is a real, verified person.

- **No bots, no trolls:** Every user is verified through Sverkan ID
- **Structured Groups:** Dedicated spaces for your class, your workplace, your housing association (BRF), or sports team
- **Events:** Integrated calendar for class trips, community meetings, and local events

### 4. Sverkan City (The Marketplace)
**Trusted Trade:** Buy and sell goods (replacing Blocket) with total confidence—every seller is ID-verified.

- **Local Services:** Book laundry times, schedule doctor appointments, or find local craftsmen directly through the app
- **Circular Economy:** Built-in tools for borrowing and sharing resources within your local community

### 5. Sverkan Secure (The Vault)
**Sovereign Cloud:** Encrypted file storage hosted physically in Sweden. Data never crosses the border.

- **Secure Sharing:** Collaborate on documents (Docs, Sheets, Slides) in real-time without US surveillance
- **Vault:** A private, encrypted folder for your most sensitive personal documents

### 6. Sverkan Gov (The Government)
**Digital Services:** Direct access to government services and information.

- **Citizen Services:** Access to public records, tax information, and government communications
- **Municipal Integration:** Connect with your local municipality for permits, applications, and services
- **Democratic Participation:** Voting, petitions, and civic engagement tools

## Design Philosophy

### "Functionality meets Beauty"

**Visuals:**
- Clean, airy Scandinavian design
- Deep "Sverkan Blue" (#005293) and warm "Gold" (#FECB00) accents against crisp white and frosted glass surfaces

**The Dock:**
- A unified navigation bar that lets you glide between Edu, Social, and City with a single click

**Accessibility:**
- High-legibility typography and simplified interfaces ensure that everyone, from 7-year-olds to 90-year-olds, can participate fully

## Technical Stack

Each component is developed as a modular service that integrates seamlessly with the Sverkan ecosystem while maintaining independence for scalability and maintenance.

## Repository Structure

```
sverkan/
├── sverkan-id/          # Identity and authentication service
├── sverkan-edu/         # Education platform
├── sverkan-social/      # Social networking platform
├── sverkan-city/        # Marketplace and local services
├── sverkan-secure/      # Encrypted storage and collaboration
├── sverkan-gov/         # Government services integration
└── shared/              # Shared components and libraries
```

---

**Sverkan is not just an app. It is the digital home of Sweden.**
