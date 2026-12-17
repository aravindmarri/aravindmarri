# Aravind Marri

**Senior Software Engineer | .NET, Swift & AI Engineering**

*Building scalable systems, intelligent applications, and software that solves real-world problems.*

Professionally, I build backend and full-stack systems on .NET. That work lives in private codebases, so this profile shows the other half: what I build and study in my own time. Lately that means offline-first iPhone apps, small .NET projects that put LLM tooling to practical use, and a few browser games.

[Website](https://aravindmarri.com) · [Blog](https://blogs.aravindmarri.com)

## Engineering expertise

**Professional experience**

| Area | Technologies and practices |
| :-- | :-- |
| Backend | C#, .NET, ASP.NET Core, REST APIs, microservices, distributed systems |
| Frontend | Angular, React, Blazor, TypeScript |
| Cloud and delivery | Azure, AWS, Docker, Kubernetes, CI/CD |
| Data | SQL Server and enterprise databases |
| Practice | Clean Architecture, design patterns, automated testing, security |

**Independent work and current study**

| Area | Technologies |
| :-- | :-- |
| Apple platforms | Swift, SwiftUI |
| Cross-platform mobile | Flutter, Dart |
| On-device AI | Apple Foundation Models |
| AI engineering | LLM integration, RAG, Model Context Protocol, AI agents |

The first table is my day job. The second is newer ground that I am working through in public, and each project below says how far it has been tested.

## Featured projects

### [TallySeam](https://github.com/aravindmarri/TallySeam)

*Swift · SwiftUI · SwiftData · Vision*

A personal finance app for iPhone that keeps everything on the device. It tracks income, spending, bills and budgets, reads receipts with on-device OCR, and imports bank statements and reconciles them against what you recorded, without counting anything twice. There is no account, no sync and no third-party code. Amounts are stored as integer minor units, and schema migrations are tested against stores written by the older version.

**Status:** pre-release. Over 300 automated tests run in CI on the iOS Simulator. Not yet verified on a physical iPhone, and not on the App Store.

### [ScrollVow](https://github.com/aravindmarri/ScrollVow)

*Flutter · Dart · Swift · Screen Time frameworks · MIT*

An iPhone app that blocks the apps and websites you choose during the hours you choose, with no quick way out. Enforcement is done by iOS itself through Apple's Screen Time frameworks, and a strict mode delays any change that would weaken protection. A Flutter interface sits over a Swift rule engine and four app extensions, and the Swift and Dart implementations are held to the same answers by shared test vectors.

**Status:** pre-release. The unsigned app builds and its automated tests pass in CI. It has never run on a device, so the blocking itself is still unproven.

### [RagDotNet](https://github.com/aravindmarri/RagDotNet)

*C# · .NET 10 · Microsoft.Extensions.AI · Ollama*

A local "chat with your documents" console app. It chunks and embeds a folder of Markdown or text files, retrieves the closest passages, and answers only from them, naming the source files. It comes with an xUnit evaluation suite for the harder question of why an answer came back wrong. Everything runs on local models through Ollama, with no API key and no cloud calls.

**Status:** sample project. Write-ups: [building it](https://blogs.aravindmarri.com/net/build-a-rag-app-in-net-with-microsoft-extensions-ai/) and [testing it](https://blogs.aravindmarri.com/net/how-to-test-a-net-rag-app-when-it-gives-the-wrong-answer/).

### [mcp-csharp-weather](https://github.com/aravindmarri/mcp-csharp-weather)

*C# · .NET 10 · MCP C# SDK · MIT*

A minimal Model Context Protocol server shown in two hosting styles, stdio and Streamable HTTP. The forecast tool returns mock data on purpose, so the sample stays about the protocol.

**Status:** tutorial sample, with a [companion post](https://blogs.aravindmarri.com/net/mcp-server-csharp-sdk/).

### [Play](https://github.com/aravindmarri/Play) and [Silent-Stairs](https://github.com/aravindmarri/Silent-Stairs)

*TypeScript · JavaScript · Three.js · GitHub Pages*

[play.aravindmarri.com](https://play.aravindmarri.com) is a small arcade of browser games: chess, eight-ball pool, an escape room, and Silent Stairs, a 3D perspective puzzle with six levels. A build script assembles the separately developed games into one site and publishes it.

**Status:** live.

## Current interests

- Privacy-first applications that work offline
- On-device AI, including Apple's Foundation Models
- LLM integration in .NET: RAG, Model Context Protocol and agents
- Distributed systems and enterprise application architecture
- Developer productivity tooling
- Applied AI research

## Open source

I build in the open and try to be exact about what a project can and cannot do. The two iOS apps each keep a status document that separates what has been tested from what has not. ScrollVow and mcp-csharp-weather are MIT-licensed, and issues and pull requests are welcome on both.

The projects above are my own work. Contributions to other people's projects are listed below.

## Contributions to other projects

### [jwt-dotnet/jwt](https://github.com/jwt-dotnet/jwt)

*C# · .NET · Dependency injection*

Fixed [issue #623](https://github.com/jwt-dotnet/jwt/issues/623) in JWT.Extensions.DependencyInjection. `AddJwtEncoder(...)` and `AddJwtDecoder<TFactory>()` both registered the shared `IAlgorithmFactory`, so whichever was called first chose the algorithm for both, and a decoder could reject valid tokens. The fix gives the encoder and the decoder their own factories and adds regression tests for both registration orders.

**Status:** [PR #636](https://github.com/jwt-dotnet/jwt/pull/636) merged on 4 December 2026 and released the same day in [JWT.Extensions.DependencyInjection 5.0.0](https://github.com/jwt-dotnet/jwt/releases/tag/20261204.1).

### [assistant-ui/assistant-ui](https://github.com/assistant-ui/assistant-ui)

*TypeScript · Node.js · CLI*

Fixed items 2–4 of [issue #11137](https://github.com/assistant-ui/assistant-ui/issues/11137) in the setup-agent CLI. `setup-agent env` emptied `.env.local` and then wrote into it after taking a one-time API key from the server, so a failed write could lose the existing variables and the key. On Windows that step always failed. The fix writes a temporary file beside it and renames it into place, keeps the key recoverable if the write fails, updates every duplicate line for the key instead of only the first, and accepts `https://[::1]` setup URLs. Each change has a regression test.

**Status:** [PR #11151](https://github.com/assistant-ui/assistant-ui/pull/11151) merged on 7 December 2026. It will ship in the next setup-agent release, which is not released yet.

## Elsewhere

More about my work is at [aravindmarri.com](https://aravindmarri.com), and I write about .NET and AI engineering at [blogs.aravindmarri.com](https://blogs.aravindmarri.com).
