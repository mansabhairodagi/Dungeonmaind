# Frontend Overview

The frontend is a **Vue 3** application built with TypeScript, Pinia for state management, and Vue Router for navigation.

## Tech Stack

- **Framework**: Vue 3 (Composition API + `<script setup>`)
- **Language**: TypeScript
- **State Management**: Pinia
- **Routing**: Vue Router 4
- **Build Tool**: Vite
- **HTTP**: Native `fetch` API
- **Real-time**: WebSocket (native)
- **Markdown Rendering**: `marked` library
- **QR Codes**: `qrcode.vue`
- **Testing**: Vitest + Playwright

## Directory Structure

```
frontend/src/
├── main.ts                 # App entry point
├── App.vue                 # Root component
├── api/                    # Backend API layer
│   ├── backendConfigAPI.ts
│   ├── mapAPI.ts
│   ├── playersAPI.ts
│   ├── sessionAPI.ts
│   └── timelineAPI.ts
├── assets/                 # CSS and static assets
│   ├── base.css
│   ├── main.css
│   └── styles.css
├── components/             # Shared/reusable components
│   ├── HelloWorld.vue
│   ├── MapRelationshipTagger.vue  # Leader panel to tag spatial relationships
│   ├── TheWelcome.vue
│   └── icons/
├── composables/            # Shared composition functions
│   └── usePlayerPresence.ts  # Player WebSocket for the whole logged-in session
├── config/                 # App configuration
│   └── config.ts
├── router/                 # Vue Router configuration
│   └── index.ts
├── stores/                 # Pinia stores
│   ├── backendConfig.ts
│   ├── map.ts
│   ├── playback.ts
│   ├── recorder.ts
│   ├── session.ts
│   └── timeline.ts
├── utils/                  # Pure helpers
│   ├── mapFromTimeline.ts  # Map fallback built from timeline events
│   ├── mapLayout.ts        # Journey and relationship-aware map layouts
│   └── sessionId.ts
└── views/                  # Page components
    ├── HomeView/           # Main dashboard (9 sub-components)
    ├── AboutView.vue
    ├── ConfigView.vue
    ├── LoginView.vue
    ├── MapEditPanel.vue    # Leader-only map corrections
    ├── MapView.vue         # Geographic map
    ├── RulebookView.vue
    └── TimelineView.vue
```
