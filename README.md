# Clean Auth UI (Login & Password Recovery)

A lightweight, responsive authentication interface built with vanilla **HTML**, **CSS**, and **JavaScript**. It provides a smooth single-page experience for signing in, recovering a forgotten password, and managing a simulated user session without external dependencies.

## Features

- **Smooth View Transitions:** Crossfade and slide animations between **Sign In**, **Forgot Password**, and **Active Session** views.
- **Interactive Micro-Animations:** Ambient background orb motion, button loading spinners, and horizontal shake feedback on invalid submissions.
- **Client-Side Validation:** Real-time email format checks and password length validation with inline error messages.
- **Password Visibility Toggle:** Show or hide password characters with accessible `aria-label` updates.
- **Remember Email:** Persists the user's email address in `localStorage` when opted in.
- **Accessible by Default:** Includes semantic landmarks, ARIA live status banners, keyboard-friendly controls, and `prefers-reduced-motion` support.

## Project Structure

```text
.
├── index.html   # Complete markup, styles, and client-side logic
└── README.md    # Project documentation