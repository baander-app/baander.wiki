# Part II — Developer's Guide

Understand the architecture, write code following project conventions, and contribute to Baander.

## Architecture

| Page | Description |
|------|-------------|
| [[architecture|Architecture Overview]] | DDD bounded contexts, four-layer structure, and shared kernel |
| [[shared-kernel|Shared Kernel]] | UUID v7, cursor pagination, search, Swoole async, caching, SSE/WebSocket |
| [[real-time-patterns|Real-Time Patterns]] | WebSocket connection registry, SSE via Redis Pub/Sub, party sync |
| [[api-reference|API Reference]] | OpenAPI spec, REST patterns, and authentication flows |

## Development

| Page | Description |
|------|-------------|
| [[development-environment|Development Environment]] | Docker setup, Makefile commands, IDE config, and Xdebug |
| [[coding-conventions|Coding Conventions]] | Domain models, value objects, repositories, CQRS, ports, and anti-corruption |
| [[cqrs-and-messaging|CQRS and Messaging]] | Commands, handlers, domain events, and async processing |
| [[search|Search]] | PGroonga full-text search, making a context searchable |
| [[testing|Testing]] | PHPUnit suites, conventions, and code examples |
| [[frontend-development|Frontend Development]] | React + TypeScript + Vite + Tailwind CSS v4 |

## Bounded Contexts

| Page | Description |
|------|-------------|
| [[activity|Activity]] | Listen history and favorites tracking |
| [[auth|Auth]] | OAuth 2.0 server, passkeys, TOTP, and DPoP |
| [[catalog|Catalog]] | Artists, albums, songs, movies, videos, and genres |
| [[command|Command]] | CLI utilities (OpenAPI export) |
| [[filesystem|Filesystem]] | MIME detection and inotify file watching |
| [[library|Library]] | Media library management and file scanning |
| [[lyrics|Lyrics]] | Lyrics storage and retrieval |
| [[media|Media]] | Image storage, streaming, and BlurHash |
| [[metadata|Metadata]] | External API enrichment (Discogs, Last.fm, Spotify, MusicBrainz) |
| [[notification|Notification]] | Push, email, webhook, and in-app notifications |
| [[party|Party]] | Synchronized watch-party playback |
| [[playlist|Playlist]] | Manual and smart playlist management |
| [[recommendation|Recommendation]] | Music recommendation algorithms |
| [[transcode|Transcode]] | CMAF video transcoding via FFmpeg and Swoole |
| [[user-preference|User Preference]] | Accent color, sidebar, audio/layout/player preferences, EQ profiles, and theme mood |
| [[shared|Shared]] | Cross-cutting kernel: UUID, Swoole, caching, SSE, WebSocket |

## Contributing

| Page | Description |
|------|-------------|
| [[adding-a-feature|Adding a New Feature]] | Step-by-step walkthrough for adding an API endpoint |
| [[contributing|Contributing]] | Branch naming, commit style, PR process, and documentation maintenance |
| [[glossary|Glossary]] | DDD, infrastructure, and data type terminology |

## See Also

- [[Operator's-Guide|Part I — Operator's Guide]] — Prerequisite reading for developers (you need to run the app before you can develop on it).
- [CLAUDE.md](https://github.com/baander-app/baander/blob/master/CLAUDE.md) — AI coding assistant reference. Overlaps with this guide but is maintained independently.
