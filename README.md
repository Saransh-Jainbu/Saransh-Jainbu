# Saransh Jain

Cloud and backend engineer. I build self-hosted infrastructure in Go and web products in TypeScript.

I'm a final-year computer science student at Bennett University, India, on exchange at National Taiwan University in Taipei, graduating in 2027. Last summer I deployed a Proxmox VE virtualization environment for STQC, a directorate of India's Ministry of Electronics and IT. I also lead Google Developer Groups at Bennett, where I teach Google Cloud.

**Open to cloud, infrastructure and backend roles.** [saranshj647@gmail.com](mailto:saranshj647@gmail.com) · [LinkedIn](https://www.linkedin.com/in/saransh-jain-558276281/) · [saranshjain.dev](https://saranshjain.dev)

## Merged open source contributions

- [**React**](https://github.com/react/react/pull/37009): stopped React DevTools from reconnecting in a loop, and burning CPU, on pages the browser was prerendering.
- [**c-ares**](https://github.com/c-ares/c-ares/pull/1385), a widely used C library for DNS: made privileged programs ignore environment variables that could change how they resolve names, and added a flag to turn those variables off for any program.
- **cBioPortal**, an open source platform for exploring cancer genomics data: fixed an [OncoPrinter crash](https://github.com/cBioPortal/cbioportal-frontend/pull/5891) on invalid mutation types, which now get a clear error with the line number, and restored the [missing styles in Quick Search](https://github.com/cBioPortal/cbioportal-frontend/pull/5887).

## NestNAS

[**NestNAS**](https://github.com/Saransh-Jainbu/NestNAS) turns a laptop, old PC or Raspberry Pi into a private cloud: file manager, photo backup and search, movie streaming, a network drive and an Android app. The server is one Go binary with **no third-party Go modules**, so there is no database to run and no dependency tree to audit.

[![Release](https://img.shields.io/github/v/release/Saransh-Jainbu/NestNAS)](https://github.com/Saransh-Jainbu/NestNAS/releases/latest) [![Downloads](https://img.shields.io/github/downloads/Saransh-Jainbu/NestNAS/total)](https://github.com/Saransh-Jainbu/NestNAS/releases) [![CI](https://github.com/Saransh-Jainbu/NestNAS/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Saransh-Jainbu/NestNAS/actions/workflows/ci.yml)

The parts I'd point an engineer to:

- [**Encryption at rest**](https://github.com/Saransh-Jainbu/NestNAS/blob/main/internal/vault/vault.go): files are sealed in 64 KiB AES-256-GCM chunks, so large ones never have to fit in memory. Every file has its own derived key, and reordered or truncated data is detected.
- [**HTTPS on a home network**](https://github.com/Saransh-Jainbu/NestNAS/blob/main/internal/tlsutil/tlsutil.go): a private certificate authority limited to local addresses, so a stolen key can't be used to impersonate a public website.
- [**Trusted certificates without a public server**](https://github.com/Saransh-Jainbu/NestNAS/blob/main/internal/acme/acme.go): a Let's Encrypt client (RFC 8555) that uses the DNS-01 challenge and is tested against a fake ACME server.
- [**Start on boot without admin rights**](https://github.com/Saransh-Jainbu/NestNAS/blob/main/internal/service/service.go): per-user services on systemd, launchd and Windows Task Scheduler.

CI runs the unit tests and an end-to-end suite on Linux, Windows and macOS, with encryption both off and on. It is pre-1.0 and has not had an independent security audit.

**Want to contribute?** Nine other people have had pull requests merged so far. NestNAS is part of Winter of Code Social and Winter of Code 2027. Start with a [good first issue](https://github.com/Saransh-Jainbu/NestNAS/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) and the [contributing guide](https://github.com/Saransh-Jainbu/NestNAS/blob/main/.github/CONTRIBUTING.md).

## ParaDrain

[**ParaDrain**](https://github.com/Saransh-Jainbu/paradrain) is a parallel C++17 and OpenMP version of Drain, an algorithm that turns raw logs into message templates. Its output is byte-identical to the reference Python version on all 50.4 million lines of the Loghub-2.0 benchmark. Across 13 of the 14 datasets on a 20-thread laptop, it ran 117x faster than the Python version and 3.8x faster than our own serial C++ port. Written with Anousha Singh for a parallel programming course at NTU.

## Go libraries I maintain

Both continue popular packages whose original repositories are archived, and every bug fix has a test.

- [**go-metrics**](https://github.com/Saransh-Jainbu/go-metrics): fixes a goroutine leak and several panics in `rcrowley/go-metrics`. One `replace` line in `go.mod` applies the fixes to every dependency that uses it.
- [**structs**](https://github.com/Saransh-Jainbu/structs): converts Go structs to maps. Fixes crashes in `fatih/structs` and, in my benchmarks, runs `Map` about twice as fast.

## Other work

- [**TAGO**](https://www.mytago.tech/): NFC business cards with a live profile editor. *Next.js, PostgreSQL, Prisma*
- [**UniTask**](https://unitask-black.vercel.app/): a freelancing marketplace for students, with real-time chat and order tracking. *React, Node.js, PostgreSQL, Socket.IO*
- [**Interactive Canvas**](https://github.com/Saransh-Jainbu/Interactive-Canvas): a shared whiteboard with live cursors and chat. *React, Supabase Realtime*
- [**Dhwaniyog**](https://github.com/Saransh-Jainbu/Dhwaniyog): case management for speech-therapy clinics, where supervisors assign cases and review therapy plans. Built with a team. *React, Express, PostgreSQL*

## Tech stack

- **Languages:** Go, TypeScript, JavaScript, Python, C, C++, Rust, Bash
- **Backend:** Node.js, Express, FastAPI, REST, WebSockets, OAuth and JWT
- **Frontend:** React, Next.js, Vite, Tailwind CSS
- **Data:** PostgreSQL, Prisma, Redis, Supabase, Firebase
- **Infrastructure:** Linux, Docker, Nginx, GitHub Actions, Proxmox VE, AWS, Google Cloud
- **AI:** Gemini, Genkit, Ollama, pgvector
