🚀ABTalks — 60-Day College Coding Challenge Redesign
Hackathon Submission: Redesign of ABTalks Platform
Target Viewport: 390px Mobile-First (Phone) & Desktop Scalable
Tech Stack: HTML5, Tailwind CSS, FontAwesome, Vanilla JavaScript
📍Required Route Map
Provide these exact routes on separate lines when submitting:
/
/dashboard
/day/12
✨Key Features & Highlights
📱1. Mobile-First (390px) & Desktop Adaptive Layout
Designed specifically for Indian college students building late at night on their mobile phones
(390px width).
Expands cleanly into a multi-column dashboard layout on desktop screens ( ).
🎯2. Three Primary Core Screens
/ (Landing Page): Proof-of-work blueprint, trust metrics ( students), wall of proof,
and live peer activity feed.
/dashboard (Student Dashboard): 60-day visual progress grid, streak counter, today's
active mission, unlocked achievements, and cohort standings.
/day/12 (Challenge Day Screen): Task specs, code requirements checklist, 1-click LinkedIn
post generator, and proof submission form.
🌟5 Standout Features (Hackathon Differentiators)
1. ⚡1-Click LinkedIn Post Generator: Automatically formats custom LinkedIn posts with
hashtags and repository links to eliminate student writer's block.
2. 🔍Instant Proof Verifier Engine: Runs multi-step simulated checks (verifying GitHub repo
access, LinkedIn post validity, and commit timestamp) before locking in the day's streak.
3. 💼Recruiter View Mode Toggle: Allows judges and hiring teams to view a student's public
proof-of-work portfolio card.
4. ❄️Streak Freeze & Catch-Up Recovery: Real-world safety mechanism for students who miss
a day due to college exams or illness.
> 1024px
12, 400+
expand
tune
chat_spark
5. 📡Live Peer Proof Feed: Ticker displaying real-time verified submissions from peer students
across Indian engineering colleges.
🕹️Edge Case Judge Simulator
Judges can toggle operational states using the dropdown at the top right of the navigation bar:
🔥Active Day 12: Normal user flow with an active 11-day streak.
🌱Day 1 (New Student): Empty profile state with 0 streak and custom onboarding banner.
⚠️Missed Day: Streak frozen notification with option to trigger catch-up mode.
🛠️Local Setup & Running Instructions
1. Clone or download this repository:
git clone https://github.com/NITHIN-01-Reddy/abtalks-redesign.git
cd abtalks-redesign
2. Open index.html directly in your browser or run with VS Code Live Server.
3. To test the 390px mobile view:
Press F12 to open Browser Developer Tools.
Press Ctrl + Shift + M (or Cmd + Shift + M on Mac).
Set width to 390px (or select iPhone 12 Pro / 13 Pro).
🌐Deployment
Deployed live on Vercel: https://abtalks-redesign-gules.vercel.app/
