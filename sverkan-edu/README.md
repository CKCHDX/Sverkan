# Sverkan Edu - The School

## Overview

Sverkan Edu is a comprehensive education platform designed to replace fragmented tools like Google Classroom, Teams, and Zoom with a unified, distraction-free learning environment.

## For Students

### Distraction-Free Learning Hub
- **Unified Dashboard:** View all assignments, grades, and schedules in one clean interface
- **Clear Prioritization:** Automatic sorting of tasks by due date and importance
- **Progress Tracking:** Visual representation of learning progress across all subjects
- **Offline Access:** Download course materials for offline study

### Integrated Tools
- **Klar Research:** Built-in search engine powered by Klar, filtering out distractions and tracking
- **Note Taking:** Digital notebooks synced across all devices
- **Assignment Submission:** Simple drag-and-drop submission system
- **Communication:** Direct messaging with teachers and classmates (moderated)

## For Teachers

### Command Center
A powerful dashboard that puts teachers in complete control:

- **Content Distribution:** Push lessons, assignments, and resources directly to student devices
- **Classroom Management:** Lock student devices during exams, control screen visibility
- **Assessment Tools:** Grade assignments with rubrics, provide inline feedback
- **Analytics:** Track student engagement, completion rates, and performance
- **Parent Communication:** Secure messaging and progress reports

### Course Creation
- **Lesson Planning:** Structured templates for lesson creation
- **Resource Library:** Access to shared educational resources
- **Assignment Builder:** Create diverse assessment types (essays, quizzes, projects)
- **Collaborative Grading:** Work with other teachers on rubrics and standards

## For Administrators

### School Management
- **Scheduling:** Automated timetable creation and management
- **Resource Allocation:** Manage classrooms, devices, and materials
- **Reporting:** Generate compliance and performance reports
- **Integration:** Connect with existing school management systems (Skolverket data)

## Key Features

### 1. Device Management
- **Remote Control:** Teachers can lock devices during exams
- **Screen Monitoring:** See what students are viewing (with privacy controls)
- **App Restrictions:** Limit access to specific applications during class time

### 2. Klar Integration
- **Safe Browsing:** Integrated browser with content filtering
- **Research Tools:** Citation management and plagiarism detection
- **Swedish Content Priority:** Prioritize Swedish educational resources

### 3. Collaboration
- **Group Projects:** Tools for collaborative work with version control
- **Peer Review:** Structured peer feedback mechanisms
- **Study Groups:** Virtual study rooms with video conferencing

### 4. Accessibility
- **Text-to-Speech:** Built-in reading support for all content
- **Translation:** Automatic translation for multilingual students
- **Customizable Interface:** Adjust text size, colors, and layout for different needs

## Technical Architecture

### Components
- **Student Portal:** Web and native apps for students
- **Teacher Dashboard:** Comprehensive classroom management interface
- **Admin Console:** School-wide administration tools
- **API Gateway:** Integration with other Sverkan services and external systems

### Data Storage
- All student data stored on Swedish servers
- Encrypted at rest and in transit
- GDPR compliant with parental consent for students under 15
- Regular automated backups

## Integration with Other Sverkan Services

- **Sverkan ID:** Single sign-on for all students and teachers
- **Sverkan Secure:** Document storage and collaboration
- **Sverkan Social:** Verified class groups and school communities
- **Sverkan City:** Access to educational resources and local libraries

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

# Start with student role
npm run dev:student

# Start with teacher role
npm run dev:teacher
```

## Privacy & Safety

- **Child Protection:** Age-appropriate content filtering
- **Moderation:** All communications monitored for safety (transparent to parents)
- **Data Minimization:** Only collect necessary educational data
- **Parent Dashboard:** Parents can view their child's activity and progress

## Roadmap

- [x] Basic assignment management
- [x] Grade tracking
- [x] Teacher command center
- [ ] Advanced analytics and AI-powered insights
- [ ] VR/AR learning experiences
- [ ] Expanded Klar integration
- [ ] Parent mobile app
- [ ] Integration with national curriculum standards

---

**Sverkan Edu: Where learning comes first.**
