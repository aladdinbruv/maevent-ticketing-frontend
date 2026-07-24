# 🎵 MaEvent Ticketing — Frontend

A modern event ticketing platform frontend built with **React 18**, **Redux Toolkit**, and **Tailwind CSS**. Features real-time updates via Socket.IO, internationalization (i18n), and smooth animations with Framer Motion.

## Tech Stack

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Redux](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socket.io&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)
![i18next](https://img.shields.io/badge/i18next-26A69A?style=for-the-badge&logo=i18next&logoColor=white)

## Architecture

```mermaid
graph TD
    User[User Browser] -->|HTTP / WebSocket| App[React Application]

    subgraph "UI Layer"
        Components[Reusable Components]
        Pages[Page Views]
        Layout[Layout System]
    end

    App --> Components
    App --> Pages
    App --> Layout

    subgraph "State Management"
        Redux[Redux Store]
        Slices[Feature Slices]
        API[RTK Query / API]
    end

    Components --> Redux
    Pages --> Redux
    Redux --> Slices
    Redux --> API

    subgraph "Services"
        Router[React Router v7]
        Socket[Socket.IO Client]
        i18n[i18next]
        Anim[Framer Motion]
    end

    App --> Router
    App --> Socket
    App --> i18n
    App --> Anim

    subgraph "Backend"
        API_SERVER[MaEvent Backend API]
        WS_SERVER[WebSocket Server]
    end

    API --> API_SERVER
    Socket --> WS_SERVER
```

## Features

- ✅ **Event Discovery** — Browse and search upcoming events
- ✅ **Ticket Purchasing** — Seamless checkout flow with real-time availability
- ✅ **Real-Time Updates** — Live seat availability via Socket.IO
- ✅ **User Authentication** — Secure login/register with bcrypt
- ✅ **Internationalization** — Multi-language support with i18next
- ✅ **Responsive Design** — Mobile-first Tailwind CSS layout
- ✅ **Smooth Animations** — Page transitions and micro-interactions with Framer Motion
- ✅ **Virtualized Lists** — High-performance scrolling with TanStack Virtual
- ✅ **State Persistence** — Redux Toolkit with optimized selectors
- ✅ **Accessibility** — Headless UI components with full ARIA support

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/aladdinbruv/maevent-ticketing-frontend.git
cd maevent-ticketing-frontend

# Install dependencies
npm install

# Set up environment
cp .env.example .env
# Configure your API endpoint and other settings

# Start development server
npm start
```

### Available Scripts

```bash
npm start       # Start development server
npm run build   # Production build
npm test        # Run tests
npm run lint    # Lint code
```

## Project Structure

```
src/
├── components/         # Reusable UI components
│   ├── ui/            # Base UI primitives
│   └── features/      # Feature-specific components
├── pages/             # Route page components
├── store/             # Redux store configuration
│   ├── slices/        # Redux feature slices
│   └── api/           # RTK Query API definitions
├── hooks/             # Custom React hooks
├── services/          # API client & Socket.IO
├── i18n/              # Internationalization config
├── layouts/           # Page layout components
├── utils/             # Helper functions
└── types/             # TypeScript type definitions
```

## License

MIT
