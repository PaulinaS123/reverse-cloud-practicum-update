# Reverse Cloud — Practicum Progress Update

**December 2026 | Application Development BAS | North Seattle College**

## Project Overview

Reverse Cloud is a Progressive Web Application (PWA) designed to improve access to educational resources during Canvas outages. The project aims to transform exported Canvas course packages (IMSCC files) into an organized, readable experience that allows instructors and students to access essential course materials when the primary learning management system is unavailable.

Our goal is not to replace Canvas, but to provide a reliable backup solution that supports academic continuity.

## My Role

My primary role within the team is UX and Product Design, focusing on understanding user needs, defining product requirements, and translating research findings into practical design solutions that support the development process.

## Work Completed

Over the past four weeks, my contributions have focused on the following areas:

### User Research and Requirements

- Analyzed findings from five instructor interviews.
- Identified recurring pain points related to course accessibility, grading, communication, and backup management.
- Synthesized research findings into key themes and design opportunities.
- Developed a current-state user journey map.
- Translated user needs into functional and design requirements.
- Contributed to defining the product scope based on user needs and technical feasibility.

### Information Architecture and User Flows

- Developed information architecture for instructor and student experiences.
- Created user flows representing course backup, navigation, and access to course materials.
- Established different functionality and access requirements for instructors and students.
- Prioritized a simplified, read-only experience for students.
- Organized course content to support intuitive navigation and information discovery.

### Wireframes and Design System

- Developed instructor and student dashboard wireframes in Figma.
- Designed navigation structures, course overviews, modules, and assignment views.
- Refined interface layouts through multiple design iterations.
- Added design annotations to communicate component behavior and functionality.
- Established visual design guidelines, including typography, color palettes, spacing, and reusable UI components.
- Incorporated WCAG 2.2 AA accessibility considerations into design decisions.

### Design and Development Collaboration

- Collaborated with team members to align design decisions with technical requirements.
- Explored how IMSCC course exports could be presented through an intuitive interface.
- Evaluated how offline accessibility and storage limitations could influence the user experience.
- Maintained design documentation to support communication between design and development.

## Tools and Technologies

| Tool / Technology | Purpose |
| --- | --- |
| Figma | Wireframes, interface design, and design documentation |
| FigJam | Research synthesis and user journey mapping |
| GitHub | Project collaboration and version control |
| Canvas IMSCC | Course export format |
| PWA | Offline accessibility and application architecture |
| WCAG 2.2 AA | Accessibility design guidelines |

## Challenges and Solutions

### Defining the Product Scope

One of the main challenges was determining how to provide meaningful access to Canvas course materials without recreating the entire Canvas platform.

Our research showed that instructors wanted a simple backup solution rather than another platform that required extensive management. Students primarily needed reliable access to course information and learning materials.

To address this, I focused on simplifying navigation, prioritizing essential functionality, and separating instructor and student experiences according to their specific needs.

### Balancing User Needs and Technical Constraints

Another challenge involved balancing offline accessibility with storage limitations. Large course exports could potentially create storage and performance issues for users.

Our team explored alternative approaches to content retrieval and backup management. These technical considerations helped inform my design decisions and reinforced the importance of aligning user experience requirements with software architecture.

### Maintaining Design Consistency

Designing separate experiences for instructors and students required maintaining consistency while accommodating different functionality.

To address this, I focused on establishing shared design guidelines, reusable components, consistent navigation patterns, and clear documentation.

## Key Learnings

This project has helped me understand the importance of connecting user research, product design, and software architecture.

One of my biggest takeaways is that creating an effective user experience involves more than designing visually appealing interfaces. It requires understanding user behavior, identifying technical constraints, prioritizing requirements, and communicating design decisions clearly to developers.

I have also gained experience collaborating within a multidisciplinary team, maintaining design documentation, and adapting design decisions as project requirements evolve.

Through this experience, I have strengthened my skills in:

- UX research and research synthesis
- Product thinking and requirements analysis
- Information architecture
- User flow development
- Wireframing and interface design
- Design systems and accessibility
- Technical collaboration
- Design-to-development communication


## Design Process and Visual Artifacts

### Information Architecture

I developed an information architecture that separates teacher and student functionality while maintaining a shared course content structure. This helped define navigation, product scope, and feature priorities.

![Reverse Cloud Information Architecture](images/information-architecture.webp)

### Teacher User Flow

I designed the proposed instructor workflow for importing, validating, converting, viewing, and exporting Canvas course backups. The flow also considers error handling, conversion progress, and recovery options.

![Teacher User Flow](images/teacher-user-flow.webp)

### Student User Flow — Iteration 2

I refined the student experience to support read-only access to published course materials. This iteration introduces caching confirmation, offline availability indicators, and recovery options for inaccessible or partially cached courses.

![Student User Flow](images/student-user-flow.webp)

### Teacher Dashboard — Annotated Wireframes

I translated the user flows into interface wireframes covering course import, file validation, conversion processing, error recovery, success confirmation, course navigation, and export options.

The annotations communicate expected functionality and interaction behavior to support design-to-development collaboration.

![Teacher Dashboard Wireframes](images/teacher-dashboard-wireframes.webp)


## Next Steps

Moving forward, my objectives are to:

- Continue refining the instructor and student dashboard experiences.
- Further develop reusable interface components and design documentation.
- Support design-to-development collaboration.
- Review implemented functionality against the proposed designs.
- Validate usability and accessibility as the application evolves.
- Incorporate feedback from stakeholders and team members.

The ultimate objective is to create an accessible, intuitive, and reliable backup experience that supports instructors and students during Canvas outages.

## Project Resources

- [Reverse Cloud — GitHub Repository](https://github.com/Reverse-Cloud/backup-backup)

## Project Team

- Victoria Salomon
- Eric Cashman
- El Brewster
- Cristian "Bade" Habib

---

*This progress update reflects my individual contributions and learning experience as part of the Reverse Cloud practicum project within the Application Development BAS program at North Seattle College.*

