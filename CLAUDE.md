# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps, generate Prisma client, run migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Build
npm run build

# Lint
npm run lint

# Run all tests
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Run tests matching a pattern
npx vitest run --reporter=verbose file-system

# Reset database
npm run db:reset
```

## Architecture Overview

UIGen is an AI-powered React component generator. Users describe components in a chat; the AI generates code into a virtual file system that is rendered live in an iframe preview.

### Virtual File System

`src/lib/file-system.ts` — The central data structure. `VirtualFileSystem` is an in-memory tree of `FileNode` objects (files and directories). It has no disk I/O. It serializes to `Record<string, FileNode>` for JSON transport and deserializes back. The singleton `fileSystem` export is used server-side; on the client, instances are created per session.

### AI Integration & Tool Loop

`src/app/api/chat/route.ts` — The streaming POST endpoint. It:
1. Reconstructs a `VirtualFileSystem` from the serialized `files` payload sent by the client
2. Calls `streamText` (Vercel AI SDK) with two tools: `str_replace_editor` and `file_manager`
3. The AI uses these tools to create/edit/delete files in the VFS
4. On finish, saves messages + serialized VFS to the `Project` DB record (authenticated users only)

`src/lib/tools/str-replace.ts` and `src/lib/tools/file-manager.ts` — Build the Vercel AI SDK tool definitions, binding them to a `VirtualFileSystem` instance.

**Dual-sided mutation**: The AI mutates the VFS server-side during streaming. Simultaneously, the client intercepts tool call events via `onToolCall` in the chat hook and applies the same operations to the client-side VFS via `handleToolCall` in `FileSystemContext`. This keeps the client preview in sync without waiting for the stream to finish.

### React Contexts

`src/lib/contexts/file-system-context.tsx` — `FileSystemProvider` wraps a `VirtualFileSystem` instance and exposes CRUD operations plus `handleToolCall` (which dispatches AI tool calls to the VFS). `refreshTrigger` is a counter incremented on every mutation, used to trigger preview re-renders.

`src/lib/contexts/chat-context.tsx` — `ChatProvider` wraps Vercel AI SDK's `useChat`. It serializes the current VFS and sends it with every request body so the server can reconstruct file state. Tracks anonymous work via `src/lib/anon-work-tracker.ts` (localStorage).

### Live Preview

`src/components/preview/PreviewFrame.tsx` — Renders an `<iframe>` with `srcdoc`. On every `refreshTrigger`, it calls `createImportMap` + `createPreviewHTML` from `src/lib/transform/jsx-transformer.ts`, which uses `@babel/standalone` to transpile JSX files in the VFS to ES modules at runtime. The entry point defaults to `/App.jsx`.

### AI Provider

`src/lib/provider.ts` — `getLanguageModel()` returns `anthropic("claude-haiku-4-5")` if `ANTHROPIC_API_KEY` is set, otherwise returns `MockLanguageModel` which generates static counter/form/card components. The mock is used for development/demos without an API key.

### Authentication

`src/lib/auth.ts` (server-only) — JWT sessions stored in httpOnly cookies, signed with `JWT_SECRET` (defaults to a dev key). `getSession()` reads from Next.js cookies; `verifySession()` reads from `NextRequest` for middleware use.

`src/middleware.ts` — Protects `/api/projects` and `/api/filesystem` routes.

### Database

Prisma with SQLite (`prisma/dev.db`). Two models:
- `User` — email + bcrypt password
- `Project` — stores serialized `messages` (JSON array) and `data` (serialized VFS as JSON) per user

Prisma client is generated to `src/generated/prisma/` (not the default location).

### UI Components

`src/components/ui/` — shadcn/ui components (Radix UI + Tailwind). `src/components/chat/`, `src/components/editor/`, `src/components/preview/`, `src/components/auth/` are feature-organized.

The main layout uses `react-resizable-panels` to split chat (left) and editor/preview (right), with tabs to switch between Code and Preview modes.
