
```text
██████╗ ██╗ ██████╗      ███████╗███╗   ███╗
██╔══██╗██║██╔════╝      ██╔════╝████╗ ████║
██████╔╝██║██║  ███╗     █████╗  ██╔████╔██║
██╔══██╗██║██║   ██║     ██╔══╝  ██║╚██╔╝██║
██║  ██║██║╚██████╔╝     ███████╗██║ ╚═╝ ██║
╚═╝  ╚═╝╚═╝ ╚═════╝      ╚══════╝╚═╝     ╚═╝

Rig 'Em
Full-Stack Rust
```

# WHAT IS RIG.EM?

rig.em is an attempt to give Rust what Node.js gave JavaScript:

A complete, approachable, batteries-included way to build applications.

Rust is already one of the most capable languages in existence. It powers operating systems, databases, browsers, embedded devices, networking infrastructure, game engines, and high-performance services.

Yet when a developer wants to build a complete application, they are often forced to assemble many independent pieces themselves.

rig.em exists to change that.

The goal is simple:

```text
One language.
One project.
One stack.
One command.
```

Build the frontend in Rust.

Build the backend in Rust.

Share types between them.

Deploy from the same project.

Own the entire machine.

# THE PROBLEM

Today, building an application often means stitching together multiple ecosystems:

```text
JavaScript
TypeScript
Node.js
React
Next.js
Express
Prisma
Vite
Webpack
Babel
```

Each tool solves a problem.

Together they create complexity.

Meanwhile Rust already provides:

```text
Performance
Safety
Reliability
Portability
Concurrency
```

What is missing is a unified application experience.

rig.em aims to provide that experience.

# THE VISION

A future developer should be able to write:

```bash
rigem new my-app
cd my-app

rigem dev
```

and immediately have:

```text
Frontend
Backend
Routing
API Endpoints
Static Assets
Shared Types
Development Server
Build Pipeline
Deployment Targets
```

without spending days assembling infrastructure.

# PHILOSOPHY

rig.em believes that software should be:

```text
Observable
Portable
Reproducible
Understandable
Inspectible
```

Developers should know:

```text
What ran
Why it ran
How it ran
How to run it again
```

No mystery.

No hidden machinery.

No magic.

Just well-designed systems.

# DESIGN PRINCIPLES

## Rust First

Rust is not an implementation detail.

Rust is the platform.

Every layer should feel native.

## Cargo Compatible

Cargo is one of the best build systems ever created.

rig.em builds on top of Cargo.

It does not replace it.

## Local First

Projects should work on a developer's machine first.

Cloud deployment is important.

Ownership is more important.

## Strong Defaults

Developers should not need twenty decisions before writing code.

Good defaults matter.

Convention beats confusion.

## Escape Hatches

Advanced users should always be able to drop down to lower layers.

Nothing should be locked away.

# LONG TERM GOALS

## Full Stack Applications

```text
Frontend
Backend
API
Database
Authentication
Jobs
WebSockets
Deployment
```

All powered by Rust.

## Shared Types

A type defined once should be usable everywhere.

```rust
struct User {
    id: u64,
    username: String,
}
```

Server.

Client.

API.

Everywhere.

## Native Deployment

Build once.

Deploy anywhere.

```text
Linux
Windows
macOS
Containers
Cloud
Bare Metal
```

## WASM Integration

The browser should become a first-class Rust target.

Not an afterthought.

# FUTURE FEATURES

```text
rigem new
rigem dev
rigem build
rigem deploy
rigem routes
rigem doctor
rigem inspect
rigem report
```

Potential future capabilities:

```text
SSR
Static Site Generation
Realtime APIs
Hot Reload
Database Migrations
Authentication
Package Registry
Desktop Targets
Mobile Targets
```

# RELATIONSHIP TO RIG

The rig project explores visibility into running systems.

Allocation tracking.

Runtime diagnostics.

Machine inspection.

These ideas may eventually become optional capabilities inside rig.em.

The goal is not surveillance.

The goal is understanding.

A system should be able to explain itself.

# STATUS

rig.em is currently an exploration.

The project is in its earliest stages.

The architecture is expected to evolve.

The vision, however, is straightforward:

```text
Make Rust a complete application platform.

Not just a systems language.

Not just a backend language.

A language capable of owning the entire stack.
```

# ONE SENTENCE

```text
rig.em aims to make Rust feel like the obvious choice for building complete applications.
```
