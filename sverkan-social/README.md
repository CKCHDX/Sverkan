# Sverkan Social - The Community

## Overview

Sverkan Social is a verified social network where every user is a real, verified person. It provides structured, safe spaces for communities to connect, organize, and thrive.

## Core Principles

### Verified Connection
- **Real People Only:** Every account linked to Sverkan ID
- **No Bots, No Trolls:** Verification eliminates fake accounts and bad actors
- **Trust by Design:** Confidence in every interaction
- **Privacy First:** Control exactly what you share and with whom

## Key Features

### 1. Structured Groups
Dedicated spaces for different aspects of life:

#### Class Groups
- Homework help and study coordination
- Schedule sharing and event planning
- Teacher-moderated communication
- Resource sharing

#### Workplace Communities
- Project collaboration
- Company announcements
- Social events and networking
- Department-specific channels

#### Housing Associations (BRF)
- Board communications
- Maintenance updates
- Booking common areas
- Neighbor networking

#### Sports Teams & Clubs
- Practice schedules
- Match results and statistics
- Member coordination
- Event organization

#### Local Communities
- Neighborhood watch
- Local recommendations
- Community projects
- Area-specific discussions

### 2. Event Management
Integrated calendar system for organizing community activities:

- **Class Trips:** Coordinate school excursions and field trips
- **Community Meetings:** BRF annual meetings, board meetings
- **Local Events:** Festivals, markets, community gatherings
- **Sports Events:** Matches, practices, tournaments
- **Social Gatherings:** Parties, meetups, celebrations

Features:
- RSVP tracking
- Automated reminders
- Shared calendars
- Event photos and memories

### 3. Safe Communication
- **Moderation Tools:** Community moderators can manage content
- **Reporting System:** Easy reporting of inappropriate behavior
- **Age-Appropriate Spaces:** Different rules for youth and adult groups
- **Transparency:** Clear community guidelines and enforcement

### 4. Content Sharing
- **Photos & Videos:** Share memories with your communities
- **Documents:** Collaborate on community documents
- **Polls:** Gather opinions and make decisions together
- **Announcements:** Important updates reach everyone

## Privacy Controls

### Granular Sharing
- Choose who sees each post (specific groups, all groups, or public)
- Profile visibility controls
- Block and mute functionality
- Export your data at any time

### Group Privacy Levels
- **Private:** Invite-only, content hidden from non-members
- **Closed:** Visible to find, but content requires membership
- **Public:** Open to all verified Sverkan users

## Community Guidelines

1. **Respect:** Treat others with dignity and courtesy
2. **Authenticity:** Be yourself, no impersonation
3. **Safety:** No harassment, threats, or illegal content
4. **Privacy:** Respect others' privacy and boundaries
5. **Constructive:** Focus on building positive communities

## Technical Architecture

### Components
- **Feed Service:** Personalized content delivery
- **Group Service:** Manage communities and memberships
- **Event Service:** Calendar and RSVP management
- **Notification Service:** Real-time updates and alerts
- **Moderation Service:** Content filtering and reporting

### Data Storage
- Content stored on Swedish servers
- End-to-end encryption for private messages
- Automatic content expiration options
- Right to be forgotten implementation

## Integration with Other Sverkan Services

- **Sverkan ID:** Verified identity for all users
- **Sverkan Secure:** Secure document sharing within groups
- **Sverkan City:** Local marketplace visibility for communities
- **Sverkan Edu:** School groups automatically created
- **Sverkan Gov:** Municipal communications and civic engagement

## For Moderators

### Moderation Dashboard
- Review reported content
- Manage member behavior
- Set group rules and guidelines
- Analytics on group health and engagement

### Tools
- Content removal
- Member warnings and bans
- Automated filters for common issues
- Appeal process for disputed decisions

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

# Start with mock data
npm run dev:mock
```

## Accessibility

- **Screen Reader Support:** Full accessibility for visually impaired users
- **Keyboard Navigation:** Complete keyboard control
- **High Contrast Mode:** For users with vision difficulties
- **Simple Language Option:** Simplified Swedish for easier comprehension

## Roadmap

- [x] Group creation and management
- [x] Event calendar
- [x] Basic moderation tools
- [ ] Advanced content discovery
- [ ] Video streaming for events
- [ ] Integration with municipal services
- [ ] Enhanced moderation AI
- [ ] Multi-language support for immigrant communities

---

**Sverkan Social: Real people. Real communities.**
