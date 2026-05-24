# Freecords Virtual Office — Design & Build Document

**Version:** 1.0  
**Author:** Freecords Engineering  
**Status:** Pre-development  
**Last Updated:** May 2026

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Goals & Non-Goals](#2-goals--non-goals)
3. [Tech Stack](#3-tech-stack)
4. [System Architecture](#4-system-architecture)
5. [Database Schema](#5-database-schema)
6. [Supabase Realtime — Event Contracts](#6-supabase-realtime--event-contracts)
7. [Office Map Design](#7-office-map-design)
8. [Avatar & Animation System](#8-avatar--animation-system)
9. [Room & Zone System](#9-room--zone-system)
10. [Phase 1 — Project Setup & Infrastructure](#10-phase-1--project-setup--infrastructure)
11. [Phase 2 — Authentication & User Profiles](#11-phase-2--authentication--user-profiles)
12. [Phase 3 — Map Design & Phaser Scene](#12-phase-3--map-design--phaser-scene)
13. [Phase 4 — Avatar Movement System](#13-phase-4--avatar-movement-system)
14. [Phase 5 — Real-time Multiplayer Presence](#14-phase-5--real-time-multiplayer-presence)
15. [Phase 6 — Room Detection & Zone Logic](#15-phase-6--room-detection--zone-logic)
16. [Phase 7 — Conference Room & Meeting Links](#16-phase-7--conference-room--meeting-links)
17. [Phase 8 — UI Shell & HUD](#17-phase-8--ui-shell--hud)
18. [Phase 9 — Polish, Animations & Sounds](#18-phase-9--polish-animations--sounds)
19. [Phase 10 — Timezone Overlays & Day/Night](#19-phase-10--timezone-overlays--daynight)
20. [Phase 11 — Seasonality System](#20-phase-11--seasonality-system)
21. [Deployment & Hosting](#21-deployment--hosting)
22. [Cost Breakdown](#22-cost-breakdown)
23. [Bandwidth Analysis](#23-bandwidth-analysis)
24. [File & Folder Structure](#24-file--folder-structure)
25. [Open Questions & Decisions](#25-open-questions--decisions)

---

## 1. Project Overview

Freecords Virtual Office is a standalone, browser-based 2D overhead virtual office application for the Freecords remote team. Each team member has their own named office room on a shared map. Players log in, move their avatar using arrow keys, and can see their teammates in real time across the shared space.

Key spaces on the map:
- **Individual offices** — one per team member (7 total), named with their nameplate on the door
- **Lounge** — casual area with couch, coffee table, plants. For informal hangouts
- **Conference room** — meeting space. A coordinator can drop a Google Meet link; any avatar entering the room auto-opens the link in their browser
- **Entrance / lobby** — where players spawn on login. The "door" you walk through to arrive or leave

The app is **completely separate** from the main Freecords platform (`app.freecords.com`). It has its own login, its own domain, its own codebase, and its own backend — with zero dependency on existing Freecords infrastructure.

---

## 2. Goals & Non-Goals

### Goals
- Real-time shared presence: see all teammates' avatars moving live
- Arrow key movement with tile-based grid navigation
- Named individual offices per team member
- Conference room with auto-opening Google Meet link on avatar entry
- Lounge and entrance/lobby areas
- Login with email and password (separate from Freecords account)
- Works on desktop browser (Chrome, Firefox, Safari)
- Timezone display per team member's room (Phase 10)
- Day/night tinting per room based on local time (Phase 10)
- Seasonal visual theming per hemisphere (Phase 11)

### Non-Goals
- Mobile support (desktop only — arrow key navigation)
- Video/audio built into the app (delegated to Google Meet)
- Integration with Freecords main platform, database, or auth
- File sharing, chat, or any productivity features beyond presence
- User-generated map changes

---

## 3. Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Frontend framework | Next.js 14 (App Router) | Familiar to the team, easy Vercel deploy |
| Game engine | Phaser 3 | Industry-standard 2D game engine, free, handles tiles, sprites, input, collision |
| Map editor | Tiled Map Editor | Free desktop tool, exports JSON, native Phaser support |
| Sprite/asset tool | Libresprite or Aseprite | Pixel art avatar creation |
| Backend / Auth | Supabase | Hosted PostgreSQL + Auth + Realtime Presence in one free service |
| Realtime layer | Supabase Realtime Presence | WebSocket-based, designed for "who is where" use cases |
| Frontend hosting | Vercel | Free tier, instant Next.js deploys |
| Styling | Tailwind CSS | For the login page and HUD overlay (outside Phaser canvas) |
| Language | TypeScript | Type safety throughout |

---

## 4. System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  Browser (Desktop)                       │
│                                                         │
│  ┌─────────────────┐    ┌──────────────────────────┐   │
│  │  Next.js Shell  │    │     Phaser 3 Canvas       │   │
│  │  (Login, HUD,   │    │  (Game world rendering)   │   │
│  │   Meet popup,   │◄──►│  - Tile map               │   │
│  │   Tz overlay)   │    │  - Avatar sprites         │   │
│  └────────┬────────┘    │  - Animations             │   │
│           │             │  - Input handling          │   │
│           │             │  - Zone detection          │   │
│           │             └──────────────┬────────────┘   │
└───────────┼────────────────────────────┼────────────────┘
            │                            │
            ▼                            ▼
┌───────────────────────────────────────────────────────┐
│                    Supabase                           │
│                                                       │
│  ┌──────────────┐  ┌────────────────┐  ┌──────────┐  │
│  │  Auth        │  │  Realtime      │  │ Postgres │  │
│  │  (JWT login) │  │  Presence      │  │ (users,  │  │
│  │              │  │  (positions,   │  │  rooms,  │  │
│  │              │  │   room states, │  │  meeting │  │
│  │              │  │   meeting link)│  │  links)  │  │
│  └──────────────┘  └────────────────┘  └──────────┘  │
└───────────────────────────────────────────────────────┘
            │
            ▼
┌───────────────────────┐
│  Vercel CDN           │
│  (Static assets:      │
│   sprite sheets,      │
│   tile maps,          │
│   audio, fonts)       │
└───────────────────────┘
```

### Data Flow — Position Update

```
Player presses arrow key
        │
        ▼
Phaser detects keydown
        │
        ▼
Calculate new tile (x, y)
        │
        ▼
Check collision map — is tile walkable?
    │               │
   YES              NO → block movement
    │
    ▼
Update local avatar position immediately (no wait)
        │
        ▼
Call supabaseChannel.track({ x, y, room, animState })
        │
        ▼
Supabase broadcasts to all connected clients
        │
        ▼
All clients receive presence sync event
        │
        ▼
Each client updates the corresponding remote avatar sprite
```

---

## 5. Database Schema

All tables live in Supabase Postgres. RLS (Row Level Security) enabled throughout.

### `profiles`
Stores each team member's permanent info. One row per user, created on first login.

```sql
CREATE TABLE profiles (
  id            UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  display_name  TEXT NOT NULL,
  avatar_color  TEXT NOT NULL DEFAULT '#6C63FF',   -- hex color for avatar tint
  avatar_style  TEXT NOT NULL DEFAULT 'default',   -- future: different avatar skins
  timezone      TEXT NOT NULL DEFAULT 'UTC',       -- IANA timezone string e.g. 'Asia/Colombo'
  hemisphere    TEXT NOT NULL DEFAULT 'north',     -- 'north' | 'south' for seasonality
  room_slug     TEXT NOT NULL,                     -- e.g. 'deshad', 'nikola' — matches map zone name
  created_at    TIMESTAMPTZ DEFAULT now()
);
```

### `conference_links`
Stores the active meeting link for the conference room. Only one active link at a time.

```sql
CREATE TABLE conference_links (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  set_by      UUID REFERENCES profiles(id),
  meet_url    TEXT NOT NULL,
  label       TEXT,                                -- optional: "Weekly Sync", "Design Review"
  is_active   BOOLEAN DEFAULT true,
  created_at  TIMESTAMPTZ DEFAULT now(),
  expires_at  TIMESTAMPTZ                          -- optional: auto-expire after X hours
);
```

### `office_sessions`
Audit log — who logged into the office and when. Useful for future reporting.

```sql
CREATE TABLE office_sessions (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID REFERENCES profiles(id),
  logged_in_at  TIMESTAMPTZ DEFAULT now(),
  logged_out_at TIMESTAMPTZ
);
```

### RLS Policies

```sql
-- Profiles: anyone authenticated can read all profiles, only owner can update theirs
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
CREATE POLICY "read_all_profiles" ON profiles FOR SELECT USING (auth.role() = 'authenticated');
CREATE POLICY "update_own_profile" ON profiles FOR UPDATE USING (auth.uid() = id);

-- Conference links: anyone can read, any authenticated user can insert/update
ALTER TABLE conference_links ENABLE ROW LEVEL SECURITY;
CREATE POLICY "read_links" ON conference_links FOR SELECT USING (auth.role() = 'authenticated');
CREATE POLICY "manage_links" ON conference_links FOR ALL USING (auth.role() = 'authenticated');
```

---

## 6. Supabase Realtime — Event Contracts

All real-time communication happens through a single Supabase Realtime channel named `office`. Presence state is tracked per connected user.

### Presence Payload (sent by each client on every move)

```typescript
interface PresencePayload {
  userId: string;           // UUID from auth
  displayName: string;      // e.g. "Deshad"
  avatarColor: string;      // hex color for rendering
  x: number;                // tile column
  y: number;                // tile row
  room: RoomSlug;           // 'lobby' | 'lounge' | 'conference' | 'office_deshad' | etc.
  animState: AnimState;     // 'idle_down' | 'walk_left' | 'walk_right' | 'walk_up' | 'walk_down' | 'seated'
  facing: Direction;        // 'up' | 'down' | 'left' | 'right'
}

type RoomSlug = 
  | 'lobby'
  | 'lounge'
  | 'conference'
  | `office_${string}`;    // office_deshad, office_nikola, etc.

type AnimState = 
  | 'idle_down' | 'idle_up' | 'idle_left' | 'idle_right'
  | 'walk_down' | 'walk_up' | 'walk_left' | 'walk_right'
  | 'seated';

type Direction = 'up' | 'down' | 'left' | 'right';
```

### Presence Events Handled by Each Client

```typescript
// Someone joins
channel.on('presence', { event: 'join' }, ({ newPresences }) => {
  // spawn their avatar on canvas at their position
});

// Someone moves or changes state
channel.on('presence', { event: 'sync' }, () => {
  const state = channel.presenceState();
  // re-render all remote avatars at their reported positions
});

// Someone leaves (closes tab/logs out)
channel.on('presence', { event: 'leave' }, ({ leftPresences }) => {
  // remove their avatar from canvas, play exit animation
});
```

### Broadcast Events (non-presence, fire-and-forget)

Used for one-off triggers that don't need persistent state.

```typescript
// Coordinator sets a meeting link
channel.send({
  type: 'broadcast',
  event: 'meeting_link_set',
  payload: { url: 'https://meet.google.com/xxx-yyyy-zzz', label: 'Weekly Sync' }
});

// Coordinator clears a meeting link
channel.send({
  type: 'broadcast',
  event: 'meeting_link_cleared',
  payload: {}
});

// System message (e.g. "Nikola started a meeting")
channel.send({
  type: 'broadcast',
  event: 'system_message',
  payload: { text: 'Nikola has started a meeting in the Conference Room' }
});
```

---

## 7. Office Map Design

### Overview

The office is designed as a **top-down overhead view** using a tile-based grid. Each tile is **32×32 pixels**. The total map is **60 tiles wide × 40 tiles tall = 1920×1280 pixels** before scaling.

The game viewport scales to fit the user's screen using Phaser's built-in scale manager, maintaining aspect ratio. The camera follows the local player's avatar.

### Room Layout (Conceptual)

```
┌────────────────────────────────────────────────────────────────┐
│                                                                │
│  [Office: Nikola]   [Office: Member2]   [Office: Member3]     │
│                                                                │
│  [Office: Member4]  [Office: Member5]   [Office: Member6]     │
│                                                                │
│               [HALLWAY / CORRIDOR]                             │
│                                                                │
│   [LOUNGE]                          [CONFERENCE ROOM]          │
│   (couch, plants,                   (long table, chairs,       │
│    coffee table)                     projector screen)         │
│                                                                │
│                        [LOBBY / ENTRANCE]                      │
│                        (main door here)                        │
└────────────────────────────────────────────────────────────────┘
```

### Tile Layers (Tiled Editor)

Each layer is a separate tileset layer in Tiled, exported as a single JSON file loaded by Phaser.

| Layer Name | Purpose |
|---|---|
| `floor` | Base floor tiles — carpet, wood, concrete per room |
| `walls` | Room walls, window frames |
| `furniture_below` | Furniture that players walk behind (floor-level items) |
| `furniture_above` | Furniture rendered above the player sprite (top of desk, shelves) |
| `collision` | Invisible layer — tiles marked as solid blocks movement |
| `zones` | Invisible layer — tiles tagged with room names for zone detection |
| `shadows` | Subtle drop shadows under furniture for depth |
| `decor` | Plants, rugs, wall art — purely visual |

### Tileset Recommendations (Free Assets)

- **LPC (Liberated Pixel Cup)** — open source RPG tileset: floors, walls, furniture
  - Download: https://lpc.opengameart.org
- **Office tileset by Kenney** — free, CC0: https://kenney.nl/assets
- **Cozy Interior** — itch.io free tiles for warm office feel
- Custom tile coloring can be done in Libresprite or GIMP to match a coherent palette

### Each Individual Office Contains

- Desk (player sits at desk when idle for 60+ seconds — seated animation)
- Computer monitor on desk
- Bookshelf or plant
- Small rug
- Nameplate on the door (rendered as a Phaser text object over the door tile)
- Window (with day/night tint — Phase 10)

### Lounge Contains

- 2-seat couch
- Coffee table
- 2–3 plants
- Floor lamp
- Small side table

### Conference Room Contains

- Long rectangular table (6–8 seats)
- Chairs around the table
- Projector screen on one wall
- When a meeting link is active: the projector screen shows a pulsing green indicator

### Lobby / Entrance Contains

- Main entrance door (animated: open/close)
- Welcome mat
- Small reception desk (purely decorative)
- Players spawn here on login, facing inward

---

## 8. Avatar & Animation System

### Avatar Design

Each avatar is a **24×32 pixel sprite** (3/4 top-down perspective, standard RPG style). The base sprite is grayscale and tinted at runtime using Phaser's `setTint()` — this means we only need **one sprite sheet** and apply each user's `avatarColor` from their profile.

### Sprite Sheet Layout

One sprite sheet per avatar style with the following animation rows:

```
Row 0: Walk Down    (4 frames)
Row 1: Walk Left    (4 frames)
Row 2: Walk Right   (4 frames)
Row 3: Walk Up      (4 frames)
Row 4: Idle Down    (2 frames — subtle breathing)
Row 5: Idle Up      (2 frames)
Row 6: Idle Left    (2 frames)
Row 7: Idle Right   (2 frames)
Row 8: Seated       (1 frame — avatar sitting at desk)
Row 9: Wave         (4 frames — triggered by pressing Space when near someone)
```

### Nameplate

Each avatar has a floating nameplate above their head — a Phaser Text object that follows the sprite's position. Shows `displayName`. Semi-transparent dark background with rounded corners via a Phaser Graphics object beneath the text.

### Avatar Color Assignment

Each team member is assigned a unique color stored in `profiles.avatar_color`. Suggested palette:

| Member | Color |
|---|---|
| Deshad | `#6C63FF` (purple) |
| Nikola | `#FF6B6B` (coral red) |
| Member 3 | `#4ECDC4` (teal) |
| Member 4 | `#FFE66D` (yellow) |
| Member 5 | `#A8E6CF` (mint green) |
| Member 6 | `#FF8B94` (pink) |
| Member 7 | `#C3A6FF` (lavender) |

---

## 9. Room & Zone System

### Zone Detection

The `zones` tile layer in Tiled has each tile assigned a custom property: `roomSlug`. When the player's avatar moves to a new tile, the zone layer is queried at that tile's position.

```typescript
function getRoomAtTile(x: number, y: number): RoomSlug {
  const tile = zonesLayer.getTileAt(x, y);
  return tile?.properties?.roomSlug ?? 'lobby';
}
```

Whenever `getRoomAtTile()` returns a different slug than the player's current room, a **room transition event** fires.

### Room Transition Logic

```typescript
function onRoomTransition(prevRoom: RoomSlug, newRoom: RoomSlug) {
  // Update presence payload
  trackPresence({ ...currentPayload, room: newRoom });

  // If entering conference room, check for active meeting link
  if (newRoom === 'conference') {
    checkAndOpenMeetingLink();
  }

  // Play ambient sound transition (if sounds enabled)
  transitionAmbience(prevRoom, newRoom);

  // Update HUD room label
  setHudRoom(newRoom);
}
```

### Conference Room Meeting Link Logic

```typescript
async function checkAndOpenMeetingLink() {
  // Check DB for active link
  const { data } = await supabase
    .from('conference_links')
    .select('meet_url, label')
    .eq('is_active', true)
    .order('created_at', { ascending: false })
    .limit(1)
    .single();

  if (data?.meet_url) {
    // Show in-game popup first (don't auto-open without user awareness)
    showMeetingJoinPopup(data.meet_url, data.label);
    // Popup has "Join Meeting" button → window.open(data.meet_url, '_blank')
  }
}
```

> **Note:** Rather than blindly calling `window.open()` the moment an avatar enters the room (which browsers may block as a popup), a small HUD overlay appears: *"📹 Weekly Sync is happening — Join Meeting"* with a button. This is more reliable and less startling.

---

## 10. Phase 1 — Project Setup & Infrastructure

**Estimated duration:** 2–3 days  
**Goal:** Empty but deployable Next.js app connected to Supabase, live on Vercel.

### Tasks

#### 1.1 Create the Next.js project

```bash
npx create-next-app@latest freecords-office \
  --typescript \
  --tailwind \
  --app \
  --no-src-dir
```

#### 1.2 Install dependencies

```bash
npm install phaser @supabase/supabase-js @supabase/ssr
npm install -D @types/node
```

#### 1.3 Set up Supabase project

- Go to https://supabase.com → New Project → name it `freecords-office`
- Note down: `SUPABASE_URL`, `SUPABASE_ANON_KEY`
- Enable **Email Auth** under Authentication → Providers
- Disable "Confirm email" for internal use (or keep it on and manually confirm team members)
- Enable **Realtime** on the `office` channel under Realtime → Inspect

#### 1.4 Environment variables

```env
# .env.local
NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGc...
```

#### 1.5 Supabase client setup

```typescript
// lib/supabase/client.ts
import { createBrowserClient } from '@supabase/ssr';

export const supabase = createBrowserClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
);
```

#### 1.6 Run all database migrations

Run the schema SQL from Section 5 in Supabase SQL Editor. Create tables in this order:
1. `profiles`
2. `conference_links`
3. `office_sessions`

Apply all RLS policies after table creation.

#### 1.7 Deploy to Vercel

```bash
npm install -g vercel
vercel
```

- Connect GitHub repo
- Add environment variables in Vercel project settings
- Set production branch to `main`

#### 1.8 Deliverable

A blank Next.js page at `your-project.vercel.app` that can connect to Supabase and run a test query. CI/CD pipeline is live (push to `main` = auto deploy).

---

## 11. Phase 2 — Authentication & User Profiles

**Estimated duration:** 2–3 days  
**Goal:** Login page, session management, profile creation for all 7 team members.

### Tasks

#### 2.1 Login page (`/app/(auth)/login/page.tsx`)

A clean, styled login form:
- Email input
- Password input
- "Enter the Office" submit button
- No sign-up link (accounts are created manually by admin)
- Background: a soft illustration of the office exterior (static image)
- Freecords branding

On submit:
```typescript
const { data, error } = await supabase.auth.signInWithPassword({ email, password });
if (data.session) router.push('/office');
```

#### 2.2 Session middleware

```typescript
// middleware.ts
import { createServerClient } from '@supabase/ssr';
import { NextResponse } from 'next/server';

export async function middleware(request: NextRequest) {
  // If no session and not on /login → redirect to /login
  // If session and on /login → redirect to /office
}

export const config = {
  matcher: ['/((?!_next|favicon).*)'],
};
```

#### 2.3 Create team member accounts

In Supabase Dashboard → Authentication → Users → Invite user (or create with password).

Create 7 accounts. After creation, manually insert their profile rows:

```sql
INSERT INTO profiles (id, display_name, avatar_color, timezone, hemisphere, room_slug)
VALUES
  ('uuid-of-deshad',  'Deshad',   '#6C63FF', 'Asia/Colombo',    'north', 'office_deshad'),
  ('uuid-of-nikola',  'Nikola',   '#FF6B6B', 'Europe/Belgrade',  'north', 'office_nikola'),
  -- ... repeat for all 7
;
```

#### 2.4 Profile hook

```typescript
// hooks/useProfile.ts
export function useProfile() {
  const [profile, setProfile] = useState<Profile | null>(null);
  
  useEffect(() => {
    supabase.auth.getUser().then(({ data: { user } }) => {
      if (!user) return;
      supabase.from('profiles').select('*').eq('id', user.id).single()
        .then(({ data }) => setProfile(data));
    });
  }, []);
  
  return profile;
}
```

#### 2.5 Logout

A logout button in the HUD (Phase 8). On click:
```typescript
await supabase.auth.signOut();
router.push('/login');
```

Before signing out: update `office_sessions.logged_out_at` and call `channel.untrack()` to remove from presence.

#### 2.6 Deliverable

All 7 team members can log in. Authenticated session persists across page refreshes. Unauthenticated users are redirected to `/login`.

---

## 12. Phase 3 — Map Design & Phaser Scene

**Estimated duration:** 4–5 days  
**Goal:** The office map renders in the browser. No movement yet — just the visual world.

### Tasks

#### 3.1 Install Tiled Map Editor

Download from https://www.mapeditor.org (free, cross-platform desktop app).

#### 3.2 Acquire tilesets

Download the following free tilesets:
- **Kenney's Tiny Town** — CC0: https://kenney.nl/assets/tiny-town
- **LPC Interior** — CC-BY 3.0: https://opengameart.org/content/lpc-interior-castle-tiles

Place all `.png` tileset files in `/public/assets/tilesets/`.

#### 3.3 Design the map in Tiled

Map settings:
- Tile size: 32×32 px
- Map size: 60×40 tiles
- Orientation: Orthogonal
- Render order: Right-down

Create all layers listed in Section 7. Mark collision layer tiles with custom boolean property `collides: true`. Mark zone layer tiles with custom string property `roomSlug: "conference"`, etc.

Export map as JSON: `/public/assets/maps/office.json`

#### 3.4 Phaser integration in Next.js

Phaser does not support SSR. Wrap in a dynamic import:

```typescript
// components/GameCanvas.tsx
import dynamic from 'next/dynamic';

const PhaserGame = dynamic(() => import('./PhaserGame'), { ssr: false });

export default function GameCanvas() {
  return <PhaserGame />;
}
```

#### 3.5 Phaser game configuration

```typescript
// components/PhaserGame.tsx
import Phaser from 'phaser';
import { OfficeScene } from '@/game/scenes/OfficeScene';
import { PreloadScene } from '@/game/scenes/PreloadScene';

const config: Phaser.Types.Core.GameConfig = {
  type: Phaser.AUTO,
  parent: 'phaser-container',
  width: 1280,
  height: 720,
  pixelArt: true,                    // crisp pixel rendering, no anti-aliasing
  scale: {
    mode: Phaser.Scale.FIT,
    autoCenter: Phaser.Scale.CENTER_BOTH,
  },
  physics: {
    default: 'arcade',
    arcade: { debug: false },
  },
  scene: [PreloadScene, OfficeScene],
};
```

#### 3.6 PreloadScene

```typescript
// game/scenes/PreloadScene.ts
export class PreloadScene extends Phaser.Scene {
  preload() {
    // Tile map
    this.load.tilemapTiledJSON('office', '/assets/maps/office.json');
    
    // Tilesets
    this.load.image('tiles_interior', '/assets/tilesets/interior.png');
    this.load.image('tiles_furniture', '/assets/tilesets/furniture.png');
    
    // Avatar sprite sheet
    this.load.spritesheet('avatar', '/assets/sprites/avatar.png', {
      frameWidth: 24,
      frameHeight: 32,
    });
    
    // UI assets
    this.load.image('nameplate_bg', '/assets/ui/nameplate.png');
    
    // Ambient sounds
    this.load.audio('ambience_office', '/assets/audio/office_ambience.mp3');
    this.load.audio('footstep', '/assets/audio/footstep.mp3');
    this.load.audio('door_open', '/assets/audio/door_open.mp3');
  }

  create() {
    this.scene.start('OfficeScene');
  }
}
```

#### 3.7 OfficeScene — map rendering

```typescript
// game/scenes/OfficeScene.ts
export class OfficeScene extends Phaser.Scene {
  create() {
    const map = this.make.tilemap({ key: 'office' });
    const interior = map.addTilesetImage('interior', 'tiles_interior');
    const furniture = map.addTilesetImage('furniture', 'tiles_furniture');

    // Render layers in correct Z order
    map.createLayer('floor', [interior]);
    map.createLayer('shadows', [interior]);
    map.createLayer('furniture_below', [furniture]);
    // player sprites render here (depth managed per Y position)
    map.createLayer('furniture_above', [furniture]);  // depth: 10
    map.createLayer('decor', [furniture]);

    // Store collision layer reference (not rendered)
    this.collisionLayer = map.createLayer('collision', [interior]);
    this.collisionLayer.setVisible(false);
    this.collisionLayer.setCollisionByProperty({ collides: true });

    // Store zones layer reference (not rendered)
    this.zonesLayer = map.getLayer('zones').tilemapLayer;
    this.zonesLayer.setVisible(false);

    // Camera setup — follows player
    this.cameras.main.setBounds(0, 0, map.widthInPixels, map.heightInPixels);
    this.cameras.main.setZoom(1.5);   // zoom in slightly for coziness
  }
}
```

#### 3.8 Deliverable

Opening `/office` renders the full office map in a canvas. Camera is static (no player yet). All rooms are visible and correctly layered. Map looks correct and cozy at 1.5× zoom.

---

## 13. Phase 4 — Avatar Movement System

**Estimated duration:** 3–4 days  
**Goal:** The local player's avatar moves around the map with arrow keys, collides with walls, and the camera follows them.

### Tasks

#### 4.1 Define animations

```typescript
// game/animations.ts
export function defineAnimations(scene: Phaser.Scene) {
  const anims = [
    { key: 'walk_down',  frames: [0, 1, 2, 3],   frameRate: 8 },
    { key: 'walk_left',  frames: [4, 5, 6, 7],   frameRate: 8 },
    { key: 'walk_right', frames: [8, 9, 10, 11],  frameRate: 8 },
    { key: 'walk_up',    frames: [12, 13, 14, 15], frameRate: 8 },
    { key: 'idle_down',  frames: [16, 17],         frameRate: 2, repeat: -1 },
    { key: 'idle_up',    frames: [18, 19],         frameRate: 2, repeat: -1 },
    { key: 'idle_left',  frames: [20, 21],         frameRate: 2, repeat: -1 },
    { key: 'idle_right', frames: [22, 23],         frameRate: 2, repeat: -1 },
    { key: 'seated',     frames: [24],             frameRate: 1, repeat: -1 },
    { key: 'wave',       frames: [25, 26, 27, 28], frameRate: 6, repeat: 2 },
  ];

  anims.forEach(({ key, frames, frameRate, repeat }) => {
    scene.anims.create({
      key,
      frames: scene.anims.generateFrameNumbers('avatar', { frames }),
      frameRate,
      repeat: repeat ?? 0,
    });
  });
}
```

#### 4.2 Local player class

```typescript
// game/entities/LocalPlayer.ts
export class LocalPlayer {
  sprite: Phaser.Physics.Arcade.Sprite;
  nameplate: Phaser.GameObjects.Text;
  currentTileX: number;
  currentTileY: number;
  facing: Direction = 'down';
  isMoving: boolean = false;
  idleTimer: number = 0;
  isSeated: boolean = false;
  
  // Movement is tile-based, not velocity-based
  // Player teleports one tile at a time with a smooth tween
  moveTo(tileX: number, tileY: number) {
    const worldX = tileX * 32 + 16;
    const worldY = tileY * 32 + 16;
    
    this.scene.tweens.add({
      targets: this.sprite,
      x: worldX,
      y: worldY,
      duration: 120,   // ms per tile — controls walk speed feel
      ease: 'Linear',
      onComplete: () => {
        this.currentTileX = tileX;
        this.currentTileY = tileY;
        this.isMoving = false;
      }
    });
  }
}
```

#### 4.3 Input handling in OfficeScene

```typescript
// In OfficeScene.update()
update(time: number, delta: number) {
  if (this.localPlayer.isMoving) return;  // prevent double-moves mid-tween
  
  const cursors = this.cursors;   // created with this.input.createCursorKeys()
  let dx = 0, dy = 0;
  
  if (cursors.left.isDown)  { dx = -1; this.localPlayer.facing = 'left';  }
  if (cursors.right.isDown) { dx =  1; this.localPlayer.facing = 'right'; }
  if (cursors.up.isDown)    { dy = -1; this.localPlayer.facing = 'up';    }
  if (cursors.down.isDown)  { dy =  1; this.localPlayer.facing = 'down';  }

  if (dx !== 0 || dy !== 0) {
    const newTileX = this.localPlayer.currentTileX + dx;
    const newTileY = this.localPlayer.currentTileY + dy;
    
    if (this.isTileWalkable(newTileX, newTileY)) {
      this.localPlayer.isMoving = true;
      this.localPlayer.moveTo(newTileX, newTileY);
      this.localPlayer.sprite.play(`walk_${this.localPlayer.facing}`);
      this.playFootstep();
    } else {
      // Bump animation — slight push in direction then back
      this.localPlayer.sprite.play(`idle_${this.localPlayer.facing}`);
    }
  } else {
    // No input — idle
    if (!this.localPlayer.isMoving) {
      this.localPlayer.sprite.play(`idle_${this.localPlayer.facing}`, true);
    }
  }
}

isTileWalkable(tileX: number, tileY: number): boolean {
  const tile = this.collisionLayer.getTileAt(tileX, tileY);
  return !tile || !tile.properties?.collides;
}
```

#### 4.4 Camera follow

```typescript
this.cameras.main.startFollow(this.localPlayer.sprite, true, 0.1, 0.1);
// The 0.1 lerp values make the camera glide smoothly rather than snap
```

#### 4.5 Depth sorting

Sprites further down the screen render in front of sprites higher up (standard top-down RPG depth):

```typescript
// In update(), after all movement:
this.localPlayer.sprite.setDepth(this.localPlayer.sprite.y);
remotePlayerSprites.forEach(sprite => sprite.setDepth(sprite.y));
// furniture_above layer sits at depth 9999 so it always renders in front
```

#### 4.6 Idle → Seated transition

```typescript
// In update(), track idle time
if (!this.localPlayer.isMoving) {
  this.localPlayer.idleTimer += delta;
  if (this.localPlayer.idleTimer > 60000 && this.localPlayer.room.startsWith('office_')) {
    // Seated at desk after 60 seconds idle in their own office
    this.localPlayer.sprite.play('seated', true);
    this.localPlayer.isSeated = true;
  }
} else {
  this.localPlayer.idleTimer = 0;
  this.localPlayer.isSeated = false;
}
```

#### 4.7 Spawn position

On scene create, the local player spawns at the lobby entrance tile. This tile's coordinates are defined as a constant matching the map design:

```typescript
const SPAWN_TILE = { x: 30, y: 37 };  // adjust to match actual map
```

#### 4.8 Deliverable

Local player spawns in the lobby, moves freely with arrow keys, collides with walls, camera follows smoothly, animations play correctly, depth sorting works. Seated animation triggers after 60s idle in own office.

---

## 14. Phase 5 — Real-time Multiplayer Presence

**Estimated duration:** 3–4 days  
**Goal:** All 7 team members see each other's avatars moving in real time.

### Tasks

#### 5.1 Create the Supabase Realtime channel

This is initialized once on office page mount, before Phaser starts:

```typescript
// hooks/useOfficeChannel.ts
export function useOfficeChannel(profile: Profile) {
  const channelRef = useRef<RealtimeChannel | null>(null);

  useEffect(() => {
    const channel = supabase.channel('office', {
      config: { presence: { key: profile.id } }
    });

    channel
      .on('presence', { event: 'sync' }, handleSync)
      .on('presence', { event: 'join' }, handleJoin)
      .on('presence', { event: 'leave' }, handleLeave)
      .on('broadcast', { event: 'meeting_link_set' }, handleMeetingLink)
      .on('broadcast', { event: 'meeting_link_cleared' }, handleMeetingCleared)
      .subscribe(async (status) => {
        if (status === 'SUBSCRIBED') {
          await channel.track(buildPresencePayload(profile, SPAWN_TILE, 'lobby'));
        }
      });

    channelRef.current = channel;
    return () => { channel.unsubscribe(); };
  }, [profile.id]);

  return channelRef;
}
```

#### 5.2 Bridge Phaser ↔ React (Event Bus)

Phaser and React run independently. They communicate through a simple typed event emitter:

```typescript
// lib/eventBus.ts
import mitt from 'mitt';

type Events = {
  'player:moved': { x: number; y: number; room: RoomSlug; animState: AnimState; facing: Direction };
  'remote:sync': { presences: Record<string, PresencePayload[]> };
  'remote:join': { presence: PresencePayload };
  'remote:leave': { userId: string };
  'meeting:set': { url: string; label?: string };
  'meeting:cleared': void;
};

export const eventBus = mitt<Events>();
```

- Phaser emits `player:moved` on every tile move
- React hook listens → calls `channel.track()` → Supabase broadcasts to others
- React hook receives remote presence sync → emits `remote:sync` to Phaser
- Phaser listens → renders remote avatars

#### 5.3 Remote player class

```typescript
// game/entities/RemotePlayer.ts
export class RemotePlayer {
  userId: string;
  sprite: Phaser.Physics.Arcade.Sprite;
  nameplate: Phaser.GameObjects.Text;
  
  constructor(scene: Phaser.Scene, payload: PresencePayload) {
    this.userId = payload.userId;
    const worldX = payload.x * 32 + 16;
    const worldY = payload.y * 32 + 16;
    
    this.sprite = scene.physics.add.sprite(worldX, worldY, 'avatar');
    this.sprite.setTint(parseInt(payload.avatarColor.replace('#', ''), 16));
    
    this.nameplate = scene.add.text(worldX, worldY - 24, payload.displayName, {
      fontSize: '10px',
      backgroundColor: '#00000088',
      padding: { x: 4, y: 2 },
    }).setOrigin(0.5);
  }
  
  update(payload: PresencePayload) {
    // Smooth tween to new position
    // Play correct animation
    // Move nameplate with sprite
  }
  
  destroy() {
    this.sprite.destroy();
    this.nameplate.destroy();
  }
}
```

#### 5.4 Remote player manager

```typescript
// game/managers/RemotePlayerManager.ts
export class RemotePlayerManager {
  private players = new Map<string, RemotePlayer>();
  
  sync(presences: Record<string, PresencePayload[]>, localUserId: string) {
    const activeIds = new Set<string>();
    
    Object.entries(presences).forEach(([userId, payloads]) => {
      if (userId === localUserId) return;  // skip self
      const payload = payloads[0];
      activeIds.add(userId);
      
      if (this.players.has(userId)) {
        this.players.get(userId)!.update(payload);
      } else {
        this.players.set(userId, new RemotePlayer(this.scene, payload));
      }
    });
    
    // Remove players who left
    this.players.forEach((player, userId) => {
      if (!activeIds.has(userId)) {
        player.destroy();
        this.players.delete(userId);
      }
    });
  }
}
```

#### 5.5 Presence throttling

Position updates fire at most once per tile move. Since tile movement has a 120ms tween, the maximum update rate is ~8 updates/second per player. This is healthy and does not need further throttling. For idle players, `channel.track()` is not called at all (no re-track if state hasn't changed).

#### 5.6 Deliverable

Two browser tabs (two different logged-in accounts) show both avatars. Moving in one tab causes the avatar to move in the other tab within < 200ms latency. Both avatars are correctly colored and named.

---

## 15. Phase 6 — Room Detection & Zone Logic

**Estimated duration:** 1–2 days  
**Goal:** The game knows which room each player is in. Room changes trigger events.

### Tasks

#### 6.1 Zone query on each tile move

After every successful tile move, query the zones layer:

```typescript
const newRoom = getRoomAtTile(newTileX, newTileY);

if (newRoom !== this.localPlayer.currentRoom) {
  this.onRoomTransition(this.localPlayer.currentRoom, newRoom);
  this.localPlayer.currentRoom = newRoom;
}
```

#### 6.2 Room transition effects

```typescript
onRoomTransition(from: RoomSlug, to: RoomSlug) {
  // 1. Update presence
  eventBus.emit('player:moved', { ...currentState, room: to });
  
  // 2. Camera: subtle brightness change per room
  this.cameras.main.flash(200, 0, 0, 0, false, null, null, 0.1);
  
  // 3. Ambient audio crossfade
  this.audioManager.transitionTo(to);
  
  // 4. HUD room label update
  eventBus.emit('hud:room_changed', { room: to });
  
  // 5. Check meeting link if entering conference
  if (to === 'conference') {
    eventBus.emit('conference:entered');
  }
  
  // 6. Log departure if leaving to lobby door area
  if (to === 'exit_zone') {
    this.handlePlayerLeave();
  }
}
```

#### 6.3 Remote room indicators

In the Who's Here panel (Phase 8 HUD), each player's presence payload includes their `room`. This is used to show a colored room badge next to their name in the HUD list.

#### 6.4 Deliverable

Correct room slug is tracked per player. Transitions fire correctly. Entering the lobby exit zone gracefully logs the player out.

---

## 16. Phase 7 — Conference Room & Meeting Links

**Estimated duration:** 2–3 days  
**Goal:** Coordinator sets a meeting link. Players entering the conference room see a popup to join.

### Tasks

#### 7.1 Set Meeting Link UI (coordinator only)

A button in the HUD: **"Start Meeting"** — visible only to users with a coordinator flag (for now, all 7 users can do this, or you can hardcode Nikola's user ID).

Clicking opens a small modal:

```
┌─────────────────────────────────┐
│  Start a Meeting                │
│                                 │
│  Meeting name (optional)        │
│  [_________________________]    │
│                                 │
│  Google Meet link               │
│  [_________________________]    │
│                                 │
│  [Cancel]   [Set Meeting Link]  │
└─────────────────────────────────┘
```

On submit:

```typescript
// Deactivate any existing active links
await supabase
  .from('conference_links')
  .update({ is_active: false })
  .eq('is_active', true);

// Insert new link
await supabase.from('conference_links').insert({
  set_by: profile.id,
  meet_url: meetUrl,
  label: label || 'Meeting in Progress',
  is_active: true,
});

// Broadcast to all connected clients immediately
channel.send({
  type: 'broadcast',
  event: 'meeting_link_set',
  payload: { url: meetUrl, label },
});

// System notification in HUD
channel.send({
  type: 'broadcast',
  event: 'system_message',
  payload: { text: `${profile.display_name} started a meeting in the Conference Room` },
});
```

#### 7.2 Visual indicator on the conference room

When a meeting link is active:
- The projector screen tile plays a pulsing green animation (Phaser tween on a colored overlay rectangle)
- A small "🟢 Meeting Active" label appears above the room entrance

When cleared:
- Overlay fades out
- Label disappears

#### 7.3 Join meeting popup

When a player's avatar enters the conference room zone:

```typescript
// In React (HUD layer, not Phaser)
eventBus.on('conference:entered', async () => {
  const { data } = await supabase
    .from('conference_links')
    .select('meet_url, label')
    .eq('is_active', true)
    .single();
    
  if (data) {
    setMeetingPopup({ url: data.meet_url, label: data.label, visible: true });
  }
});
```

The popup renders as a React overlay on top of the Phaser canvas:

```
┌─────────────────────────────────────┐
│  📹 Weekly Sync                     │
│  A meeting is happening here        │
│                                     │
│  [Join Meeting]    [Stay & Watch]   │
└─────────────────────────────────────┘
```

"Join Meeting" → `window.open(url, '_blank')`. Popup auto-dismisses after 10 seconds if no action.

#### 7.4 End meeting

Coordinator clicks "End Meeting" in HUD → clears `conference_links` → broadcasts `meeting_link_cleared` → all clients hide the conference room indicator and dismiss any open popups.

#### 7.5 Deliverable

Coordinator sets a Meet link. All currently connected users see the conference room light up green and receive a system notification. Any user who walks into the conference room sees the join popup. Meeting ends cleanly.

---

## 17. Phase 8 — UI Shell & HUD

**Estimated duration:** 2–3 days  
**Goal:** A polished HTML/React overlay sits on top of the Phaser canvas with all the UI controls.

### HUD Layout

```
┌──────────────────────────────────────────────────────────────┐
│  🏢 Freecords Office       [Conference Room: Meeting Active]  │
│                                                              │
│                                                              │
│            [  P H A S E R   C A N V A S  ]                  │
│                                                              │
│                                                              │
│  [Who's Here ▾]                            [Leave Office]   │
│  ● Deshad — My Office                                        │
│  ● Nikola — Conference Room                                  │
│  ● Member3 — Lounge                                          │
│  ● Member4 — Not in office                                   │
└──────────────────────────────────────────────────────────────┘
```

### HUD Components

#### Top bar
- App name / logo (left)
- Conference room status indicator (center) — hidden when no meeting active
- Meeting controls button (right) — "Start Meeting" or "End Meeting"

#### Who's Here panel (bottom left, collapsible)
- Shows all 7 team members
- Online = colored dot (their avatar color) + current room name
- Offline = grey dot + "Not in office"
- Expands/collapses on click

#### Leave Office button (bottom right)
- Triggers walk-to-door animation
- On animation complete: untrack from presence, sign out session, redirect to login

#### System message toast
- Appears at bottom center
- Shows messages like "Nikola started a meeting" or "Deshad left the office"
- Auto-dismisses after 4 seconds

#### Room label
- Small pill badge showing current room: "📁 My Office", "☕ Lounge", "📹 Conference Room"
- Positioned bottom-center above the leave button

### Implementation Note

All HUD elements are React components positioned absolutely over the Phaser canvas with `pointer-events: none` on the canvas wrapper. Interactive HUD elements (buttons, panels) use `pointer-events: auto`. This allows keyboard input to reach Phaser while mouse clicks work on HUD elements.

```typescript
// app/office/page.tsx
<div className="relative w-screen h-screen overflow-hidden bg-black">
  <div id="phaser-container" className="absolute inset-0 pointer-events-none" />
  <HUD />          {/* absolute positioned, various pointer-events */}
  <MeetingPopup /> {/* conditional overlay */}
  <SystemToast />  {/* bottom center toasts */}
</div>
```

---

## 18. Phase 9 — Polish, Animations & Sounds

**Estimated duration:** 3–4 days  
**Goal:** The office feels alive, warm, and enjoyable to use daily.

### Visual Polish

#### Ambient animations (Phaser sprite animations, looping)
- **Ceiling fan** in the lounge: slow rotating sprite, 4 frames, 4 fps
- **Monitor screen glow** on each desk: subtle pulse tween on a blue rect overlay
- **Plant sway**: 2-frame animation on potted plants, 1 fps, random offset per plant
- **Coffee steam**: 3-frame particle above the coffee pot in the lounge
- **Window light**: time-of-day based tint on window tile overlays (warm orange at golden hour, cool blue midday) — this is a preview of Phase 10 data
- **Door open/close**: animated door tile when a player crosses the entrance threshold

#### Player avatar polish
- **Shadow**: a semi-transparent ellipse under each avatar sprite, scales slightly with Y depth
- **Nameplate fade**: nameplates fade to 50% opacity for remote players not in your current room
- **Wave action**: pressing `Space` when another avatar is within 3 tiles triggers a `wave` animation on both avatars and shows a 👋 emoji particle

#### Conference room active state
- Projector screen: pulsing green rectangle with `LIVE` text when meeting active
- Chairs: when a player is in the conference room and seated, the chair tile behind them highlights subtly

### Sound Design

All audio files are free CC0 sources from https://freesound.org or https://opengameart.org.

| Sound | Trigger | File |
|---|---|---|
| Footstep (wood) | Each tile move in hallway/lounge | `footstep_wood.mp3` |
| Footstep (carpet) | Each tile move in offices | `footstep_carpet.mp3` |
| Door open | Entering/leaving office room | `door_creak.mp3` |
| Notification chime | System message received | `chime_soft.mp3` |
| Meeting start | Meeting link set by coordinator | `bell_soft.mp3` |
| Office ambience | Looping background in office areas | `office_ambience.mp3` |
| Lounge ambience | Looping background in lounge | `lounge_music.mp3` |

All sounds default to off with a toggle button in the HUD. Preference stored in `localStorage`.

### Performance

- Remote avatar positions update at most every 120ms (one tile move) — no update sent while idle
- Phaser renders at 60fps but real-time sync is event-driven, not frame-driven
- Nameplate text objects are pooled (not recreated on each sync)

---

## 19. Phase 10 — Timezone Overlays & Day/Night

**Estimated duration:** 2–3 days  
**Goal:** Each person's office room visually reflects their local time. A glance at the map tells you who's at their desk, who's asleep, and what time it is for each person.

### Data

Each profile has `timezone` (IANA string, e.g. `"Asia/Colombo"`). Local time is computed entirely client-side using the browser's `Intl.DateTimeFormat` API — no API calls needed.

```typescript
function getLocalTime(timezone: string): { hour: number; minute: number; label: string } {
  const now = new Date();
  const parts = new Intl.DateTimeFormat('en-US', {
    timeZone: timezone,
    hour: 'numeric',
    minute: 'numeric',
    hour12: false,
  }).formatToParts(now);
  
  const hour = parseInt(parts.find(p => p.type === 'hour')!.value);
  const minute = parseInt(parts.find(p => p.type === 'minute')!.value);
  return { hour, minute, label: `${hour.toString().padStart(2, '0')}:${minute.toString().padStart(2, '0')}` };
}
```

### Time Classification

```typescript
function getTimeOfDay(hour: number): 'deep_night' | 'early_morning' | 'work_hours' | 'evening' | 'night' {
  if (hour >= 0  && hour < 5)  return 'deep_night';
  if (hour >= 5  && hour < 9)  return 'early_morning';
  if (hour >= 9  && hour < 18) return 'work_hours';
  if (hour >= 18 && hour < 21) return 'evening';
  return 'night';
}
```

### Visual Implementation (Phaser)

Each office room has a **Phaser Rectangle overlay** covering the room tiles. Its alpha and fill color are driven by the room owner's local time:

| Time of Day | Overlay | Opacity | Window tint |
|---|---|---|---|
| `work_hours` | None | 0 | Warm daylight |
| `evening` | Warm amber | 0.08 | Orange-gold |
| `night` | Deep blue | 0.20 | Moon blue |
| `early_morning` | Purple-blue | 0.15 | Dim pre-dawn |
| `deep_night` | Dark navy | 0.40 | Near black |

Additionally, a small **info panel** appears above each office door nameplate showing:

```
┌─────────────────┐
│  🌙 02:30       │  ← their local time
│  Sleeping       │  ← status label
└─────────────────┘
```

Labels:
- `work_hours` → ☀️ Working hours
- `evening` → 🌆 Evening
- `night` → 🌙 Nighttime
- `early_morning` → 🌅 Early morning
- `deep_night` → 😴 Sleeping

### Update Frequency

Timezone overlays update every **60 seconds** via a React `setInterval` that emits updated tint values to Phaser via eventBus. No Supabase calls involved.

---

## 20. Phase 11 — Seasonality System

**Estimated duration:** 1–2 days  
**Goal:** Each person's office room reflects their current season.

### Logic

Each profile has `hemisphere` (`'north'` or `'south'`). Current month determines season:

```typescript
function getSeason(hemisphere: 'north' | 'south'): 'spring' | 'summer' | 'autumn' | 'winter' {
  const month = new Date().getMonth(); // 0 = January
  const northSeasons = ['winter','winter','spring','spring','spring','summer','summer','summer','autumn','autumn','autumn','winter'];
  const season = northSeasons[month];
  if (hemisphere === 'south') {
    const flip = { winter: 'summer', summer: 'winter', spring: 'autumn', autumn: 'spring' };
    return flip[season] as Season;
  }
  return season as Season;
}
```

### Visual Per Season

Each office room gets a small **seasonal accent** — a Phaser sprite object in the corner of the room that changes by season:

| Season | Room corner decoration | Window outside view |
|---|---|---|
| Spring | Small potted flower in bloom | Light green outside |
| Summer | Beach photo on wall | Bright blue sky |
| Autumn | Fallen leaves on windowsill | Orange-gold trees |
| Winter | Small snow globe on desk | Snow outside window |

This is purely decorative — one small sprite per room that swaps out. Low implementation cost, high charm value.

---

## 21. Deployment & Hosting

### Frontend — Vercel

- Connect GitHub repo to Vercel
- Production branch: `main`
- Preview branches: automatic previews on every PR
- Environment variables set in Vercel dashboard (not in repo)
- Custom domain (optional): add `office.freecords.com` or any domain in Vercel settings

### Backend — Supabase

- All managed by Supabase — no servers to operate
- Automatic backups on free tier (7 days)
- Realtime enabled for the `office` channel
- Auth: email/password provider enabled
- Storage: not used in this project

### CI/CD

```
Developer pushes to main branch
        │
        ▼
GitHub Actions (optional lint/type check)
        │
        ▼
Vercel auto-deploys in ~30 seconds
        │
        ▼
Live at production URL
```

### Environment Management

| Environment | Branch | URL |
|---|---|---|
| Production | `main` | `freecords-office.vercel.app` (or custom domain) |
| Staging | `develop` | `freecords-office-git-develop.vercel.app` |
| Local | — | `localhost:3000` |

Production and staging share the same Supabase project (small team — no need for separate Supabase instances). Use feature flags or a staging flag in env vars if needed.

---

## 22. Cost Breakdown

| Service | Plan | Monthly Cost |
|---|---|---|
| Vercel | Hobby (free) | $0 |
| Supabase | Free tier | $0 |
| Domain (optional) | Porkbun or Namecheap | ~$1/month ($10–12/year) |
| Tiled Map Editor | Free | $0 |
| Phaser 3 | Free (MIT license) | $0 |
| Libresprite | Free | $0 |
| Audio assets | CC0 from Freesound | $0 |
| Tilesets (Kenney) | CC0 | $0 |
| **Total** | | **$0 – $1/month** |

---

## 23. Bandwidth Analysis

### What travels over Supabase Realtime

Only state changes (tiny JSON). Animations and rendering are 100% client-side in Phaser.

Per position update payload: ~150 bytes  
Supabase broadcasts to all 7 clients: 150 × 7 = **~1,050 bytes per event**

### Estimated daily usage (7 people, generous movement)

```
20 trips/person/day × 30 tiles/trip × 3 updates/sec
= 1,800 move events/person/day

1,800 × 1,050 bytes = ~1.9 MB/person/day
× 7 people = ~13 MB/day

× 22 working days = ~286 MB/month
```

### Free Tier Limits

| Resource | Used | Limit | Headroom |
|---|---|---|---|
| Supabase bandwidth | ~286 MB/month | 2,000 MB | **86% remaining** |
| Vercel bandwidth (static assets) | ~50 MB/month | 100,000 MB | Irrelevant |
| Supabase DB storage | < 10 MB | 500 MB | Irrelevant |
| Supabase Realtime connections | 7 max concurrent | 200 | Irrelevant |

The free tier is safe with 7 members. Even 5× movement estimates = ~1.4 GB, still within limits.

---

## 24. File & Folder Structure

```
freecords-office/
├── app/
│   ├── (auth)/
│   │   └── login/
│   │       └── page.tsx            # Login form
│   ├── office/
│   │   └── page.tsx                # Main office page (Phaser canvas + HUD)
│   └── layout.tsx
│
├── components/
│   ├── GameCanvas.tsx              # Dynamic import wrapper for Phaser
│   ├── PhaserGame.tsx              # Phaser Game instance
│   └── hud/
│       ├── HUD.tsx                 # HUD root — positions all overlays
│       ├── WhoIsHere.tsx           # Collapsible presence panel
│       ├── TopBar.tsx              # App name + meeting status
│       ├── MeetingPopup.tsx        # Join meeting overlay
│       ├── MeetingControls.tsx     # Start/End meeting modal
│       ├── SystemToast.tsx         # Bottom center notifications
│       └── RoomLabel.tsx           # Current room pill badge
│
├── game/
│   ├── scenes/
│   │   ├── PreloadScene.ts         # Asset loading
│   │   └── OfficeScene.ts          # Main game scene
│   ├── entities/
│   │   ├── LocalPlayer.ts          # Local player class
│   │   └── RemotePlayer.ts         # Remote player class
│   ├── managers/
│   │   ├── RemotePlayerManager.ts  # Manages all remote player sprites
│   │   ├── AudioManager.ts         # Ambient sound management
│   │   └── ZoneManager.ts          # Room detection logic
│   ├── animations.ts               # Animation definitions
│   └── constants.ts                # Tile size, spawn point, room slugs
│
├── hooks/
│   ├── useProfile.ts               # Load own profile from Supabase
│   ├── useOfficeChannel.ts         # Supabase Realtime channel management
│   └── useTimezone.ts              # Timezone overlay calculations
│
├── lib/
│   ├── supabase/
│   │   └── client.ts               # Browser Supabase client
│   ├── eventBus.ts                 # Phaser ↔ React event bridge
│   └── timezone.ts                 # Time-of-day and season utilities
│
├── types/
│   └── office.ts                   # Shared TypeScript types (PresencePayload, etc.)
│
├── public/
│   └── assets/
│       ├── maps/
│       │   └── office.json         # Tiled map export
│       ├── tilesets/
│       │   ├── interior.png
│       │   └── furniture.png
│       ├── sprites/
│       │   └── avatar.png          # Avatar sprite sheet
│       ├── audio/
│       │   ├── footstep_wood.mp3
│       │   ├── footstep_carpet.mp3
│       │   ├── office_ambience.mp3
│       │   └── lounge_music.mp3
│       └── ui/
│           └── nameplate.png
│
├── middleware.ts                   # Auth session guard
├── .env.local                      # Supabase keys (not committed)
├── .env.example                    # Template for env vars
├── next.config.js
├── tailwind.config.ts
└── tsconfig.json
```

---

## 25. Open Questions & Decisions

These need to be decided before or during development:

| # | Question | Options | Recommendation |
|---|---|---|---|
| 1 | Custom domain or use `.vercel.app`? | Buy `freecords-office.com` (~$10/yr) vs free vercel subdomain | Use Vercel subdomain for MVP, buy domain if it becomes permanent |
| 2 | Who can set a meeting link? | Only Nikola, or all 7 team members | All 7 for simplicity — it's a trusted internal tool |
| 3 | Avatar customization? | Fixed color per person vs user-selectable | Fixed per person in DB for Phase 1, selectable later |
| 4 | Avatar art: use free asset or commission? | Free LPC-style sprite vs custom pixel art | Use free LPC sprite for MVP, optionally commission custom ones after |
| 5 | Sound on by default? | On or off | Off by default, user toggles. Stored in localStorage |
| 6 | Conference room auto-open vs popup? | `window.open()` on zone entry vs popup with button | Popup — browsers block unsolicited `window.open()`, popup is more polite |
| 7 | How many conference rooms? | 1 or 2 | 1 for now — add a second if demand appears |
| 8 | Supabase email confirmation on signup? | Confirm or skip | Skip — admin creates all accounts manually, no user-initiated signup |
| 9 | Session timeout? | Keep session alive vs auto-logout after X hours | Auto-logout at midnight local time (keeps DB clean) |
| 10 | Seasonal sprites: custom or emoji overlays? | Pixel art sprites vs emoji/text overlays | Emoji/text overlays for Phase 11 MVP — fast to build, replace with sprites later |

---

*End of document. Phases 1–9 represent the core buildable MVP. Phases 10–11 are enhancement layers added after the core is stable and deployed.*