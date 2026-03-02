# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Setup (first time)
npm run setup          # Install deps, generate Prisma client, run migrations

# Development
npm run dev            # Start dev server with Turbopack (http://localhost:3000)
npm run dev:daemon     # Start dev server in background, logs to logs.txt

# Build & Production
npm run build
npm run start

# Testing
npm test               # Run all tests with Vitest
npx vitest run src/lib/__tests__/file-system.test.ts  # Run single test file

# Linting
npm run lint

# Database
npx prisma generate    # Regenerate Prisma client after schema changes
npx prisma migrate dev # Create and apply migrations
npm run db:reset       # Reset database (destructive)
```

## Architecture

UIGen is an AI-powered React component generator with live browser preview. Users describe components in a chat interface, and the AI generates React/JSX code that renders in real-time.

### Core Data Flow

1. **Chat Interface** (`src/lib/contexts/chat-context.tsx`) uses Vercel AI SDK's `useChat` hook to stream messages to `/api/chat`
2. **API Route** (`src/app/api/chat/route.ts`) receives messages + virtual file system state, streams responses using Claude with two tools:
   - `str_replace_editor`: Create/edit files (view, create, str_replace, insert commands)
   - `file_manager`: Rename/delete files
3. **FileSystemContext** (`src/lib/contexts/file-system-context.tsx`) handles tool calls to update the virtual file system in browser memory
4. **Preview** (`src/components/preview/PreviewFrame.tsx`) transforms JSX files to ES modules using Babel, creates blob URLs, and renders in sandboxed iframe

### Virtual File System

The `VirtualFileSystem` class (`src/lib/file-system.ts`) is the core abstraction:
- In-memory tree structure (no disk I/O)
- Serialized to JSON when sending to API and saving to database
- Supports path normalization, parent directory auto-creation
- Entry point detection: looks for `/App.jsx`, `/App.tsx`, `/index.jsx`, etc.

### JSX Transformation

`src/lib/transform/jsx-transformer.ts` handles browser-side compilation:
- Transforms JSX/TSX using `@babel/standalone`
- Creates ES module import maps with blob URLs for local files
- Third-party packages loaded from `esm.sh` CDN
- CSS imports extracted and injected as `<style>` tags
- Missing imports get placeholder modules to prevent crashes

### Database Schema (SQLite via Prisma)

- `User`: id, email, password (bcrypt hashed)
- `Project`: id, name, userId?, messages (JSON), data (serialized file system)

### Key Patterns

- Path alias: `@/` maps to project root in both Next.js and the virtual file system
- Projects can be anonymous (no userId) or owned by authenticated users
- Mock provider mode: runs without `ANTHROPIC_API_KEY` using static responses
