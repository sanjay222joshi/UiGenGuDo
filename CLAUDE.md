# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

UIGenGuDo is an AI-powered React component generator. Users describe components in natural language via a chat interface, Claude generates React code using tool calls, and the result renders live in a sandboxed iframe preview. All files live in an in-memory virtual file system—nothing is written to disk.

## Commands

```bash
npm run setup          # Install deps + generate Prisma client + run migrations
npm run dev            # Start dev server (Next.js + Turbopack)
npm run dev:daemon     # Start dev server in background, logs to logs.txt
npm run build          # Production build
npm run lint           # ESLint
npm run test           # Vitest (all tests)
npx vitest run <path>  # Run a single test file
npm run db:reset       # Reset SQLite database
```

Note: dev/build/start commands use `NODE_OPTIONS='--require ./node-compat.cjs'` to patch Node 25+ Web Storage SSR issues (removes `localStorage`/`sessionStorage` globals on the server).

## Architecture

### Data Flow

1. **Chat input** → `ChatProvider` (wraps `useChat` from `@ai-sdk/react`) → POST `/api/chat`
2. **API route** (`src/app/api/chat/route.ts`) reconstructs a `VirtualFileSystem` from serialized file data sent with each request, attaches the generation system prompt, and calls `streamText` with Claude
3. **AI tools** (`str_replace_editor`, `file_manager`) modify the server-side VFS instance; tool results stream back to the client
4. **Client-side tool handling** → `FileSystemProvider.handleToolCall` applies the same mutations to the client-side VFS, triggering UI refresh via `refreshTrigger` counter
5. **Preview** → `PreviewFrame` reads all files from the VFS, compiles JSX→JS via Babel standalone, injects into a sandboxed iframe with an import map

The VFS is serialized on every chat request (client→server) and on project save (server→DB). It uses `Map<string, FileNode>` internally but serializes to plain objects (stripping `children` Maps from directories).

### Key Abstractions

- **VirtualFileSystem** (`src/lib/file-system.ts`): In-memory file tree with CRUD, rename, serialize/deserialize. Also has text-editor commands (`viewFile`, `replaceInFile`, `insertInFile`) used by AI tools.
- **FileSystemProvider** (`src/lib/contexts/file-system-context.tsx`): React context that wraps VFS, manages selected file state, and dispatches AI tool calls to the VFS.
- **ChatProvider** (`src/lib/contexts/chat-context.tsx`): Wraps Vercel AI SDK's `useChat`, sends serialized VFS with each request, delegates tool calls to `FileSystemProvider`.
- **MockLanguageModel** (`src/lib/provider.ts`): Drop-in `LanguageModelV1` implementation used when `ANTHROPIC_API_KEY` is not set. Returns canned component code for local development.

### AI Tool Schema

Two tools are exposed to the model:
- `str_replace_editor` — commands: `create` (new file), `view`, `str_replace` (find/replace), `insert` (at line number)
- `file_manager` — commands: `rename`, `delete`

Tool definitions are in `src/lib/tools/`.

### Layout

The UI is a 3-panel layout (`src/app/main-content.tsx`):
- **Left (35%)**: Chat interface
- **Right (65%)**: Tabbed Preview / Code view. Code view splits into file tree (30%) + Monaco editor (70%)

All panels use `react-resizable-panels`.

### Auth & Persistence

- JWT-based auth (`jose` library) with HTTP-only cookies, 7-day expiry
- Prisma + SQLite. Models: `User` (email/password) and `Project` (name, messages JSON, data JSON, optional userId)
- Middleware protects `/api/projects` and `/api/filesystem` routes
- Anonymous users can use the app without auth; project saving requires sign-in
- Dynamic route `src/app/[projectId]/` loads saved projects for authenticated users

### Preview Compilation

Generated JSX files are compiled client-side using `@babel/standalone`. The preview iframe receives an import map that resolves `react`, `react-dom`, and `@/` aliases. CSS is injected directly into the iframe.

## Environment

- `ANTHROPIC_API_KEY` — optional; without it the app uses `MockLanguageModel`
- The AI model is configured in `src/lib/provider.ts` (currently `claude-haiku-4-5`)
- Path alias `@/*` maps to `./src/*`
- UI components in `src/components/ui/` are shadcn/ui (Radix + CVA + Tailwind)
