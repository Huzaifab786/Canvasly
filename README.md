# Canvasly

Canvasly is a real-time collaborative whiteboard built with Next.js 16, React 19, and TypeScript. Create boards within organizations, draw and design together live, and manage your team — all in one place.

## Features

- Infinite whiteboard canvas built from scratch
- Toolbar with Text, Shapes, Sticky Notes, and Pencil
- Layering, coloring, resizing, and translating layers
- Undo / redo and keyboard shortcuts
- Real-time multiplayer collaboration with live cursors
- Real-time database persistence
- Authentication, organizations, and member invites
- Favoriting boards
- Built with Next.js 16 (App Router) and React 19
- Styled with Tailwind CSS and shadcn/ui

## Tech Stack

- **Framework:** Next.js 16 (App Router, Turbopack)
- **UI:** React 19, Tailwind CSS, shadcn/ui, Radix UI
- **Auth:** Clerk
- **Realtime:** Liveblocks
- **Database:** Convex
- **Language:** TypeScript

## Getting Started

### Prerequisites

- Node.js 18.18 or later
- Accounts for [Clerk](https://clerk.com), [Convex](https://convex.dev), and [Liveblocks](https://liveblocks.io)

### 1. Clone the repository

```shell
git clone https://github.com/Huzaifab786/Canvasly.git
cd Canvasly
```

### 2. Install dependencies

```shell
npm install
```

### 3. Set up environment variables

Create a `.env` file in the project root:

```js
CONVEX_DEPLOYMENT=
NEXT_PUBLIC_CONVEX_URL=
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
LIVEBLOCKS_SECRET_KEY=
```

> In your Clerk dashboard, create a JWT template named `convex` and set the matching issuer domain in `convex/auth.config.js`.

### 4. Start Convex

```shell
npx convex dev
```

### 5. Run the development server

```shell
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Deployment

This app is deployed on [Vercel](https://vercel.com). Remember to add all environment variables in your Vercel project settings, and set the Clerk and Convex production instances accordingly.

## Author

Built by [Huzaifa Baig](https://github.com/Huzaifab786).
