## Yash Kumar Saini

I build backend and peer-to-peer systems in Python and Rust. Most of what I ship lands in other people's repositories: libp2p implementations, SRE tooling, and whatever I am learning in public that month.

- **Now:** transports, DHT hardening and interop across [py-libp2p](https://github.com/libp2p/py-libp2p), [dotnet-libp2p](https://github.com/NethermindEth/dotnet-libp2p) and [minip2p](https://github.com/deepso7/minip2p)
- **Also:** integrations for [opensre](https://github.com/Tracer-Cloud/opensre), an open-source toolkit for AI SRE agents
- **Stack:** Python, Rust, TypeScript, C/C++, plus Go and C# upstream
- **Writing:** a running dev log on [DEV](https://dev.to/yashksaini)

### upstream

- **[libp2p/py-libp2p](https://github.com/libp2p/py-libp2p)** - WebRTC-Direct transport: v1 listener and dialer ([#1449](https://github.com/libp2p/py-libp2p/pull/1449)), v2 flow ([#1459](https://github.com/libp2p/py-libp2p/pull/1459)), ICE-Lite ([#1532](https://github.com/libp2p/py-libp2p/pull/1532)). Kademlia hardening: IP subnet diversity in k-buckets ([#1399](https://github.com/libp2p/py-libp2p/pull/1399)), configurable table-wide subnet limits ([#1442](https://github.com/libp2p/py-libp2p/pull/1442)).
- **[NethermindEth/dotnet-libp2p](https://github.com/NethermindEth/dotnet-libp2p)** - interoperable WebRTC Direct v2 ([#442](https://github.com/NethermindEth/dotnet-libp2p/pull/442)), Circuit Relay v2 ([#180](https://github.com/NethermindEth/dotnet-libp2p/pull/180)), AutoTLS secure WebSocket addresses ([#507](https://github.com/NethermindEth/dotnet-libp2p/pull/507)), dynamic Yamux windows ([#178](https://github.com/NethermindEth/dotnet-libp2p/pull/178)).
- **[deepso7/minip2p](https://github.com/deepso7/minip2p)** - a minimal Rust libp2p. Fixed hole punching against rust-libp2p ([#642](https://github.com/deepso7/minip2p/pull/642)); built its relay and hole-punch interop apps ([#629](https://github.com/deepso7/minip2p/pull/629), [#645](https://github.com/deepso7/minip2p/pull/645)).
- **[libp2p/go-libp2p](https://github.com/libp2p/go-libp2p)** - released resource scopes leaked by connections that close before accept ([#3568](https://github.com/libp2p/go-libp2p/pull/3568)), ran the transport integration tests over circuit relay v2 ([#3584](https://github.com/libp2p/go-libp2p/pull/3584)).
- **[ipld/py-ipld-dag](https://github.com/ipld/py-ipld-dag)** - spec compliance for the Python IPLD codecs: strict DAG-CBOR ([#64](https://github.com/ipld/py-ipld-dag/pull/64)), DAG-PB ([#68](https://github.com/ipld/py-ipld-dag/pull/68)) and DAG-JSON ([#69](https://github.com/ipld/py-ipld-dag/pull/69)).
- **[google/agentmesh](https://github.com/google/agentmesh)** - private network for AI agents. Egress inspection metrics ([#1035](https://github.com/google/agentmesh/pull/1035)), a false-clean scan fix ([#1070](https://github.com/google/agentmesh/pull/1070)), safer router enrollment secrets ([#1082](https://github.com/google/agentmesh/pull/1082)).
- **[Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)** - AI SRE agent toolkit. First version of the interactive terminal ([#591](https://github.com/Tracer-Cloud/opensre/pull/591)) and integrations for MongoDB Atlas, MariaDB, RabbitMQ and VictoriaLogs ([#490](https://github.com/Tracer-Cloud/opensre/pull/490), [#492](https://github.com/Tracer-Cloud/opensre/pull/492), [#615](https://github.com/Tracer-Cloud/opensre/pull/615), [#1144](https://github.com/Tracer-Cloud/opensre/pull/1144)).
- **[Nano-Collective/nanocoder](https://github.com/Nano-Collective/nanocoder)** - terminal coding agent. Skills system ([#370](https://github.com/Nano-Collective/nanocoder/pull/370)), GitHub Copilot as a provider ([#384](https://github.com/Nano-Collective/nanocoder/pull/384)), saved sessions with `/resume` ([#390](https://github.com/Nano-Collective/nanocoder/pull/390)).

[Every merged PR](https://github.com/search?q=author%3Ayashksaini-coder+is%3Apr+is%3Amerged+-user%3Ayashksaini-coder&type=pullrequests)

### projects

- **[Rustlens](https://github.com/yashksaini-coder/Rustlens)** - terminal UI for browsing a Rust codebase: types, functions, modules and dependencies. `cargo install rustlens`
- **[shuntvm](https://github.com/yashksaini-coder/shuntvm)** - math and bitwise expression engine in Rust: a shunting-yard compiler feeding a stack VM. No dependencies, no `unsafe`, and bad input returns a typed error instead of a panic.
- **[kad-eclipse-testbed](https://github.com/yashksaini-coder/kad-eclipse-testbed)** - measures what an eclipse attack on a Kademlia DHT costs, on rust-libp2p. First result: 19 seconds on one core puts 20 fake identities closer to a chosen key than any honest peer is expected to be.
- **[luminar](https://github.com/yashksaini-coder/luminar)** - live GossipSub simulator. Inject a Sybil, eclipse or partition attack and watch which ones peer scoring catches.
- **[Glint](https://github.com/yashksaini-coder/glint)** - type and speak with your eyebrows and your breath. A webcam keyboard for people who can't reliably use their hands or voice.
- **[Cairn](https://github.com/yashksaini-coder/Cairn)** - a recipient's spoken confirmation releases donor funds held in Solana escrow. Rust workspace: program, core, API, CLI.
- **[GitBanner](https://github.com/yashksaini-coder/GitBanner)** - GitHub Action that renders a contribution card for your profile. Counts merged PRs, reviews and resolved issues in other people's repos, not stars on your own.

---

### wins

- **[Cairn](https://github.com/yashksaini-coder/Cairn)** - DEV Weekend Challenge, Generosity Edition: prize winner, $200 (2026)
- **[DevNotion](https://dev.to/yashksaini/i-revived-devnotion-multi-agent-blog-workflow-and-finally-perfected-it-411p)** - Notion MCP Challenge: $500 (2026)
- **[Kleos](https://dev.to/yashksaini/kleos-cli-mindsdb-knowledge-base-supercharged-1a83)** - MindsDB Creator Quest: 7th place, $81 (2025)
- **[CodeChatter-v2](https://github.com/yashksaini-coder/CodeChatter-v2)** - Daytona Creator Quest: 4th place, $102 (2024)

### latest writing

<!-- BLOG-POST-LIST:START -->
- [Bridging IPFS and Solana with x402 and USDC payments](https://dev.to/yashksaini/bridging-ipfs-and-solana-with-x402-and-usdc-payments-2ll4)
- [Dev log # 33 Hole-punching, CI firefighting, and the quest for p2p interop](https://dev.to/yashksaini/dev-log-33-hole-punching-ci-firefighting-and-the-quest-for-p2p-interop-1c8b)
- [Dev log # 32 Hardening the Mesh: A Week of Interop, Spec Compliance, and p2p Refactors](https://dev.to/yashksaini/dev-log-32-hardening-the-mesh-a-week-of-interop-spec-compliance-and-p2p-refactors-3e3e)
- [Dev log # 31 Landing WebRTC Direct v2 in .NET and chasing cross-stack interop](https://dev.to/yashksaini/dev-log-31-landing-webrtc-direct-v2-in-net-and-chasing-cross-stack-interop-14o9)
- [Glint: type and speak with your eyebrows and your breath](https://dev.to/yashksaini/glint-type-and-speak-with-your-eyebrows-and-your-breath-569o)
- [Devcon 8 Mumbai: Four Days at Ethereum&#39;s Biggest Builder Gathering](https://dev.to/yashksaini/devcon-8-mumbai-four-days-at-ethereums-biggest-builder-gathering-3jn)
<!-- BLOG-POST-LIST:END -->

<!-- BEGIN YOUTUBE-CARDS -->

<!-- END YOUTUBE-CARDS -->

---

[![Portfolio](https://img.shields.io/badge/portfolio-yashksaini.vercel.app-0d1117?style=flat-square)](https://yashksaini.vercel.app)
[![X](https://img.shields.io/badge/x-@0xcrackedDev-0d1117?style=flat-square)](https://x.com/0xcrackedDev)
[![LinkedIn](https://img.shields.io/badge/linkedin-yashksaini-0d1117?style=flat-square)](https://www.linkedin.com/in/yashksaini)
[![DEV](https://img.shields.io/badge/dev.to-yashksaini-0d1117?style=flat-square)](https://dev.to/yashksaini)
[![Book a call](https://img.shields.io/badge/cal.com-book_a_call-0d1117?style=flat-square)](https://cal.com/yashksaini)
