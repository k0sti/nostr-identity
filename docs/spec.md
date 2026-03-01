# Nostr Identity Component — Draft Spec

## Overview

A framework-agnostic web component (`<nostr-identity>`) that handles Nostr login, key generation, profile display, and NWC wallet connection. Built as a Web Component (Custom Element + Shadow DOM) with pure TypeScript, using applesauce + @nostr/tools for all Nostr and cryptographic operations.

## Architecture

```
┌─────────────────────────────────────────┐
│         <nostr-identity>                │
│         Web Component (Shadow DOM)      │
│         Vanilla TypeScript + CSS        │
├─────────────────────────────────────────┤
│         applesauce-core                 │
│         (Nostr protocol, relay mgmt,    │
│          profile queries, NWC)          │
├─────────────────────────────────────────┤
│         @nostr/tools                    │
│         (key gen, ncryptsec, signing)   │
└─────────────────────────────────────────┘
```

**Why Web Component:** Framework-independent. Drop `<nostr-identity>` into any app — React, Svelte, plain HTML — and it works. Shadow DOM isolates styles.

**Why pure TypeScript (no Rust/WASM):** `@nostr/tools` already handles key generation, ncryptsec (NIP-49), event signing — all in pure TS. No build complexity from wasm-pack, smaller bundle, simpler toolchain. nstart-labs itself uses nostr-tools for crypto.

**Why applesauce:** Battle-tested Nostr client library (used by noStrudel). Handles relay connections, event signing, profile metadata (kind 0), NWC protocol. Built on top of @nostr/tools.

## Login Methods

### 1. Email Login
- User enters email
- Backend sends a magic link or OTP
- On verification → key generation flow (if first time) or key retrieval (if returning)
- Keys stored server-side encrypted with user's email-derived key
- Option to email ncryptsec backup to user

### 2. Google Login
- OAuth 2.0 / OpenID Connect
- On first login → key generation flow
- On return → retrieve existing keys from server
- Keys encrypted at rest, user's Google identity = access gate

### 3. Nostr Login (existing users)
Three sub-options:

**a) Web Extension (NIP-07)**
- Detect `window.nostr` 
- Call `window.nostr.getPublicKey()` → logged in
- Signing delegated to extension

**b) Amber (Android)**
- Intent-based: `intent://...#Intent;scheme=nostrsigner;end`
- NIP-55 protocol
- Falls back to clipboard flow

**c) Nostr Connect (NIP-46)**
- Generate connection URI → display as QR code
- Also offer `nostr+connect://` protocol link (for mobile: taps open Amber/other signer apps)
- Bunker-based remote signing

### 4. Generate Keys
- Full key generation wizard based on [nstart-labs](https://github.com/k0sti/nstart-labs)
- Steps:
  1. Generate keypair (Rust/WASM)
  2. Set display name + optional profile image
  3. Backup options:
     - Download ncryptsec file (password-protected)
     - Email ncryptsec to self
     - Copy nsec (with warnings)
     - Create multi-signer bunker (via promenade/FROST)
  4. Optional: follow starter pack (configurable via `?s=npub1...` param)
  5. Optional: set up NWC wallet connection

**Email and Google login both route to this flow on first use.**

## NWC (Nostr Wallet Connect)

- NIP-47 support
- UI to paste or scan `nostr+walletconnect://` URI
- Display wallet balance (if supported by wallet)
- Store NWC connection string in encrypted local storage
- Expose wallet actions via component API (getBalance, payInvoice)

## UI States & Components

### Top-Level Button (collapsed state)
- **Logged out:** Default avatar icon → click opens login panel
- **Logged in:** Circular profile image (from kind 0 metadata) → click opens profile panel

### Login Panel
Modal/dropdown with:
- Email input + "Continue" button
- "Sign in with Google" button
- Divider: "— or use Nostr —"
- "Browser Extension" button (hidden if no `window.nostr`)
- "Amber (Android)" button (hidden on non-Android)
- "Nostr Connect" button → shows QR + protocol link
- "Create Account" button → key generation flow

### Key Generation Flow
Stepped wizard (nstart-labs style):
1. Name + avatar
2. Key created (show npub)
3. Backup method selection
4. Optional follows
5. Done → logged in

### Profile Panel
Opened by clicking profile image when logged in:
- Large profile image
- Display name
- npub (compressed: `npub1xxxx...xxxx`, first 10 + last 4) + copy button
- Email (if available, from login method)
- NIP-05 identifier (if set)
- About/bio
- Lightning address / LNURL
- Website
- NWC wallet status (connected/not)
- Banner image (if set)
- "Edit Profile" button (optional, opens kind 0 editor)
- "Logout" button

### Profile Editor
Accessible from profile panel → "Edit Profile" button:
- Fields: display name, about/bio, profile image URL (+ upload), banner image URL (+ upload), NIP-05, Lightning address (lud16), website
- Publishes updated kind 0 event on save
- For email/Google users: server signs the event
- For extension/Amber/Connect users: delegates signing to their signer
- Image upload: to nostr.build or configurable upload endpoint (NIP-96)

### NWC Wallet Panel
Accessible from profile panel when NWC is connected:
- Connection status (green/red indicator)
- Wallet alias/name
- Balance (sats) if supported by wallet
- "Disconnect" button
- "Reconnect" button (re-paste URI)

## Component API

```html
<!-- Basic usage -->
<nostr-identity 
  relays="wss://relay.damus.io,wss://nos.lol"
  theme="dark"
></nostr-identity>

<!-- With starter follows -->
<nostr-identity
  relays="wss://zooid.atlantislabs.space"
  starter-npubs="npub1..."
  email-api="/api/auth/email"
  google-client-id="xxx.apps.googleusercontent.com"
></nostr-identity>
```

### Attributes
| Attribute | Description |
|---|---|
| `relays` | Comma-separated relay URLs |
| `theme` | `light` / `dark` / `auto` |
| `starter-npubs` | Comma-separated npubs for follow suggestions |
| `email-api` | Endpoint for email auth (magic link/OTP) |
| `google-client-id` | Google OAuth client ID |
| `disable-methods` | Comma-separated: `email,google,extension,amber,connect,generate` |
| `nwc` | `true` to enable NWC setup in onboarding |
| `compact` | Minimal mode (just the avatar button, panels as modals) |

### Events (CustomEvent)
| Event | Detail | When |
|---|---|---|
| `nostr-login` | `{ pubkey, method, profile }` | User logged in |
| `nostr-logout` | `{}` | User logged out |
| `nostr-profile-update` | `{ profile }` | Profile metadata changed |
| `nostr-nwc-connect` | `{ connectionString }` | NWC wallet connected |

### JS API
```js
const el = document.querySelector('nostr-identity');
el.pubkey;        // current pubkey or null
el.profile;       // current kind 0 metadata or null
el.isLoggedIn;    // boolean
el.logout();      // programmatic logout
el.sign(event);   // sign a nostr event (delegates to active signer)
```

## Key Storage

| Login Method | Key Location | Recovery |
|---|---|---|
| Email | Server (encrypted) | Re-auth via email |
| Google | Server (encrypted) | Re-auth via Google |
| Extension | Extension manages | N/A |
| Amber | Amber manages | N/A |
| Nostr Connect | Bunker manages | Bunker reconnect |
| Generated | localStorage (ncryptsec) | Backup file / emailed ncryptsec |

For email/Google: server stores ncryptsec (never plaintext nsec). Decryption key derived from auth session. User can always export ncryptsec and go self-sovereign.

## Email Key Export

- Available from profile panel: "Export keys" button
- Sends ncryptsec (password-protected) to user's email
- Email contains:
  - The ncryptsec string
  - Instructions on how to use it
  - Links to recommended Nostr clients
  - Warning: "Keep this email safe, delete after saving elsewhere"

## Backend Requirements (for email/Google flows)

Minimal backend needed:
- `/api/auth/email` — send magic link, verify, return session
- `/api/auth/google` — verify Google JWT, return session  
- `/api/keys/store` — store encrypted keypair for user
- `/api/keys/retrieve` — return encrypted keypair
- `/api/keys/email-export` — send ncryptsec via email

The component works **without a backend** if only Nostr-native login methods are used (extension, Amber, Connect, generate).

## Tech Stack

- **Component shell:** TypeScript, Web Components (Custom Elements v1 + Shadow DOM)
- **Styling:** CSS in Shadow DOM (themeable via CSS custom properties)
- **Nostr client:** applesauce-core (relay pool, event handling, profile queries)
- **Crypto/keys:** Rust → WASM (via wasm-pack, published as npm package)
- **Key gen flow:** Adapted from nstart-labs
- **Build:** Vite
- **Output:** Single ES module, importable or loadable via `<script>`

## Decisions (resolved)

1. **Server-side key storage required** — email/Google users need the server to sign events on their behalf. Store ncryptsec server-side, decrypt with session-derived key for signing. Users can always export and go self-sovereign.
2. **FROST/multi-signer bunker** — deferred to v2.
3. **Profile editing** — included in v1. In-component kind 0 editor (name, about, picture, banner, nip05, lud16, website).
4. **NWC** — connection setup + simple info panel (balance, connection status). No full tx history.
5. **Offline/PWA** — must be supported. WASM module + cached profile + Service Worker for offline access. Signing works offline (events queued, published on reconnect).

## Deployment

- **Domain:** `login.atlantislabs.space`
- **Root:** Web UI (login component demo + standalone key gen wizard)
- **API:** `login.atlantislabs.space/api/` (auth endpoints, key storage, email sending)
- **Cloudflare tunnel:** route to local service port
- **CORS:** allow embedding from any `*.atlantislabs.space` + configured origins

## nstart-labs Integration

**Approach: Git submodule as standalone service.**

nstart-labs is a full SvelteKit + Node.js app with built-in email sending (nodemailer) and analytics (SQLite). It runs as its own service — not a library.

### Integration Architecture

```
login.atlantislabs.space/
├── /                    ← Identity component demo + docs
├── /api/                ← Backend (auth, key storage, signing)
├── /onboard/            ← nstart-labs (git submodule, SvelteKit app)
│   ├── /send-email      ← Built-in email backup (nodemailer + SMTP)
│   └── /a/*             ← Built-in analytics
```

### Flow

1. User clicks "Create Account" in `<nostr-identity>` web component
2. Component opens `/onboard/` in iframe or popup (nstart-labs)
3. User completes key gen wizard (name → keypair → backup → follows)
4. nstart-labs posts keys back via `window.postMessage` to parent
5. Component receives keypair, stores it, user is logged in

### Submodule Setup

```
nostr-identity/
├── src/                    ← Web component source (vanilla TS)
├── server/                 ← Backend API (auth, key storage)
├── nstart-labs/            ← Git submodule (github.com/k0sti/nstart-labs)
└── deploy/                 ← Docker/systemd configs
```

- `git submodule add https://github.com/k0sti/nstart-labs.git`
- nstart-labs runs as separate process (port 8001), reverse-proxied under `/onboard/`
- Upstream updates: `git submodule update --remote`

### nstart-labs Tweaks Needed

Minimal patches (maintain as fork or upstream PRs):
1. **postMessage on completion** — after wizard finishes, post `{ type: 'nstart-complete', npub, nsec, ncryptsec, profile }` to `window.parent`
2. **Base path config** — set SvelteKit `base: '/onboard'` for subpath deployment
3. **SMTP config** — env vars: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM_NAME`, `VITE_SMTP_FROM_EMAIL`
4. **Optional: hide language selector** — if parent component controls language
5. **Optional: theme passthrough** — accept CSS custom properties from parent for visual consistency

### Why This Works

- nstart-labs stays a clean upstream-trackable submodule
- Key gen wizard is battle-tested, multi-language, already handles email backup
- Web component stays framework-agnostic (no Svelte dependency)
- Analytics come free
- Only ~2-3 small patches needed on nstart-labs side
