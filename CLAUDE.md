# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server with Turbopack (localhost:3000)
npm run build        # Build production bundle
npm run lint         # Run ESLint
npm run test         # Run Vitest unit tests
npm run setup        # Install deps + generate Prisma client + run migrations
npm run db:reset     # Reset SQLite database
```

Tests live in `__tests__/` subdirectories alongside the components they test. Run a single test file with `npx vitest run src/components/chat/__tests__/MessageList.test.tsx`.

**Environment:** Copy `.env` and set `ANTHROPIC_API_KEY`. If omitted, the app uses a mock provider that returns static examples (capped at 4 steps instead of 40).

## Architecture

UIGen is a Next.js 15 (App Router) application that generates React components via Claude and displays them in a live iframe preview.

### Core Data Flow

1. User submits a prompt → `POST /api/chat` (`src/app/api/chat/route.ts`)
2. The API route calls Claude (claude-haiku-4-5) via Vercel AI SDK with the current virtual file system serialized as context
3. Claude responds with tool calls — `str_replace_editor` (create/view/edit files) and `file_manager` (rename/delete)
4. Each tool call mutates an in-memory `VirtualFileSystem` (`src/lib/file-system.ts`), which is a `Map<string, string>` of filename → content
5. The updated FS serializes back to the client
6. `PreviewFrame` (`src/components/preview/PreviewFrame.tsx`) detects file changes, runs Babel via `jsx-transformer.ts`, builds a blob-URL import map, and injects the result into a sandboxed `<iframe>`

### Key Modules

| Path | Purpose |
|------|---------|
| `src/lib/file-system.ts` | `VirtualFileSystem` class — in-memory Map with serialize/deserialize |
| `src/lib/transform/jsx-transformer.ts` | Babel standalone transform → import map → preview HTML with error boundary |
| `src/lib/tools/str-replace.ts` | `str_replace_editor` tool — file CRUD for Claude to call |
| `src/lib/tools/file-manager.ts` | `file_manager` tool — rename/delete for Claude to call |
| `src/lib/provider.ts` | Returns Claude Haiku model or mock provider based on env |
| `src/lib/prompts/generation.tsx` | System prompt sent to Claude on every request |
| `src/lib/contexts/chat-context.tsx` | React context for chat messages and streaming state |
| `src/lib/contexts/file-system-context.tsx` | React context wrapping VirtualFileSystem for components |
| `src/app/api/chat/route.ts` | API route — orchestrates Claude call, tool execution, DB persistence |
| `src/actions/index.ts` | Server actions: `signUp`, `signIn`, `signOut`, `getUser` |

### State Management

- **No Redux/Zustand** — state lives in two React Contexts: `ChatContext` and `FileSystemContext`
- Both are provided in `src/app/main-content.tsx` which wraps the split-pane layout
- The virtual FS is the source of truth for file contents; it travels client→server as JSON on each chat request and back again after tool execution

### Authentication & Persistence

- JWT sessions via `jose`, stored in an httpOnly cookie (`src/lib/auth.ts`)
- Passwords hashed with `bcrypt`
- SQLite database via Prisma — `User` and `Project` models (`prisma/schema.prisma`)
- `Project.messages` and `Project.data` are JSON blobs storing full chat history and serialized VirtualFileSystem
- Anonymous mode works without auth — file system state lives only in the browser session

### Preview Rendering

`jsx-transformer.ts` does the heavy lifting for live preview:
1. Detects imports in each file and resolves them to blob URLs or CDN URLs
2. Compiles JSX with Babel standalone (runs in-browser)
3. Generates an import map pointing to these blob URLs
4. Wraps everything in an HTML document with an error boundary and Tailwind CDN
5. Sets this HTML as the `srcdoc` of the sandboxed iframe

### Mock Provider

When `ANTHROPIC_API_KEY` is not set, `src/lib/provider.ts` returns a mock that streams pre-written component examples. The mock caps tool call steps at 4 (vs 40 for Claude). Useful for UI development without API costs.
