# Rereads — Product Specification

## Overview

**Rereads** is a web app for voracious readers who want to track their books and explore them deeply — with full spoilers. Unlike Goodreads, which is shelving and social, Rereads is a personal knowledge base for your reading life. Think of it as Obsidian for books: every entry is enriched with AI-generated, spoiler-complete notes covering plot, characters, themes, and more, designed for people rereading or who simply want to remember everything.

---

## Core Principles

- **Spoilers are a feature.** The entire app assumes the user has read or doesn't mind spoilers. Notes are comprehensive and unguarded.
- **Search is first-class.** You can find anything — a character name, a plot point, a theme — across your entire library.
- **AI does the heavy lifting.** Users shouldn't have to write their own notes. The app generates rich, opinionated book intelligence automatically.
- **Your shelf, your way.** Goodreads integration is optional, not required.

---

## User Stories

### Book Discovery & Addition
- As a reader, I can search for a book by title or author so I can find it quickly.
- As a reader, I can add a book by ISBN so I can be precise about edition.
- As a reader, I can see book metadata (cover, author, description, publication date) pulled from Google Books before adding.
- As a reader, I can add a book to my shelf with one click after finding it.

### AI-Enriched Book Intelligence
- As a reader, when I add a book, the app automatically generates a comprehensive spoiler-filled profile for it.
- As a reader, I can see a character roster with descriptions, arcs, and relationships for any book on my shelf.
- As a reader, I can see a full plot summary including ending and major twists.
- As a reader, I can see key themes, motifs, and authorial intent notes.
- As a reader, I can see a chapter-by-chapter or part-by-part breakdown.
- As a reader, I can see notable quotes.
- As a reader, I can trigger a re-generation of a book's AI profile if I want fresher or more detailed notes.

### Search
- As a reader, I can search across my entire library for a character name and see which books they appear in with context.
- As a reader, I can search for a plot point or concept and find relevant books and sections.
- As a reader, full-text search covers AI-generated notes, not just titles.

### Shelving & Organization
- As a reader, I can create custom shelves (e.g. "Read", "Rereading", "Want to Read", "Abandoned").
- As a reader, I can add reading dates, personal ratings, and short personal notes to any book.
- As a reader, I can filter my library by shelf, genre, author, or year read.

### Goodreads Integration
- As a reader, I can connect my Goodreads account to import my existing shelves and reading history.
- As a reader, I can choose which Goodreads shelves to sync.
- As a reader, books imported from Goodreads automatically queue for AI enrichment.
- As a reader, I can disconnect Goodreads at any time without losing data.

---

## Technical Architecture

### Frontend
- **Framework:** Next.js 15 (App Router)
- **Styling:** Tailwind CSS + shadcn/ui
- **State:** Zustand or React Query for server state
- **Auth:** NextAuth.js (supports Goodreads OAuth)

### Backend
- **API:** Next.js Route Handlers (REST) — or tRPC for type safety
- **Database:** PostgreSQL via Prisma ORM
- **Search:** PostgreSQL full-text search (initial); Typesense or Meilisearch for scale
- **Queue:** BullMQ (Redis-backed) for async AI enrichment jobs

### AI Enrichment Pipeline
- **SDK:** Anthropic Agents SDK (Claude claude-sonnet-4-6 or claude-opus-4-6)
- **Pattern:** Parallel agents — one orchestrator spawns multiple sub-agents to work concurrently on different sections of a book profile
- **Agents:**
  - `CharacterAgent` — builds full character roster with arcs and relationships
  - `PlotAgent` — full plot synopsis, major twists, ending, chapter breakdown
  - `ThemeAgent` — themes, motifs, symbols, authorial context
  - `QuoteAgent` — extracts and contextualises notable quotes
  - `MetadataAgent` — supplements Google Books data (genre tags, comparable titles, awards)
- **Orchestrator:** Collects all agent outputs, merges into a single `BookProfile` record, stores in DB
- **Trigger:** Automatic on book add; manual re-trigger available

### External APIs
- **Google Books API** — book search by title/author, ISBN lookup, cover art, metadata
- **Goodreads API / OAuth** — shelf import, reading history sync (note: Goodreads API is read-only as of 2020; scraping or OAuth-based export may be required)

### Data Model (Core Entities)

```
User
  id, email, name, avatar
  goodreadsId (nullable)
  createdAt

Book
  id, googleBooksId, isbn10, isbn13
  title, authors[], description
  coverUrl, publishedDate, pageCount
  genres[]
  createdAt

UserBook (join: User ↔ Book)
  id, userId, bookId
  shelves[]          // ["read", "favourites"]
  startDate, endDate
  rating             // 1–5
  personalNotes      // user's own freeform notes
  enrichmentStatus   // pending | processing | complete | failed
  createdAt

BookProfile (AI-generated, 1:1 with Book)
  id, bookId
  characterRoster    // JSON: [{name, description, arc, relationships[]}]
  plotSummary        // full text, spoilers included
  chapterBreakdown   // JSON: [{chapter, summary}]
  themes             // JSON: [{theme, description, examples[]}]
  quotes             // JSON: [{text, context, chapter}]
  comparableTitles   // string[]
  generatedAt
  modelVersion

SearchIndex (materialised from BookProfile + Book)
  Denormalised for full-text search across all profile fields
```

---

## Feature Roadmap

### Phase 1 — Core (MVP)
- [ ] User auth (email/password + Google OAuth)
- [ ] Book search via Google Books API
- [ ] Add by title/author or ISBN
- [ ] Basic shelving (Read / Want to Read / Reading)
- [ ] AI enrichment pipeline (all 5 agents, parallel)
- [ ] Book detail page: cover, metadata, AI-generated profile sections
- [ ] Full-text search across library

### Phase 2 — Power Features
- [ ] Goodreads import
- [ ] Custom shelves
- [ ] Character cross-reference (search a character across all books)
- [ ] Reading timeline / stats page
- [ ] Quote collection page (all quotes across all books)
- [ ] Re-trigger enrichment manually

### Phase 3 — Social / Polish
- [ ] Public profiles (opt-in)
- [ ] Share a book's AI notes (spoiler-gated link)
- [ ] Browser extension: detect books on retail pages and add to shelf
- [ ] Mobile-responsive PWA

---

## AI Enrichment — Detail

### Orchestrator Prompt Pattern

The orchestrator is given the book title, author, and Google Books description, then fans out to parallel sub-agents:

```
Orchestrator
  ├── CharacterAgent   (input: title, author)
  ├── PlotAgent        (input: title, author)
  ├── ThemeAgent       (input: title, author)
  ├── QuoteAgent       (input: title, author)
  └── MetadataAgent    (input: title, author, existing metadata)
```

Each agent returns structured JSON matching its section of `BookProfile`. The orchestrator waits for all, merges, validates, and writes the record. Total latency target: under 30 seconds per book.

### Enrichment Queue Flow

1. User adds book → `UserBook` created with `enrichmentStatus: pending`
2. Job pushed to BullMQ queue
3. Worker picks up job → status set to `processing`
4. Orchestrator runs parallel agents via Anthropic SDK
5. On success → `BookProfile` upserted, `enrichmentStatus: complete`
6. On failure → `enrichmentStatus: failed`, retry up to 3 times with backoff
7. Frontend polls or uses SSE to show live enrichment progress to user

---

## Search Design

- All `BookProfile` text fields are concatenated into a `search_vector` column (PostgreSQL `tsvector`)
- On `BookProfile` upsert, trigger updates `search_vector`
- Queries use `ts_query` with ranking (`ts_rank`)
- Results grouped by book, showing matched section (character / plot / theme / quote)
- Future: migrate to Meilisearch for typo-tolerance and faceted search

---

## Goodreads Integration

Goodreads removed its public API in 2020. Options:
1. **OAuth export:** Use Goodreads OAuth to export a user's shelves as XML/CSV (the "export" endpoint still works for authenticated users). Parse and import.
2. **Manual CSV upload:** User exports their Goodreads library as CSV and uploads it.
3. **Unofficial API** (risk of ToS violation — avoid).

**Recommended approach for MVP:** Manual CSV upload with a clear UI. Add OAuth-based export as Phase 2 if the endpoint remains accessible.

---

## Non-Goals (for now)

- Social features (following, friend feeds, likes)
- Writing or editing AI notes inline
- Support for non-book media (films, podcasts, games)
- Offline mode
- Native mobile apps

---

## Open Questions

1. Should AI enrichment use a fixed model version or always latest? Pinning a version ensures consistency of profiles.
2. Rate limits: Google Books API has a free tier (1,000 req/day). Need API key management strategy.
3. How to handle books where AI knowledge is limited (very obscure, non-English, or very recent titles)?
4. Goodreads OAuth — test whether the export endpoint is still usable before committing to it.
5. Should `BookProfile` be user-specific (personalised notes mixed in) or shared across all users who add the same book?
