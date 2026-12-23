# Interactive Task Spinner & Focus Timer — AI Build Guide
<br>

Use this reusable prompt blueprint to build a playful, zero-signup task wheel and focus timer modeled after My Little Wins.
<br>

## 1. App Brief (Fill This In First)
- App Name: [e.g., My Little Wins]
- Tagline: [e.g., Your to-do list, with a twist.]
- Target Audience: [e.g., Anyone struggling with decision fatigue, students, and remote workers]
- Timer Presets: [e.g., 5, 10, 15, 30, 45, and 60 minutes]
- Visual Aesthetic: [e.g., Retro-inspired editorial layout, warm off-white palette, crisp typography, tactile spinning wheel]
<br>

## 2. Core Layout & UI Components
- Header: Display the app name, a playful badge or tagline, and a short one-line invitation to spin.
- Interactive Spinning Wheel: Start with 8 visual slots that dynamically expand as tasks are added, paired with a prominent Spin the Wheel button.
- Task Input & Quick Suggestions: Include a clean task input bar alongside one-click starter suggestions so users can test the wheel immediately.
- Focus Timer Card: Offer preset duration buttons (5 to 60 minutes) with start, pause, resume, and reset controls.
- Today's Wins Tracker: Display a live progress counter (e.g., 0 / 0 completed) and a clean list separating active tasks from finished wins.
<br>

## 3. Wheel, Timer & Session Logic
- Smart Spin Exclusion: Keep completed tasks visible in the Today's Wins list, but automatically exclude them from future wheel spins.
- Audio Chime & Accessibility: Play a gentle sound notification when the timer finishes, and respect device reduced-motion preferences for wheel animations.
- Zero-Account Session State: Store tasks in active browser memory with no login or database required so refreshing starts a fresh slate.
<br>

## 4. Instructions for the AI Builder
1. Read the App Brief above and propose the wheel layout, timer states, and color tokens before generating code.
2. Ensure the spinning wheel labels remain legible as slots expand from 8 to 12+ tasks.
3. Make the entire experience responsive for both desktop and mobile screens.
<br>

## 5. Sidebar Settings (About & Topics)

- Description (About): My Little Wins is a task management app featuring a retro-inspired spinning wheel, built-in focus timers, and daily win tracking. Includes a reusable AI build guide.
- Website: https://mylittlewins.lovable.app 
