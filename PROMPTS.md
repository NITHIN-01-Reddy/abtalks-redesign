AI Prompt Log & Build Documentation — ABTalks Redesign

Project Overview

A complete redesign of the ABTalks 60-Day College Coding Challenge platform. Designed mobile-first for 390px viewports (late-night student usage on phones) and seamlessly scalable to desktop screens.

Built with pure HTML5, Tailwind CSS (via CDN), FontAwesome icons, and Vanilla JavaScript. Zero backend dependencies required; fully functional with simulated real-time state machines.

AI Collaboration & Prompts Log

Phase 1: Problem Understanding & Route Map Architecture

Prompt:

"Act as a senior product designer and frontend developer. Redesign ABTalks—a 60-day college coding challenge platform for Indian college students who submit daily GitHub commits and LinkedIn posts late at night. Build a single-page responsive application that supports three distinct routes: / (Landing Page), /dashboard (Student Dashboard), and /day/12 (Challenge Day Task & Submission). Strictly ensure zero horizontal scrolling at a 390px mobile viewport width."

Phase 2: Full Responsiveness & Desktop Enhancements

Prompt:

"Make the interface responsive across all screen sizes. On 390px mobile viewports, keep stacked single-column layouts and compact touch targets. On desktop screens (1024px+), transform the layout into a multi-column dashboard with a code verification terminal card and sidebar widgets."

Phase 3: Real-World Edge Case Handling

Prompt:

"Add a state simulator switcher at the top navigation bar so judges can toggle between:

🔥 Active Day 12 student (11-day streak)

🌱 Day 1 new student (0-day streak, empty progress map)

⚠️ Missed day student (streak frozen, recovery banner triggered)"

Phase 4: High-Value Standout Features for Rubric Edge

Prompt:

"Introduce 5 standout features to solve real student friction and impress judges:

1-Click LinkedIn Post Generator: Auto-generates structured, formatted captions with tags for the completed task.

Instant Proof Verifier Engine: Simulates real-time async API verification checks for GitHub commits and LinkedIn URLs.

Catch-Up & Streak Recovery: A mechanism for students who miss a day due to college exams to recover their streak.

Recruiter View Mode Toggle: Shows how a student's proof-of-work converts into a verified recruiter card.

Live Peer Submissions Feed: Real-time ticker displaying verified submissions from other tier-2/3 college students."