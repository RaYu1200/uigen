# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# First-time setup (install deps + generate Prisma client + run DB migrations)
npm run setup

# Development server (http://localhost:3000)
npm run dev

# Production build
npm run build

# Run all tests
npm test

# Run a single test file
npx vitest run src/lib/__tests__/file-system.test.ts

# Reset database
npm run db:reset

# Regenerate Prisma client after schema changes
npx prisma generate

# Create a new migration after schema changes
npx prisma migrate dev
```

## Architecture

### Request / Data Flow

1. User types in **ChatInterface** → submitted via `useAIChat` hook (Vercel AI SDK) to `POST /api/chat`
2. The chat route reconstructs the `VirtualFileSystem` from serialized state sent in the request body, then calls `streamText` with two tools: `str_replace_editor` and `file_manager`
3. The AI emits tool calls as it streams; the client-side `onToolCall` handler in `ChatProvider` intercepts them and applies mutations to the in-memory `VirtualFileSystem` via `FileSystemContext`
4. Incrementing `refreshTrigger` in `FileSystemContext` causes `PreviewFrame` to re-render: it calls `createImportMap` which Babel-transforms all JSX/TSX files into blob URLs, then writes an `srcdoc` to the iframe

### Key Architectural Decisions

**In-memory virtual file system** (`src/lib/file-system.ts`): All generated code lives in a `VirtualFileSystem` instance — a `Map<string, FileNode>` — never on disk. The client sends the full serialized FS with every chat request so the server can reconstruct it for tool execution. Persistence to SQLite only happens in `onFinish` when a `projectId` is present and the user is authenticated.

**Client-side JSX compilation** (`src/lib/transform/jsx-transformer.ts`): `@babel/standalone` transforms JSX/TSX in the browser. Transformed modules become blob URLs assembled into an import map injected into the preview iframe's `srcdoc`. Third-party imports (not starting with `.`, `/`, or `@/`) are proxied through `https://esm.sh/`. Missing local imports get placeholder stub modules so the preview doesn't crash.

**Dual-mode AI provider** (`src/lib/provider.ts`): If `ANTHROPIC_API_KEY` is unset, a `MockLanguageModel` is used that streams pre-baked component code through the same tool-call interface — no real LLM needed for development. The mock runs a 4-step sequence (create App.jsx → create component → enhance → summarize).

**Tool call duplication**: Tool calls are processed twice — once server-side inside `buildStrReplaceTool`/`buildFileManagerTool` (for the `onFinish` save), and again client-side in `FileSystemContext.handleToolCall` (to update the live preview). Both operate on separate `VirtualFileSystem` instances that start from the same serialized state.

**Anonymous vs. authenticated users**: Anonymous users can generate freely; work is tracked in `sessionStorage` via `anon-work-tracker.ts`. Authenticated users get project persistence via Prisma. The `[projectId]` route redirects unauthenticated visitors to `/`.

### Context Providers

Both providers wrap the entire UI in `main-content.tsx`:

- **`FileSystemProvider`** — owns the `VirtualFileSystem` instance, `selectedFile`, and `refreshTrigger`. Exposes `handleToolCall` which applies tool call args to the FS.
- **`ChatProvider`** — owns the `useAIChat` hook. Passes `fileSystem.serialize()` in the request body on every submit. Calls `FileSystemProvider.handleToolCall` on each incoming tool call during streaming.

### Database Schema

SQLite via Prisma (`prisma/schema.prisma`). Two models:
- `User` — email + bcrypt-hashed password
- `Project` — `messages` (JSON string of chat history) and `data` (JSON string of serialized `VirtualFileSystem` nodes); `userId` is nullable for future anonymous project support

Prisma client is generated to `src/generated/prisma/` (not the default location).

### Auth

JWT sessions via `jose`, stored as an `httpOnly` cookie (`auth-token`). `JWT_SECRET` env var — falls back to `"development-secret-key"` if unset. Session helpers live in `src/lib/auth.ts` (server-only). Middleware only protects `/api/projects` and `/api/filesystem`; `/api/chat` is intentionally public to support anonymous generation.

### System Prompt Constraints

The generation prompt (`src/lib/prompts/generation.tsx`) enforces:
- Every project must have `/App.jsx` as the entry point with a default export
- Local imports must use the `@/` alias (e.g. `@/components/Button`)
- Style with Tailwind CSS only — no hardcoded styles
- No HTML files

The preview entry-point discovery order is: `/App.jsx` → `/App.tsx` → `/index.jsx` → `/index.tsx` → `/src/App.jsx` → `/src/App.tsx` → first `.jsx`/`.tsx` found.

## Environment Variables

| Variable | Required | Notes |
|---|---|---|
| `ANTHROPIC_API_KEY` | No | Falls back to `MockLanguageModel` if absent |
| `JWT_SECRET` | No | Falls back to `"development-secret-key"` — set in production |
