# Freecords Virtual Office — Step-by-Step Execution Plan

**Version:** 1.0  
**Companion to:** `freecords-virtual-office-design.md`  
**Purpose:** Exact ordered actions to take from zero to deployed, phase by phase  
**Rule:** Do not move to the next step until the current step's checkpoint passes.

---

## How to Use This Document

Each step has:
- **What to do** — the exact action
- **How to verify** — what "done" looks like before moving on
- A `[ ]` checkbox so you can track progress

Phases are ordered. Steps within a phase are ordered. Do not skip ahead.

---

## Pre-Work Checklist

Before writing a single line of code, complete these:

- [ ] Confirm all 7 team member names and their timezones (IANA format, e.g. `Asia/Colombo`)
- [ ] Confirm which hemisphere each team member is in (`north` or `south`)
- [ ] Decide: who can set meeting links? (all 7, or just Nikola) — affects one config constant
- [ ] Decide: custom domain or use free `vercel.app` subdomain for MVP?
- [ ] Install on your machine:
  - [ ] Node.js 20+ (`node -v`)
  - [ ] Git (`git --version`)
  - [ ] VS Code or your preferred editor
  - [ ] **Tiled Map Editor** — https://www.mapeditor.org (free, download and install)
  - [ ] **Libresprite** — https://libresprite.github.io (free pixel art editor, for avatar sprite)
- [ ] Create accounts (all free):
  - [ ] https://supabase.com — sign up
  - [ ] https://vercel.com — sign up (connect with GitHub)
  - [ ] https://github.com — you already have this

---

## Phase 1 — Project Setup & Infrastructure

**Goal:** A blank Next.js app that talks to Supabase and is live on Vercel.  
**Time estimate:** Half a day

---

### Step 1.1 — Create the GitHub repository

- [ ] Go to github.com → New repository
- [ ] Name it `freecords-office`
- [ ] Set to **Private**
- [ ] Do NOT initialize with README (you'll push from local)
- [ ] Copy the repo URL

---

### Step 1.2 — Scaffold the Next.js project locally

Run this in your terminal in whatever folder you keep projects:

```bash
npx create-next-app@latest freecords-office \
  --typescript \
  --tailwind \
  --app \
  --no-src-dir \
  --import-alias "@/*"
```

Answer the prompts:
- Would you like to use ESLint? → **Yes**
- Would you like to use `src/` directory? → **No**

Then push to GitHub:

```bash
cd freecords-office
git remote add origin YOUR_GITHUB_REPO_URL
git branch -M main
git push -u origin main
```

**Checkpoint:** `npm run dev` opens `localhost:3000` with the Next.js default page.

---

### Step 1.3 — Install all dependencies

```bash
npm install phaser @supabase/supabase-js @supabase/ssr mitt
npm install -D @types/node
```

- `phaser` — game engine
- `@supabase/supabase-js` — Supabase client
- `@supabase/ssr` — Supabase auth helpers for Next.js App Router
- `mitt` — tiny event emitter (Phaser ↔ React bridge)

**Checkpoint:** `npm install` completes with no errors. `node_modules` exists.

---

### Step 1.4 — Create Supabase project

- [ ] Go to https://app.supabase.com → New project
- [ ] Name: `freecords-office`
- [ ] Password: generate a strong one and save it somewhere safe
- [ ] Region: choose closest to majority of team (e.g. `eu-west-1` for Europe, `ap-southeast-1` for Asia)
- [ ] Wait ~2 minutes for project to spin up

Once ready:
- [ ] Go to **Project Settings → API**
- [ ] Copy `Project URL` → this is your `SUPABASE_URL`
- [ ] Copy `anon public` key → this is your `SUPABASE_ANON_KEY`

---

### Step 1.5 — Configure environment variables

Create `.env.local` in the project root:

```env
NEXT_PUBLIC_SUPABASE_URL=https://xxxxxxxxxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

Create `.env.example` (safe to commit — no real values):

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

Add `.env.local` to `.gitignore` (it should already be there from Next.js scaffold — verify):

```bash
grep ".env.local" .gitignore
# Should print: .env.local
```

**Checkpoint:** `.env.local` exists locally. It is NOT committed to git (`git status` should not show it).

---

### Step 1.6 — Create Supabase client utility

Create the file `lib/supabase/client.ts`:

```typescript
import { createBrowserClient } from '@supabase/ssr';

export const supabase = createBrowserClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
);
```

**Checkpoint:** No TypeScript errors in this file.

---

### Step 1.7 — Run database migrations in Supabase

Go to **Supabase Dashboard → SQL Editor** and run this entire block:

```sql
-- 1. Profiles table
CREATE TABLE profiles (
  id            UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  display_name  TEXT NOT NULL,
  avatar_color  TEXT NOT NULL DEFAULT '#6C63FF',
  avatar_style  TEXT NOT NULL DEFAULT 'default',
  timezone      TEXT NOT NULL DEFAULT 'UTC',
  hemisphere    TEXT NOT NULL DEFAULT 'north',
  room_slug     TEXT NOT NULL,
  created_at    TIMESTAMPTZ DEFAULT now()
);

-- 2. Conference links table
CREATE TABLE conference_links (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  set_by      UUID REFERENCES profiles(id),
  meet_url    TEXT NOT NULL,
  label       TEXT,
  is_active   BOOLEAN DEFAULT true,
  created_at  TIMESTAMPTZ DEFAULT now(),
  expires_at  TIMESTAMPTZ
);

-- 3. Office sessions table
CREATE TABLE office_sessions (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id        UUID REFERENCES profiles(id),
  logged_in_at   TIMESTAMPTZ DEFAULT now(),
  logged_out_at  TIMESTAMPTZ
);

-- 4. RLS policies
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE conference_links ENABLE ROW LEVEL SECURITY;
ALTER TABLE office_sessions ENABLE ROW LEVEL SECURITY;

CREATE POLICY "read_all_profiles"
  ON profiles FOR SELECT
  USING (auth.role() = 'authenticated');

CREATE POLICY "update_own_profile"
  ON profiles FOR UPDATE
  USING (auth.uid() = id);

CREATE POLICY "read_links"
  ON conference_links FOR SELECT
  USING (auth.role() = 'authenticated');

CREATE POLICY "manage_links"
  ON conference_links FOR ALL
  USING (auth.role() = 'authenticated');

CREATE POLICY "manage_own_session"
  ON office_sessions FOR ALL
  USING (auth.uid() = user_id);
```

**Checkpoint:** Go to **Table Editor** in Supabase. You should see three tables: `profiles`, `conference_links`, `office_sessions`.

---

### Step 1.8 — Enable Supabase Realtime

- [ ] Go to **Supabase Dashboard → Realtime**
- [ ] Click **Inspect** (or "Enable Realtime" if prompted)
- [ ] Confirm Realtime is active for the project

No channel configuration needed here — channels are created in code.

---

### Step 1.9 — Configure Supabase Auth

- [ ] Go to **Authentication → Providers**
- [ ] Confirm **Email** is enabled (it is by default)
- [ ] Go to **Authentication → Settings**
- [ ] Turn OFF **"Enable email confirmations"** — this is an internal tool, you'll create accounts manually
- [ ] Set **Site URL** to `http://localhost:3000` for now (update to Vercel URL after deploy)

---

### Step 1.10 — Deploy to Vercel

- [ ] Go to https://vercel.com → Add New Project
- [ ] Import your `freecords-office` GitHub repo
- [ ] Framework preset: **Next.js** (auto-detected)
- [ ] Add environment variables (from your `.env.local`):
  - `NEXT_PUBLIC_SUPABASE_URL`
  - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- [ ] Click **Deploy**

After deploy:
- [ ] Copy your Vercel URL (e.g. `freecords-office.vercel.app`)
- [ ] Go back to **Supabase → Authentication → Settings**
- [ ] Update **Site URL** to your Vercel URL
- [ ] Add Vercel URL to **Redirect URLs** list

**Checkpoint:** Vercel URL loads the Next.js default page. Supabase has correct Site URL.

---

### Step 1.11 — Verify Supabase connection from browser

In `app/page.tsx`, temporarily add a connection test:

```typescript
'use client';
import { supabase } from '@/lib/supabase/client';
import { useEffect } from 'react';

export default function Home() {
  useEffect(() => {
    supabase.from('profiles').select('count').then(console.log);
  }, []);
  return <div>Supabase test</div>;
}
```

Open browser console on `localhost:3000`. You should see a response object (even if data is empty — no error means connection works).

**Checkpoint:** No Supabase connection errors in browser console. Remove the test code after confirming.

---

**Phase 1 Complete ✓**  
Git commit: `git add . && git commit -m "feat: phase 1 — project setup and infrastructure"`

---

## Phase 2 — Authentication & User Profiles

**Goal:** All 7 team members can log in. Session persists. Unknown users are blocked.  
**Time estimate:** 1–2 days

---

### Step 2.1 — Create the shared TypeScript types file

Create `types/office.ts`:

```typescript
export type RoomSlug =
  | 'lobby'
  | 'lounge'
  | 'conference'
  | `office_${string}`;

export type AnimState =
  | 'idle_down' | 'idle_up' | 'idle_left' | 'idle_right'
  | 'walk_down' | 'walk_up' | 'walk_left' | 'walk_right'
  | 'seated';

export type Direction = 'up' | 'down' | 'left' | 'right';

export interface Profile {
  id: string;
  display_name: string;
  avatar_color: string;
  avatar_style: string;
  timezone: string;
  hemisphere: 'north' | 'south';
  room_slug: string;
  created_at: string;
}

export interface PresencePayload {
  userId: string;
  displayName: string;
  avatarColor: string;
  x: number;
  y: number;
  room: RoomSlug;
  animState: AnimState;
  facing: Direction;
}

export interface ConferenceLink {
  id: string;
  meet_url: string;
  label: string | null;
  is_active: boolean;
  created_at: string;
}
```

---

### Step 2.2 — Create auth middleware

Create `middleware.ts` in the project root:

```typescript
import { createServerClient } from '@supabase/ssr';
import { NextResponse, type NextRequest } from 'next/server';

export async function middleware(request: NextRequest) {
  const response = NextResponse.next();

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll: () => request.cookies.getAll(),
        setAll: (cookies) => cookies.forEach(({ name, value, options }) =>
          response.cookies.set(name, value, options)
        ),
      },
    }
  );

  const { data: { session } } = await supabase.auth.getSession();
  const isLoginPage = request.nextUrl.pathname === '/login';

  if (!session && !isLoginPage) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  if (session && isLoginPage) {
    return NextResponse.redirect(new URL('/office', request.url));
  }

  return response;
}

export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico|assets).*)'],
};
```

**Checkpoint:** Visiting `localhost:3000/office` redirects to `localhost:3000/login` (no session yet).

---

### Step 2.3 — Build the login page

Create the folder structure: `app/login/page.tsx`

Build a clean login form:
- Freecords logo or wordmark at top
- "Welcome to the Office" heading
- Email input field
- Password input field
- "Enter the Office" button
- Error message area (for wrong credentials)
- No sign-up link (internal tool — accounts are admin-created)

Logic on submit:
```typescript
const { data, error } = await supabase.auth.signInWithPassword({ email, password });
if (error) setErrorMessage('Invalid email or password');
if (data.session) router.push('/office');
```

Style with Tailwind. Keep it warm and minimal — this is the entrance to the office.

**Checkpoint:** Submitting wrong credentials shows an error message. Page does not crash.

---

### Step 2.4 — Create user accounts for all 7 team members

Do this in **Supabase Dashboard → Authentication → Users**:

- [ ] Click **"Add user"** → **"Create new user"**
- [ ] Enter email and set a temporary password
- [ ] Repeat for all 7 team members
- [ ] Copy each user's UUID (visible in the Users table)

---

### Step 2.5 — Insert profile rows for all 7 members

In **Supabase SQL Editor**, insert profile data. Fill in each person's actual UUID and timezone:

```sql
INSERT INTO profiles (id, display_name, avatar_color, timezone, hemisphere, room_slug)
VALUES
  ('UUID-OF-MEMBER-1', 'Deshad',   '#6C63FF', 'Asia/Colombo',     'north', 'office_deshad'),
  ('UUID-OF-MEMBER-2', 'Nikola',   '#FF6B6B', 'Europe/Belgrade',   'north', 'office_nikola'),
  ('UUID-OF-MEMBER-3', 'Name3',    '#4ECDC4', 'America/New_York',  'north', 'office_member3'),
  ('UUID-OF-MEMBER-4', 'Name4',    '#FFE66D', 'Europe/London',     'north', 'office_member4'),
  ('UUID-OF-MEMBER-5', 'Name5',    '#A8E6CF', 'Asia/Tokyo',        'north', 'office_member5'),
  ('UUID-OF-MEMBER-6', 'Name6',    '#FF8B94', 'Australia/Sydney',  'south', 'office_member6'),
  ('UUID-OF-MEMBER-7', 'Name7',    '#C3A6FF', 'America/Los_Angeles','north','office_member7');
```

**Checkpoint:** Go to Supabase Table Editor → `profiles`. You see 7 rows, one per team member.

---

### Step 2.6 — Create the useProfile hook

Create `hooks/useProfile.ts`:

```typescript
'use client';
import { useEffect, useState } from 'react';
import { supabase } from '@/lib/supabase/client';
import { Profile } from '@/types/office';

export function useProfile() {
  const [profile, setProfile] = useState<Profile | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    supabase.auth.getUser().then(({ data: { user } }) => {
      if (!user) { setLoading(false); return; }
      supabase.from('profiles')
        .select('*')
        .eq('id', user.id)
        .single()
        .then(({ data }) => {
          setProfile(data);
          setLoading(false);
        });
    });
  }, []);

  return { profile, loading };
}
```

---

### Step 2.7 — Create a protected office route placeholder

Create `app/office/page.tsx` temporarily:

```typescript
'use client';
import { useProfile } from '@/hooks/useProfile';
import { supabase } from '@/lib/supabase/client';
import { useRouter } from 'next/navigation';

export default function OfficePage() {
  const { profile, loading } = useProfile();
  const router = useRouter();

  const handleLogout = async () => {
    await supabase.auth.signOut();
    router.push('/login');
  };

  if (loading) return <div>Loading...</div>;

  return (
    <div>
      <p>Welcome, {profile?.display_name}</p>
      <button onClick={handleLogout}>Leave Office</button>
    </div>
  );
}
```

**Checkpoint:** Log in as one of the 7 team members. `/office` shows their display name. Logout works and redirects back to `/login`. Refreshing `/office` stays logged in (session persists). Visiting `/office` in a new private browser window redirects to `/login`.

---

**Phase 2 Complete ✓**  
Git commit: `git add . && git commit -m "feat: phase 2 — auth and user profiles"`

---

## Phase 3 — Map Design & Phaser Rendering

**Goal:** The office map renders in the browser. No movement yet.  
**Time estimate:** 4–5 days (map design is the longest part of this phase)

---

### Step 3.1 — Download free tilesets

Download these free CC0 tilesets:

- [ ] **Kenney Tiny Town**: https://kenney.nl/assets/tiny-town → download ZIP → extract
- [ ] **Kenney Tiny Dungeon** (for walls/doors): https://kenney.nl/assets/tiny-dungeon
- [ ] **LPC Interior** (for furniture detail): https://opengameart.org/content/lpc-interior-castle-tiles

Place the `.png` files you'll use into your project at: `public/assets/tilesets/`

Rename them clearly:
- `public/assets/tilesets/interior.png`
- `public/assets/tilesets/furniture.png`

---

### Step 3.2 — Open Tiled Map Editor and create a new map

- [ ] Open Tiled
- [ ] File → New Map
- [ ] Orientation: **Orthogonal**
- [ ] Tile layer format: **CSV**
- [ ] Tile render order: **Right Down**
- [ ] Map size: Fixed → **60 tiles wide, 40 tiles tall**
- [ ] Tile size: **32px × 32px**
- [ ] Save as `office.tmx` in your `public/assets/maps/` folder

---

### Step 3.3 — Import tilesets into Tiled

- [ ] Map → New Tileset
- [ ] Browse to `interior.png` → Set tile size to 32×32 → OK
- [ ] Repeat for `furniture.png`

---

### Step 3.4 — Create all map layers in Tiled

In the Layers panel (right side), create these layers in this exact order (bottom to top):

| Layer Name | Type | Purpose |
|---|---|---|
| `floor` | Tile Layer | Base floors — carpet, wood |
| `shadows` | Tile Layer | Furniture shadows |
| `furniture_below` | Tile Layer | Chairs, floor items |
| `walls` | Tile Layer | Room walls |
| `decor` | Tile Layer | Plants, rugs, wall art |
| `furniture_above` | Tile Layer | Desks, shelves, counters |
| `collision` | Tile Layer | Invisible wall/block tiles |
| `zones` | Object Layer | Rectangle regions per room |

---

### Step 3.5 — Paint the map

Work from bottom layer up. Suggested order:

**Floor layer first:**
- [ ] Paint the entire map with a neutral floor tile (hallway/corridor color)
- [ ] Paint each individual office with a warm carpet tile (different color per room, or use a single color)
- [ ] Paint the lounge with a different carpet
- [ ] Paint the conference room with a professional tile
- [ ] Paint the lobby/entrance with a entrance mat + hard floor

**Walls next:**
- [ ] Draw outer walls around each room
- [ ] Add doorway gaps in each room wall (2 tiles wide)
- [ ] Add corridor walls between room rows

**Furniture layers:**
- [ ] Place desk + chair in each individual office (player sits at desk)
- [ ] Place couch + coffee table + plants in lounge
- [ ] Place long table + chairs in conference room
- [ ] Place projector screen on one wall of conference room
- [ ] Place entrance mat + small decorative items in lobby

**Decor:**
- [ ] Add plants in corners
- [ ] Add rugs under furniture
- [ ] Add wall art (bookshelf tiles, frames)

**Nameplates on office doors:**
These will be Phaser Text objects added in code, not tiles. Leave the door tile as a plain door — the nameplate is added dynamically per team member.

---

### Step 3.6 — Set up the collision layer

- [ ] Select the `collision` layer
- [ ] Use a bright, visible tile (any tile — it will be hidden in code) to paint every solid tile:
  - All wall tiles
  - All furniture tile positions where a player can't walk
  - The map border (entire outer edge)
  - Inside of each room except walkable floor areas
- [ ] For every tile you paint in this layer: right-click tile → Tile Properties → Add property → Name: `collides`, Type: `bool`, Value: `true`

> **Tip:** In Tiled, you can set a custom property on the tileset tile itself (not the layer tile) and it applies everywhere that tile is placed. This is faster than setting it per-placement.

---

### Step 3.7 — Set up the zones layer (object layer)

- [ ] Select the `zones` layer
- [ ] Use **Insert Rectangle** tool
- [ ] Draw a rectangle covering the entire floor area of the lobby → Properties → Name: `lobby`, add custom property `roomSlug: lobby`
- [ ] Repeat for every room:

| Zone name | roomSlug value |
|---|---|
| Lobby / entrance area | `lobby` |
| Lounge | `lounge` |
| Conference room | `conference` |
| Each team member's office | `office_deshad`, `office_nikola`, etc. |
| The exit tile (door out) | `exit_zone` |

---

### Step 3.8 — Export the map

- [ ] File → Export As
- [ ] Format: **JSON map files (*.json)**
- [ ] Save to: `public/assets/maps/office.json`
- [ ] Check the JSON file opened in a text editor — it should have `layers` array with your layer names

**Checkpoint:** `office.json` exists and contains your named layers. File size should be 50–200KB.

---

### Step 3.9 — Set up Phaser in Next.js

Create `components/GameCanvas.tsx`:

```typescript
'use client';
import dynamic from 'next/dynamic';
import { Profile } from '@/types/office';

const PhaserGame = dynamic(() => import('./PhaserGame'), { ssr: false });

interface Props {
  profile: Profile;
}

export default function GameCanvas({ profile }: Props) {
  return (
    <div id="phaser-container" className="absolute inset-0">
      <PhaserGame profile={profile} />
    </div>
  );
}
```

---

### Step 3.10 — Create the Phaser game instance

Create `components/PhaserGame.tsx`:

```typescript
'use client';
import { useEffect, useRef } from 'react';
import Phaser from 'phaser';
import { PreloadScene } from '@/game/scenes/PreloadScene';
import { OfficeScene } from '@/game/scenes/OfficeScene';
import { Profile } from '@/types/office';

interface Props {
  profile: Profile;
}

export default function PhaserGame({ profile }: Props) {
  const gameRef = useRef<Phaser.Game | null>(null);

  useEffect(() => {
    if (gameRef.current) return;

    const config: Phaser.Types.Core.GameConfig = {
      type: Phaser.AUTO,
      parent: 'phaser-container',
      width: window.innerWidth,
      height: window.innerHeight,
      pixelArt: true,
      backgroundColor: '#1a1a2e',
      scale: {
        mode: Phaser.Scale.RESIZE,
        autoCenter: Phaser.Scale.CENTER_BOTH,
      },
      physics: {
        default: 'arcade',
        arcade: { debug: false },
      },
      scene: [PreloadScene, OfficeScene],
    };

    gameRef.current = new Phaser.Game(config);
    gameRef.current.registry.set('profile', profile);

    return () => {
      gameRef.current?.destroy(true);
      gameRef.current = null;
    };
  }, []);

  return null;
}
```

---

### Step 3.11 — Create PreloadScene

Create `game/scenes/PreloadScene.ts`:

```typescript
export class PreloadScene extends Phaser.Scene {
  constructor() { super('PreloadScene'); }

  preload() {
    // Show a simple loading bar
    const bar = this.add.rectangle(
      this.scale.width / 2, this.scale.height / 2, 400, 12, 0x6C63FF
    );
    this.load.on('progress', (v: number) => bar.setScale(v, 1));

    // Map
    this.load.tilemapTiledJSON('office', '/assets/maps/office.json');

    // Tilesets (names must match what you named them in Tiled)
    this.load.image('interior', '/assets/tilesets/interior.png');
    this.load.image('furniture', '/assets/tilesets/furniture.png');

    // Placeholder avatar (a 24×32 colored rectangle for now — real sprite in Phase 4)
    const canvas = document.createElement('canvas');
    canvas.width = 24; canvas.height = 32;
    const ctx = canvas.getContext('2d')!;
    ctx.fillStyle = '#FFFFFF';
    ctx.fillRect(0, 0, 24, 32);
    this.textures.addCanvas('avatar_placeholder', canvas);
  }

  create() {
    this.scene.start('OfficeScene');
  }
}
```

---

### Step 3.12 — Create OfficeScene (map rendering only)

Create `game/scenes/OfficeScene.ts`:

```typescript
export class OfficeScene extends Phaser.Scene {
  constructor() { super('OfficeScene'); }

  create() {
    const map = this.make.tilemap({ key: 'office' });

    // Add tilesets — first arg must match the name in Tiled, second must match load.image key
    const interior = map.addTilesetImage('interior', 'interior')!;
    const furniture = map.addTilesetImage('furniture', 'furniture')!;
    const allTiles = [interior, furniture];

    // Render layers in correct Z order
    map.createLayer('floor', allTiles, 0, 0);
    map.createLayer('shadows', allTiles, 0, 0);
    map.createLayer('furniture_below', allTiles, 0, 0);
    map.createLayer('walls', allTiles, 0, 0);
    map.createLayer('decor', allTiles, 0, 0);

    // furniture_above renders in front of everything including players
    const aboveLayer = map.createLayer('furniture_above', allTiles, 0, 0)!;
    aboveLayer.setDepth(100);

    // Collision layer — invisible
    const collisionLayer = map.createLayer('collision', allTiles, 0, 0)!;
    collisionLayer.setVisible(false);
    collisionLayer.setCollisionByProperty({ collides: true });

    // Camera
    this.cameras.main.setBounds(0, 0, map.widthInPixels, map.heightInPixels);
    this.cameras.main.setZoom(1.5);
    this.cameras.main.centerOn(
      map.widthInPixels / 2,
      map.heightInPixels / 2
    );
  }
}
```

---

### Step 3.13 — Wire the canvas into the office page

Update `app/office/page.tsx`:

```typescript
'use client';
import { useProfile } from '@/hooks/useProfile';
import GameCanvas from '@/components/GameCanvas';

export default function OfficePage() {
  const { profile, loading } = useProfile();

  if (loading) return (
    <div className="w-screen h-screen bg-gray-900 flex items-center justify-center text-white">
      Loading office...
    </div>
  );

  if (!profile) return null;

  return (
    <div className="relative w-screen h-screen overflow-hidden bg-gray-900">
      <GameCanvas profile={profile} />
    </div>
  );
}
```

**Checkpoint:** Log in and go to `/office`. The Phaser canvas fills the screen. The map renders — you can see floors, walls, furniture. Camera is centered. No movement yet but the office looks correct visually.

> If the map looks wrong (missing tiles, wrong tile images): open Tiled, check that tileset names match exactly what you wrote in `addTilesetImage()`. The first argument must match the tileset name in your Tiled project.

---

**Phase 3 Complete ✓**  
Git commit: `git add . && git commit -m "feat: phase 3 — map design and Phaser rendering"`

---

## Phase 4 — Avatar Movement System

**Goal:** Your avatar moves around the map with arrow keys. Camera follows. Collisions work.  
**Time estimate:** 3–4 days

---

### Step 4.1 — Get or create the avatar sprite sheet

**Option A (fastest) — Use a free LPC sprite:**
- Download from: https://opengameart.org/content/lpc-character-sprites → pick one
- These come pre-packaged with walk animations in the standard layout (down/left/right/up rows)

**Option B — Create in Libresprite:**
- New file: 192×128 pixels (8 columns × 4 rows, each frame 24×32)
- Draw a simple character: body, head, color fill
- Export as `avatar.png`

Place the sprite sheet at: `public/assets/sprites/avatar.png`

For now, even a rough placeholder is fine — you can replace the art at any time without touching any code.

---

### Step 4.2 — Define sprite sheet frame layout

Update `game/constants.ts`:

```typescript
export const TILE_SIZE = 32;

export const SPAWN_TILE = { x: 30, y: 37 }; // update to match your map's lobby tile

export const AVATAR_FRAME_SIZE = { width: 24, height: 32 };

// Adjust these frame numbers to match your specific sprite sheet layout
export const ANIMATION_FRAMES = {
  walk_down:  [0, 1, 2, 3],
  walk_left:  [4, 5, 6, 7],
  walk_right: [8, 9, 10, 11],
  walk_up:    [12, 13, 14, 15],
  idle_down:  [0],             // just use first walk frame as idle if no dedicated idle
  idle_up:    [12],
  idle_left:  [4],
  idle_right: [8],
  seated:     [0],
};

export const MOVE_DURATION_MS = 130; // milliseconds per tile move — controls speed feel
```

---

### Step 4.3 — Load the avatar sprite in PreloadScene

Add to `PreloadScene.preload()`:

```typescript
this.load.spritesheet('avatar', '/assets/sprites/avatar.png', {
  frameWidth: AVATAR_FRAME_SIZE.width,
  frameHeight: AVATAR_FRAME_SIZE.height,
});
```

---

### Step 4.4 — Create the animation definitions

Create `game/animations.ts`:

```typescript
import Phaser from 'phaser';
import { ANIMATION_FRAMES } from './constants';

export function defineAnimations(scene: Phaser.Scene) {
  Object.entries(ANIMATION_FRAMES).forEach(([key, frames]) => {
    if (scene.anims.exists(key)) return; // don't redefine on hot reload
    scene.anims.create({
      key,
      frames: scene.anims.generateFrameNumbers('avatar', { frames }),
      frameRate: key.startsWith('walk') ? 8 : 2,
      repeat: key.startsWith('idle') || key === 'seated' ? -1 : 0,
    });
  });
}
```

---

### Step 4.5 — Create the eventBus

Create `lib/eventBus.ts`:

```typescript
import mitt from 'mitt';
import { PresencePayload, RoomSlug, AnimState, Direction } from '@/types/office';

type Events = {
  'player:moved': {
    x: number;
    y: number;
    room: RoomSlug;
    animState: AnimState;
    facing: Direction;
  };
  'remote:sync': { presences: Record<string, PresencePayload[]> };
  'remote:join': { presence: PresencePayload };
  'remote:leave': { userId: string };
  'meeting:set': { url: string; label?: string };
  'meeting:cleared': void;
  'hud:room_changed': { room: RoomSlug };
  'conference:entered': void;
  'player:left_office': void;
};

export const eventBus = mitt<Events>();
```

---

### Step 4.6 — Create the LocalPlayer class

Create `game/entities/LocalPlayer.ts`:

```typescript
import Phaser from 'phaser';
import { Direction, AnimState, RoomSlug } from '@/types/office';
import { TILE_SIZE, MOVE_DURATION_MS } from '../constants';
import { eventBus } from '@/lib/eventBus';

export class LocalPlayer {
  scene: Phaser.Scene;
  sprite: Phaser.GameObjects.Sprite;
  nameplate: Phaser.GameObjects.Text;
  tileX: number;
  tileY: number;
  facing: Direction = 'down';
  isMoving = false;
  currentRoom: RoomSlug = 'lobby';
  idleTimer = 0;
  isSeated = false;

  constructor(scene: Phaser.Scene, tileX: number, tileY: number, displayName: string, color: string) {
    this.scene = scene;
    this.tileX = tileX;
    this.tileY = tileY;

    const worldX = tileX * TILE_SIZE + TILE_SIZE / 2;
    const worldY = tileY * TILE_SIZE + TILE_SIZE / 2;

    this.sprite = scene.add.sprite(worldX, worldY, 'avatar');
    this.sprite.setTint(parseInt(color.replace('#', ''), 16));
    this.sprite.play('idle_down');

    this.nameplate = scene.add.text(worldX, worldY - 28, displayName, {
      fontSize: '9px',
      color: '#ffffff',
      backgroundColor: '#00000099',
      padding: { x: 4, y: 2 },
    }).setOrigin(0.5).setDepth(200);

    scene.cameras.main.startFollow(this.sprite, true, 0.08, 0.08);
  }

  moveTo(tileX: number, tileY: number) {
    this.isMoving = true;
    this.idleTimer = 0;
    this.isSeated = false;
    this.tileX = tileX;
    this.tileY = tileY;

    const worldX = tileX * TILE_SIZE + TILE_SIZE / 2;
    const worldY = tileY * TILE_SIZE + TILE_SIZE / 2;

    this.scene.tweens.add({
      targets: this.sprite,
      x: worldX,
      y: worldY,
      duration: MOVE_DURATION_MS,
      ease: 'Linear',
      onComplete: () => { this.isMoving = false; },
    });
  }

  setIdle() {
    this.sprite.play(`idle_${this.facing}`, true);
  }

  sitDown() {
    if (!this.isSeated) {
      this.isSeated = true;
      this.sprite.play('seated', true);
    }
  }

  update(delta: number) {
    // Keep nameplate glued to sprite
    this.nameplate.setPosition(this.sprite.x, this.sprite.y - 28);
    this.nameplate.setDepth(this.sprite.y + 200);
    this.sprite.setDepth(this.sprite.y);

    // Idle → seated transition
    if (!this.isMoving) {
      this.idleTimer += delta;
      if (this.idleTimer > 60000 && this.currentRoom.startsWith('office_')) {
        this.sitDown();
      }
    }
  }
}
```

---

### Step 4.7 — Wire movement into OfficeScene

Add to `OfficeScene.ts` — extend the `create()` and add `update()`:

```typescript
import { defineAnimations } from '../animations';
import { LocalPlayer } from '../entities/LocalPlayer';
import { SPAWN_TILE, TILE_SIZE } from '../constants';
import { eventBus } from '@/lib/eventBus';

// Inside create():
defineAnimations(this);

const profile = this.game.registry.get('profile');
this.localPlayer = new LocalPlayer(
  this,
  SPAWN_TILE.x,
  SPAWN_TILE.y,
  profile.display_name,
  profile.avatar_color
);

// Store references for collision checking
this.collisionLayer = collisionLayer;
this.zonesLayer = map.getObjectLayer('zones');

// Keyboard input
this.cursors = this.input.createCursorKeys();

// Add update loop
```

```typescript
// In update(time, delta):
update(time: number, delta: number) {
  if (!this.localPlayer || this.localPlayer.isMoving) {
    this.localPlayer?.update(delta);
    return;
  }

  const { left, right, up, down } = this.cursors;
  let dx = 0, dy = 0;

  if (left.isDown)  { dx = -1; this.localPlayer.facing = 'left';  }
  if (right.isDown) { dx =  1; this.localPlayer.facing = 'right'; }
  if (up.isDown)    { dy = -1; this.localPlayer.facing = 'up';    }
  if (down.isDown)  { dy =  1; this.localPlayer.facing = 'down';  }

  if (dx !== 0 || dy !== 0) {
    const newTX = this.localPlayer.tileX + dx;
    const newTY = this.localPlayer.tileY + dy;

    if (this.isTileWalkable(newTX, newTY)) {
      this.localPlayer.sprite.play(`walk_${this.localPlayer.facing}`, true);
      this.localPlayer.moveTo(newTX, newTY);
      this.checkZone(newTX, newTY);
      // Emit position for Phase 5
      eventBus.emit('player:moved', {
        x: newTX, y: newTY,
        room: this.localPlayer.currentRoom,
        animState: `walk_${this.localPlayer.facing}` as any,
        facing: this.localPlayer.facing,
      });
    } else {
      this.localPlayer.setIdle();
    }
  } else {
    this.localPlayer.setIdle();
  }

  this.localPlayer.update(delta);
}

isTileWalkable(tx: number, ty: number): boolean {
  const tile = this.collisionLayer.getTileAt(tx, ty);
  if (!tile) return true;
  return !tile.properties?.collides;
}

checkZone(tx: number, ty: number) {
  // Check all zone objects to find which one the player is in
  const worldX = tx * TILE_SIZE + TILE_SIZE / 2;
  const worldY = ty * TILE_SIZE + TILE_SIZE / 2;
  
  const zone = this.zonesLayer?.objects.find(obj => {
    return worldX >= obj.x! &&
           worldX <= obj.x! + obj.width! &&
           worldY >= obj.y! &&
           worldY <= obj.y! + obj.height!;
  });

  const newRoom = (zone?.name ?? 'lobby') as RoomSlug;
  if (newRoom !== this.localPlayer.currentRoom) {
    this.localPlayer.currentRoom = newRoom;
    eventBus.emit('hud:room_changed', { room: newRoom });
    if (newRoom === 'conference') eventBus.emit('conference:entered');
    if (newRoom === 'exit_zone') eventBus.emit('player:left_office');
  }
}
```

**Checkpoint:** Your avatar spawns in the lobby. Arrow keys move it one tile at a time. It bumps into walls and can't pass through. Camera follows smoothly. Walk animations play. Standing still returns to idle animation.

---

**Phase 4 Complete ✓**  
Git commit: `git add . && git commit -m "feat: phase 4 — avatar movement system"`

---

## Phase 5 — Real-time Multiplayer Presence

**Goal:** Two browser windows show both avatars moving in real time.  
**Time estimate:** 3–4 days

---

### Step 5.1 — Create the office channel hook

Create `hooks/useOfficeChannel.ts`:

```typescript
'use client';
import { useEffect, useRef } from 'react';
import { RealtimeChannel } from '@supabase/supabase-js';
import { supabase } from '@/lib/supabase/client';
import { Profile, PresencePayload, RoomSlug } from '@/types/office';
import { eventBus } from '@/lib/eventBus';
import { SPAWN_TILE } from '@/game/constants';

export function useOfficeChannel(profile: Profile | null) {
  const channelRef = useRef<RealtimeChannel | null>(null);

  useEffect(() => {
    if (!profile) return;

    const channel = supabase.channel('office', {
      config: { presence: { key: profile.id } },
    });

    const buildPayload = (
      x: number, y: number, room: RoomSlug, animState: string, facing: string
    ): PresencePayload => ({
      userId: profile.id,
      displayName: profile.display_name,
      avatarColor: profile.avatar_color,
      x, y, room,
      animState: animState as any,
      facing: facing as any,
    });

    channel
      .on('presence', { event: 'sync' }, () => {
        const state = channel.presenceState<PresencePayload>();
        eventBus.emit('remote:sync', { presences: state as any });
      })
      .on('presence', { event: 'join' }, ({ newPresences }) => {
        newPresences.forEach(p => eventBus.emit('remote:join', { presence: p as any }));
      })
      .on('presence', { event: 'leave' }, ({ leftPresences }) => {
        leftPresences.forEach(p => eventBus.emit('remote:leave', { userId: (p as any).userId }));
      })
      .on('broadcast', { event: 'meeting_link_set' }, ({ payload }) => {
        eventBus.emit('meeting:set', { url: payload.url, label: payload.label });
      })
      .on('broadcast', { event: 'meeting_link_cleared' }, () => {
        eventBus.emit('meeting:cleared');
      })
      .subscribe(async (status) => {
        if (status === 'SUBSCRIBED') {
          await channel.track(buildPayload(
            SPAWN_TILE.x, SPAWN_TILE.y, 'lobby', 'idle_down', 'down'
          ));
        }
      });

    // Listen for local player moves and forward to Supabase
    const onMoved = ({ x, y, room, animState, facing }: any) => {
      channel.track(buildPayload(x, y, room, animState, facing));
    };
    eventBus.on('player:moved', onMoved);

    channelRef.current = channel;

    return () => {
      eventBus.off('player:moved', onMoved);
      channel.untrack();
      channel.unsubscribe();
    };
  }, [profile?.id]);

  return channelRef;
}
```

---

### Step 5.2 — Create the RemotePlayer class

Create `game/entities/RemotePlayer.ts`:

```typescript
import Phaser from 'phaser';
import { PresencePayload } from '@/types/office';
import { TILE_SIZE, MOVE_DURATION_MS } from '../constants';

export class RemotePlayer {
  userId: string;
  sprite: Phaser.GameObjects.Sprite;
  nameplate: Phaser.GameObjects.Text;

  constructor(scene: Phaser.Scene, payload: PresencePayload) {
    this.userId = payload.userId;
    const wx = payload.x * TILE_SIZE + TILE_SIZE / 2;
    const wy = payload.y * TILE_SIZE + TILE_SIZE / 2;

    this.sprite = scene.add.sprite(wx, wy, 'avatar');
    this.sprite.setTint(parseInt(payload.avatarColor.replace('#', ''), 16));
    this.sprite.play('idle_down');
    this.sprite.setDepth(wy);

    this.nameplate = scene.add.text(wx, wy - 28, payload.displayName, {
      fontSize: '9px',
      color: '#ffffff',
      backgroundColor: '#00000099',
      padding: { x: 4, y: 2 },
    }).setOrigin(0.5).setDepth(wy + 200);
  }

  update(payload: PresencePayload) {
    const wx = payload.x * TILE_SIZE + TILE_SIZE / 2;
    const wy = payload.y * TILE_SIZE + TILE_SIZE / 2;

    const scene = this.sprite.scene;
    scene.tweens.add({
      targets: this.sprite,
      x: wx, y: wy,
      duration: MOVE_DURATION_MS,
      ease: 'Linear',
      onUpdate: () => {
        this.nameplate.setPosition(this.sprite.x, this.sprite.y - 28);
        this.sprite.setDepth(this.sprite.y);
        this.nameplate.setDepth(this.sprite.y + 200);
      },
    });

    if (payload.animState) {
      this.sprite.play(payload.animState, true);
    }
  }

  destroy() {
    this.sprite.destroy();
    this.nameplate.destroy();
  }
}
```

---

### Step 5.3 — Create the RemotePlayerManager

Create `game/managers/RemotePlayerManager.ts`:

```typescript
import Phaser from 'phaser';
import { PresencePayload } from '@/types/office';
import { RemotePlayer } from '../entities/RemotePlayer';

export class RemotePlayerManager {
  private scene: Phaser.Scene;
  private players = new Map<string, RemotePlayer>();
  private localUserId: string;

  constructor(scene: Phaser.Scene, localUserId: string) {
    this.scene = scene;
    this.localUserId = localUserId;
  }

  sync(presences: Record<string, PresencePayload[]>) {
    const activeIds = new Set<string>();

    Object.entries(presences).forEach(([userId, payloads]) => {
      if (userId === this.localUserId) return;
      const payload = payloads[0];
      if (!payload) return;
      activeIds.add(userId);

      if (this.players.has(userId)) {
        this.players.get(userId)!.update(payload);
      } else {
        this.players.set(userId, new RemotePlayer(this.scene, payload));
      }
    });

    this.players.forEach((player, userId) => {
      if (!activeIds.has(userId)) {
        player.destroy();
        this.players.delete(userId);
      }
    });
  }

  remove(userId: string) {
    this.players.get(userId)?.destroy();
    this.players.delete(userId);
  }
}
```

---

### Step 5.4 — Wire RemotePlayerManager into OfficeScene

In `OfficeScene.create()` add:

```typescript
const profile = this.game.registry.get('profile');
this.remotePlayerManager = new RemotePlayerManager(this, profile.id);

eventBus.on('remote:sync', ({ presences }) => {
  this.remotePlayerManager.sync(presences);
});
eventBus.on('remote:leave', ({ userId }) => {
  this.remotePlayerManager.remove(userId);
});
```

---

### Step 5.5 — Wire the channel hook into the office page

Update `app/office/page.tsx` to include the channel:

```typescript
import { useOfficeChannel } from '@/hooks/useOfficeChannel';

// Inside the component:
const { profile } = useProfile();
useOfficeChannel(profile);  // add this line
```

**Checkpoint:** Open two browser tabs, log in as two different team members. Moving in tab 1 causes the avatar to move in tab 2 within < 300ms. Both avatars are correctly colored and named. Closing one tab removes that avatar from the other tab within a few seconds.

---

**Phase 5 Complete ✓**  
Git commit: `git add . && git commit -m "feat: phase 5 — realtime multiplayer presence"`

---

## Phase 6 — Room Detection & Zone Logic

**Goal:** The game correctly tracks which room each player is in and fires the right events.  
**Time estimate:** 1 day

This is mostly already wired in Phase 4 (`checkZone()`). Phase 6 is about verifying and hardening it.

### Step 6.1 — Test all zone transitions

Walk your avatar into each room and verify:
- [ ] Lobby zone triggers correctly
- [ ] Each office zone triggers with correct `roomSlug`
- [ ] Lounge triggers correctly
- [ ] Conference room triggers correctly
- [ ] Exit zone triggers `player:left_office` event

### Step 6.2 — Handle the exit zone

Listen for `player:left_office` in the office page:

```typescript
useEffect(() => {
  const handler = async () => {
    // Update session end time
    // Untrack from presence (channel hook handles this on unmount)
    await supabase.auth.signOut();
    router.push('/login');
  };
  eventBus.on('player:left_office', handler);
  return () => eventBus.off('player:left_office', handler);
}, []);
```

**Checkpoint:** Walking to the exit door zone logs the player out and redirects to login.

---

**Phase 6 Complete ✓**  
Git commit: `git add . && git commit -m "feat: phase 6 — room detection and zone logic"`

---

## Phase 7 — Conference Room & Meeting Links

**Goal:** Coordinator sets a Meet link. Players entering the conference room get a join popup.  
**Time estimate:** 2 days

### Step 7.1 — Build the MeetingControls component

Create `components/hud/MeetingControls.tsx`:
- Button: "Start Meeting" → opens a modal
- Modal has: Meeting label input (optional) + Google Meet URL input + Submit
- On submit: insert into `conference_links` table + broadcast `meeting_link_set` via channel

Use the channel ref from `useOfficeChannel` — expose it via a context or React ref passed down.

### Step 7.2 — Build the conference room visual indicator

In `OfficeScene`, when `meeting:set` event fires:
- Create a green pulsing rectangle Phaser object over the projector screen tiles
- Tween its alpha 0.4 → 0.9 → 0.4 on repeat

When `meeting:cleared` fires:
- Tween alpha to 0 then destroy

### Step 7.3 — Build the MeetingPopup component

Create `components/hud/MeetingPopup.tsx`:
- Listen for `conference:entered` via eventBus
- On event: fetch active link from `conference_links` table
- If link exists: show overlay popup with meeting label and "Join Meeting" button
- "Join Meeting" → `window.open(url, '_blank')` → dismiss popup
- Auto-dismiss after 12 seconds if no action

### Step 7.4 — Build "End Meeting" flow

- Show "End Meeting" button in HUD when a meeting is active (track this state in React)
- On click: `UPDATE conference_links SET is_active = false` + broadcast `meeting_link_cleared`

**Checkpoint:** Set a Meet link → conference room glows green → walk avatar into conference room → popup appears → clicking Join Meeting opens the URL in a new tab. End Meeting clears everything.

---

**Phase 7 Complete ✓**  
Git commit: `git add . && git commit -m "feat: phase 7 — conference room and meeting links"`

---

## Phase 8 — UI Shell & HUD

**Goal:** A complete, polished HUD overlay over the Phaser canvas.  
**Time estimate:** 2–3 days

### Step 8.1 — HUD root layout

Create `components/hud/HUD.tsx` as the root overlay component. Position all children absolutely:

```typescript
export default function HUD() {
  return (
    <div className="absolute inset-0 pointer-events-none z-10">
      <TopBar />
      <RoomLabel />
      <WhoIsHere />
      <LeaveButton />
      <SystemToast />
      <MeetingPopup />
      <MeetingControls />
    </div>
  );
}
```

### Step 8.2 — Build each HUD component

Build these in order (simplest first):

1. **RoomLabel** — small pill at bottom center showing current room name
   - Listen to `hud:room_changed` event via eventBus
   - Format room slugs as readable labels: `office_deshad` → "Deshad's Office", `conference` → "Conference Room"

2. **SystemToast** — notification bar at bottom center
   - Listen to `meeting:set` and `meeting:cleared` events
   - Show for 4 seconds then fade out
   - Queue multiple toasts if they fire rapidly

3. **WhoIsHere panel** — bottom left, collapsible
   - Subscribes to `remote:sync` events
   - Shows all 7 team members, colored dot (online/offline), room name
   - Offline members shown in grey

4. **TopBar** — top bar across the full width
   - Left: "🏢 Freecords Office" wordmark
   - Center: meeting active indicator (hidden when no meeting)
   - Right: "Start Meeting" button

5. **LeaveButton** — bottom right
   - "Leave Office" button
   - On click: trigger walk-to-door sequence then sign out

### Step 8.3 — Style guidelines for HUD

- Use Tailwind dark glass style: `bg-black/60 backdrop-blur-sm rounded-xl border border-white/10`
- Keep all HUD elements small — the canvas is the main stage
- Use the same avatar colors as dots in WhoIsHere panel for visual consistency
- Keep font size small (11–13px) — these are ambient UI elements, not primary content

**Checkpoint:** HUD renders cleanly on top of the canvas without blocking keyboard input to Phaser. All 7 members appear in WhoIsHere (some offline). Room label updates as you walk between rooms.

---

**Phase 8 Complete ✓**  
Git commit: `git add . && git commit -m "feat: phase 8 — HUD overlay and UI shell"`

---

## Phase 9 — Polish, Animations & Sounds

**Goal:** The office feels alive. This is the "fun" phase.  
**Time estimate:** 3–4 days

### Step 9.1 — Download free audio assets

All CC0 from https://freesound.org or https://opengameart.org:

- [ ] Footstep on wood (short single step sound)
- [ ] Footstep on carpet (softer)
- [ ] Door open/close
- [ ] Soft notification chime
- [ ] Office ambience loop (keyboard typing, distant sounds)
- [ ] Lounge ambience loop (soft background music or quieter ambience)

Place in `public/assets/audio/`

### Step 9.2 — Add ambient map animations

In `OfficeScene.create()`, add looping Phaser tweens for:
- [ ] Monitor screen glow — create a blue rectangle over each desk monitor tile, tween alpha 0.3 → 0.7 → 0.3 on repeat, random offset per desk so they don't all pulse together
- [ ] Plant sway — if your tileset has a 2-frame plant animation, add it. If not, a subtle scale tween (0.98 → 1.02) works
- [ ] Ceiling fan in lounge — if your tileset has a fan sprite, animate its rotation

### Step 9.3 — Add footstep sounds

In `OfficeScene.update()`, play a footstep sound every 2 tile moves:

```typescript
if (this.stepCount % 2 === 0) {
  const sound = this.localPlayer.currentRoom === 'lounge' || this.localPlayer.currentRoom.startsWith('office_')
    ? 'footstep_carpet'
    : 'footstep_wood';
  this.sound.play(sound, { volume: 0.3 });
}
this.stepCount++;
```

### Step 9.4 — Add wave gesture

In `OfficeScene`, listen for the `Space` key:

```typescript
this.input.keyboard?.on('keydown-SPACE', () => {
  if (this.localPlayer.isMoving) return;
  this.localPlayer.sprite.play('wave');
  // Emit a broadcast so nearby players see your wave too
});
```

### Step 9.5 — Add door open/close animation

At the entrance zone boundary, play a door sound effect when the player crosses it (entering or leaving lobby via the main door tile).

### Step 9.6 — Sound toggle in HUD

Add a 🔊/🔇 toggle button to the top bar. Store preference in `localStorage`. On mount, apply the stored preference. When muted: `this.sound.mute = true` via eventBus to Phaser.

**Checkpoint:** The office feels alive. Footsteps play. Moving between rooms you hear the room transition. The lounge feels different from the offices. Waving at a teammate is fun.

---

**Phase 9 Complete ✓**  
Git commit: `git add . && git commit -m "feat: phase 9 — polish, animations and sounds"`

---

## Phase 10 — Timezone Overlays & Day/Night

**Goal:** Each team member's office room reflects their current local time.  
**Time estimate:** 2–3 days

### Step 10.1 — Create timezone utility

Create `lib/timezone.ts`:

```typescript
export type TimeOfDay = 'deep_night' | 'early_morning' | 'work_hours' | 'evening' | 'night';

export function getLocalHour(timezone: string): number {
  const parts = new Intl.DateTimeFormat('en-US', {
    timeZone: timezone,
    hour: 'numeric',
    hour12: false,
  }).formatToParts(new Date());
  return parseInt(parts.find(p => p.type === 'hour')!.value);
}

export function getLocalTimeLabel(timezone: string): string {
  return new Intl.DateTimeFormat('en-US', {
    timeZone: timezone,
    hour: '2-digit',
    minute: '2-digit',
    hour12: false,
  }).format(new Date());
}

export function getTimeOfDay(hour: number): TimeOfDay {
  if (hour >= 0  && hour < 5)  return 'deep_night';
  if (hour >= 5  && hour < 9)  return 'early_morning';
  if (hour >= 9  && hour < 18) return 'work_hours';
  if (hour >= 18 && hour < 21) return 'evening';
  return 'night';
}

export const TIME_OF_DAY_CONFIG: Record<TimeOfDay, {
  overlayColor: number;
  overlayAlpha: number;
  label: string;
  icon: string;
}> = {
  work_hours:    { overlayColor: 0x000000, overlayAlpha: 0,    label: 'Working hours', icon: '☀️' },
  evening:       { overlayColor: 0xFF8C00, overlayAlpha: 0.08, label: 'Evening',        icon: '🌆' },
  night:         { overlayColor: 0x0a0a3a, overlayAlpha: 0.25, label: 'Nighttime',      icon: '🌙' },
  early_morning: { overlayColor: 0x2d1b69, overlayAlpha: 0.18, label: 'Early morning',  icon: '🌅' },
  deep_night:    { overlayColor: 0x050510, overlayAlpha: 0.45, label: 'Sleeping',        icon: '😴' },
};
```

### Step 10.2 — Add timezone overlay rectangles in OfficeScene

For each team member's office, define the tile bounds of their room. In `OfficeScene.create()`:

```typescript
// Define each office room's pixel bounds
// These coordinates come from your Tiled map — check the zones layer object positions
this.officeOverlays = new Map();
const officeRooms = [
  { slug: 'office_deshad',   x: 0,  y: 0,   w: 320, h: 256 }, // update to match your map
  { slug: 'office_nikola',   x: 320, y: 0,  w: 320, h: 256 },
  // ... all 7
];

officeRooms.forEach(({ slug, x, y, w, h }) => {
  const rect = this.add.rectangle(x + w/2, y + h/2, w, h, 0x000000, 0);
  rect.setDepth(50); // above floor, below furniture_above
  this.officeOverlays.set(slug, rect);
});
```

### Step 10.3 — Update overlays every 60 seconds

Create `hooks/useTimezoneOverlays.ts`:

```typescript
export function useTimezoneOverlays(profiles: Profile[]) {
  useEffect(() => {
    const update = () => {
      profiles.forEach(profile => {
        const hour = getLocalHour(profile.timezone);
        const tod = getTimeOfDay(hour);
        const config = TIME_OF_DAY_CONFIG[tod];
        const label = getLocalTimeLabel(profile.timezone);
        
        // Emit to Phaser
        eventBus.emit('timezone:update', {
          roomSlug: profile.room_slug,
          overlayColor: config.overlayColor,
          overlayAlpha: config.overlayAlpha,
        });
        
        // Update HUD nameplates
        eventBus.emit('timezone:label', {
          userId: profile.id,
          timeLabel: label,
          statusLabel: config.label,
          icon: config.icon,
        });
      });
    };

    update(); // run immediately
    const interval = setInterval(update, 60000); // then every 60 seconds
    return () => clearInterval(interval);
  }, [profiles]);
}
```

### Step 10.4 — Add time labels above office doors

In Phaser, add a small Text object above each office door nameplate showing:
- The team member's local time (e.g. `02:30`)
- The status icon (🌙)

Update these every time `timezone:label` fires via eventBus.

**Checkpoint:** Open the office. Each team member's room has a visible tint that reflects their local time. Rooms of sleeping teammates are noticeably darker. The time display above each door is correct.

---

**Phase 10 Complete ✓**  
Git commit: `git add . && git commit -m "feat: phase 10 — timezone overlays and day/night"`

---

## Phase 11 — Seasonality System

**Goal:** Each room subtly reflects the current season for that team member's location.  
**Time estimate:** 1 day

### Step 11.1 — Create season utility

Add to `lib/timezone.ts`:

```typescript
export type Season = 'spring' | 'summer' | 'autumn' | 'winter';

export function getSeason(hemisphere: 'north' | 'south'): Season {
  const month = new Date().getMonth();
  const northSeasons: Season[] = [
    'winter','winter','spring','spring','spring',
    'summer','summer','summer','autumn','autumn','autumn','winter'
  ];
  const season = northSeasons[month];
  if (hemisphere === 'south') {
    const flip: Record<Season, Season> = {
      winter: 'summer', summer: 'winter',
      spring: 'autumn', autumn: 'spring',
    };
    return flip[season];
  }
  return season;
}

export const SEASON_CONFIG: Record<Season, { emoji: string; label: string; windowTint: number }> = {
  spring: { emoji: '🌸', label: 'Spring', windowTint: 0x90EE90 },
  summer: { emoji: '☀️', label: 'Summer', windowTint: 0x87CEEB },
  autumn: { emoji: '🍂', label: 'Autumn', windowTint: 0xFFA500 },
  winter: { emoji: '❄️', label: 'Winter', windowTint: 0xADD8E6 },
};
```

### Step 11.2 — Add seasonal emoji to office door labels

Each office door nameplate gets an additional line:
```
[Deshad]   ← display name
🌸 Spring  ← seasonal emoji + label (optional, can be just emoji)
```

This is a Phaser Text object added below the nameplate. It's set once on scene create (seasons don't change mid-session).

**Checkpoint:** Each office door shows the correct season emoji for that team member's hemisphere and the current month.

---

**Phase 11 Complete ✓**  
Git commit: `git add . && git commit -m "feat: phase 11 — seasonality system"`

---

## Final Deployment Checklist

Before calling this production-ready:

- [ ] Test with all 7 team members simultaneously (coordinate a team test session)
- [ ] Test on Chrome, Firefox, Safari (macOS and Windows)
- [ ] Verify conference room flow end-to-end with a real Google Meet link
- [ ] Verify that closing the browser tab removes the avatar for all other users within 30 seconds
- [ ] Verify timezone overlays are correct for each team member's actual timezone
- [ ] Verify season display is correct for each member's hemisphere
- [ ] Set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` in Vercel production environment (not just local)
- [ ] Update Supabase Auth → Site URL to the production Vercel URL
- [ ] Distribute final credentials to all 7 team members
- [ ] (Optional) Set up a custom domain in Vercel if decided

---

## Troubleshooting Reference

| Problem | Likely cause | Fix |
|---|---|---|
| Map renders with wrong/missing tiles | Tileset name mismatch between Tiled and `addTilesetImage()` | Check exact string in Tiled tileset properties vs code |
| Avatar can walk through walls | Collision layer not painted or property name wrong | Verify `collides: true` property on tileset tile in Tiled |
| Remote avatars don't appear | Supabase Realtime not enabled or channel name mismatch | Check Supabase dashboard → Realtime, confirm channel name is `'office'` |
| Zone detection not firing | Object layer name wrong in Tiled | Verify layer name is exactly `zones`, check `getObjectLayer('zones')` |
| Meet link popup doesn't appear | `is_active` filter not matching or RLS blocking the read | Check `conference_links` table in Supabase, verify RLS policy allows authenticated reads |
| Login redirects to office but profile is null | Profile row missing for that user | Check `profiles` table — confirm UUID matches `auth.users` UUID |
| Arrow keys scroll the browser page | Browser default scroll behavior | In Phaser input setup: `this.input.keyboard?.disableGlobalCapture()` is off — Phaser handles this automatically with `createCursorKeys()` |
| Phaser causes SSR error in Next.js | Phaser is DOM-only | Confirm `dynamic(() => ..., { ssr: false })` wrapper is in place |

---

*This document tracks the complete build execution path. Update checkboxes as steps are completed. Each phase checkpoint must pass before proceeding.*