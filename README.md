# Hi, I'm Christian Stewart

I'm the founder of [Aperture Robotics]. I build open-source software for
embedded Linux and local-first p2p computing, developer tools for Go and
TypeScript, and modding tools for [Deadlock].

[LinkedIn](https://linkedin.com/in/paralin) · [X](https://twitter.com/paralinq) · [Stack Overflow](https://stackoverflow.com/users/431369/christian-stewart) · [Instagram](https://instagram.com/paralinq/) · [SkiffOS Discord](https://discord.gg/EKVkdVmvwT)

## Spacewave

**Peer-to-peer self-hosted cloud with effortless custom apps.**

I'm building Spacewave to bring files, conversations, applications, and
computers into multiplayer peer-to-peer Spaces.

It brings everything you do on a computer into a single 
multiplayer world you can share across all your machines and with
your friends and teammates. Stored anywhere you want, communicating
over any networking infrastructure.

[Get Spacewave and browse the source][spacewave-code]

[Aperture Robotics]: https://github.com/aperturerobotics
[spacewave-code]: https://github.com/s4wave/spacewave
[bifrost]: https://github.com/s4wave/spacewave/tree/master/net

## Hyperline and Modlock

**Custom games for Deadlock, played with your friends.**

I'm building [Hyperline][hyperline.gg] with Dan "ddk" Kapadia to bring
community-made game modes and training to [Deadlock]. Sign in with Steam, open
a lobby, and play Freestyle movement routes, Ability Draft, Prop Hunt, or
Cursed Arena inside the real game. It's free on Windows and Linux.

[Modlock][modlock] is the open-source framework behind it. Write a game mode in
TypeScript, JavaScript, Luau, Python, or Go, and see your changes in the running
game each time you save. The game server runs each mod in a WebAssembly
sandbox. When your mod is ready, publish it to Hyperline for others to play.

Related projects:

- [Modlock Tools][modlock-sdk]: Deadlock tools: Hammer, ModelDoc, and the resource compiler, assembled from Steam depots.
- [s2replay]: a streaming Source 2 replay parser and analysis library for Deadlock, in Go with an experimental [Blood] version.
- [go-deadlock]: Deadlock game coordinator client for `go-steam`.

[Play on hyperline.gg][hyperline.gg] · [Make a mod][modlock-docs] · [Browse the Modlock source][modlock] · [Join the Discord][hyperline-discord]

[hyperline.gg]: https://hyperline.gg
[modlock]: https://github.com/paralin/modlock
[modlock-docs]: https://docs.hyperline.gg
[hyperline-discord]: https://discord.gg/DCErWrCFvh
[Deadlock]: https://store.steampowered.com/app/1422450/Deadlock/
[modlock-sdk]: https://github.com/paralin/modlock-sdk
[s2replay]: https://github.com/paralin/s2replay
[go-deadlock]: https://github.com/paralin/go-deadlock
[Blood]: https://github.com/anomalyco/blood

## Selected projects

### Blood

- [BloodJS]: confined JavaScript isolates in pure Blood, rewritten from Psychoscript and [IsoJS].
- [blood-crypto]: cryptography and TLS 1.3, DTLS 1.2, and QUIC bindings for Blood (libsodium, rustls, BoringSSL, OpenSSL, and Web Crypto).
- [blood-webrtc]: WebRTC data channels and media in Blood, ported from Pion WebRTC.
- [blood-cli]: nested-command CLI library for Blood with typed flags and shell completion.
- [blood.el]: Emacs mode for Blood.

### Linux and devices

- [SkiffOS]: a lightweight Linux distribution for running containers across different hardware, including Raspberry Pi and other single-board computers. Read the [paper][arxiv] and its use in the [CNS Flight Stack].

### Go, TypeScript and WebAssembly

- [GoScript][goscript]: compile Go to TypeScript.
- [IsoJS]: run untrusted JavaScript in pure Go, in isolates you can pause, serialize, and resume on another machine.
- QuickJS WASI Reactor: run [QuickJS-NG] in [Go][quickjs-wasi-go] and [TypeScript][quickjs-wasi] through the WASI reactor model.
- [go-reactor]: cooperative host harness for Go WASI reactor binaries.
- [go-protoc-wasi] and [go-protoc-gen-prost]: run `protoc` and `protoc-gen-prost` as WASI reactors in Go under wazero.
- [go-kvfile]: file format for storing a compressed key/value archive with `O(log N)` lookup.
- [flex-layout]: interactive drag-and-drop layouts for React, forked from [Caplin FlexLayout].

### Networking and RPC

- [StaRPC][starpc], [protobuf-go-lite], and [protobuf-es-lite]: lightweight, reflection-free Protobuf and RPC implementations (with StaRPC across TypeScript, Go, Rust, C++, and Blood) for browsers, WebAssembly, and embedded systems.
- [cpp-yamux]: C++17 implementation of the yamux stream multiplexer protocol.
- [tla-skill]: an agent skill for modeling a program in TLA+ beside its code and checking the specs on every build with [tla-ts].

[BloodJS]: https://github.com/aperturerobotics/BloodJS
[blood-crypto]: https://github.com/s4wave/blood-crypto
[blood-webrtc]: https://github.com/s4wave/blood-webrtc
[blood-cli]: https://github.com/aperturerobotics/blood-cli
[blood.el]: https://github.com/paralin/blood.el
[SkiffOS]: https://github.com/skiffos/skiffos
[arxiv]: https://arxiv.org/pdf/2104.00048
[CNS Flight Stack]: https://ieeexplore.ieee.org/document/9849131
[tla-skill]: https://github.com/paralin/tla-skill
[tla-ts]: https://github.com/aperturerobotics/tla-ts
[IsoJS]: https://github.com/aperturerobotics/IsoJS
[quickjs-wasi]: https://github.com/aperturerobotics/js-quickjs-wasi-reactor
[quickjs-wasi-go]: https://github.com/aperturerobotics/go-quickjs-wasi-reactor
[QuickJS-NG]: https://github.com/quickjs-ng/quickjs
[go-reactor]: https://github.com/aperturerobotics/go-reactor
[go-protoc-wasi]: https://github.com/aperturerobotics/go-protoc-wasi
[go-protoc-gen-prost]: https://github.com/aperturerobotics/go-protoc-gen-prost
[go-kvfile]: https://github.com/aperturerobotics/go-kvfile
[goscript]: https://github.com/s4wave/goscript
[flex-layout]: https://github.com/aperturerobotics/flex-layout
[Caplin FlexLayout]: https://github.com/caplin/FlexLayout
[protobuf-es-lite]: https://github.com/aperturerobotics/protobuf-es-lite
[protobuf-go-lite]: https://github.com/aperturerobotics/protobuf-go-lite
[starpc]: https://github.com/aperturerobotics/starpc
[cpp-yamux]: https://github.com/aperturerobotics/cpp-yamux

## Forks

### Lite forks

- [prometheus-lite]: slim, product-neutral Prometheus query fork pinned to upstream `v3.14.0`.
- [go-prometheus-client-lite]: stripped-down `prometheus/client_golang` fork backed by `protobuf-go-lite`.
- [json-iterator-lite]: reflection-free fork of `json-iterator/go`.
- [client-go-lite]: `kubernetes/client-go` on `protobuf-go-lite`.
- [kube-openapi-lite]: `kube-openapi` on `protobuf-go-lite`.
- [gnostic-models-lite]: `gnostic-models` on `protobuf-go-lite`.

### Feature forks

- [s4wave/blood][s4wave-blood]: fork of the Blood programming language.
- [deadlock-dolly]: camera-path editor for local Deadlock replays.

[prometheus-lite]: https://github.com/aperturerobotics/prometheus-lite
[go-prometheus-client-lite]: https://github.com/aperturerobotics/go-prometheus-client-lite
[json-iterator-lite]: https://github.com/aperturerobotics/json-iterator-lite
[client-go-lite]: https://github.com/aperturerobotics/client-go-lite
[kube-openapi-lite]: https://github.com/aperturerobotics/kube-openapi-lite
[gnostic-models-lite]: https://github.com/aperturerobotics/gnostic-models-lite
[s4wave-blood]: https://github.com/s4wave/blood
[deadlock-dolly]: https://github.com/paralin/deadlock-dolly

## Background

**Buildroot.** I've [contributed][contributor] packages for container runtimes,
Go development, networking, and hardware support to [Buildroot], which SkiffOS
uses to build its Linux systems.

**NASA / Jet Propulsion Laboratory.** I interned during the summers of
2013-2017, applying cell-phone processors to visual navigation for small flying
robots on the [Mars Helicopter Ingenuity] team. [Read the story][ingenuity-story].

**FACEIT.** I built matchmaking infrastructure and algorithms, WebSocket
messaging, and the [go-dota2] bot network at [FACEIT]. I also created the FPro
in-house system, which later became the FACEIT Pro League (FPL).

[contributor]: https://patchwork.buildroot.org/project/buildroot/list/?state=*&submitter=111
[Buildroot]: https://buildroot.org
[ingenuity-story]: https://github.com/readme/featured/nasa-ingenuity-helicopter
[Mars Helicopter Ingenuity]: https://mars.nasa.gov/technology/helicopter/
[FACEIT]: https://faceit.com
[go-dota2]: https://github.com/paralin/go-dota2

## Earlier work

[rgraphql] streams changes to GraphQL queries so user interfaces can stay up to
date. The client combines component queries into one session query.

[D2Moddin] brought Dota 2 custom games to the public in May-June 2014, before
Valve released Dota 2 Reborn with the Source 2 engine.

[rgraphql]: https://github.com/rgraphql/rgraphql
[D2Moddin]: https://www.youtube.com/watch?v=BqJ1Z_uGBVY

<details>
  <summary>Old archived projects</summary>

- [AirNet]: gossip based p2p networking
- [AwesomiumCE3]: rendering a web browser inside CryEngine to textures.
- [D2Moddin source][d2moddin-code]: the first DOTA 2 custom game modes platform & website.
- [D2ModdinClient]: the public release of the D2Moddin client.
- [D2ModdinExpress]: the D2Moddin website in Express and Angular.
- [D2ModdinLegacy]: the first Meteor version of D2Moddin, replaced by an Angular one.
- [D2ModdinMeteor]: the Meteor version of D2Moddin.
- [D2Solo]: Dota 2 ranked 1v1 matchmaking service.
- [DOTAFetcher]: Dota 2 replay and user profile fetcher.
- [Dota2LobbyDump]: dumps lobby update events from the Dota 2 game coordinator.
- [Dota2]: C# implementation of the DOTA2 game coordinator client.
- [DotaGameConnect]: a test of connecting to a Dota 2 game and moving a character.
- [EVEXFleet]: real-time management of large fleets in EVE Online.
- [EagleEye]: an Arma 2 DayZ in-browser map of players & items
- [EveFleet]: real-time UI for managing EVE Online fleets
- [EveWaitlist]: real-time UI for managing EVE Online incursions
- [Hackatron]: connect teams with questions at Hackathons.
- [LivingPlanet]: hackathon project of a beautiful informational site.
- [PlayLethalLeague]: neural network to play a real-time fighting game.
- [StateStream]: time-series logging of changes to structured data.
- [SubGames]: a site for Twitch streamers to host Dota lobbies w/ bots.
- [WebLeagueServer]: the server behind webleague.
- [aard-browser]: early work on the "aard" web game.
- [bloodshot]: a code-first film studio written in Blood (fork).
- [charlie]: a dynamic networked module loader in C++
- [d2moddin-invite-template]: the D2Moddin invite page.
- [d2tool]: a tool to create Dota 2 addons.
- [deviced]: a daemon that manages Docker containers on a device, designed for Skiff.
- [diskutil]: Go library to access raw disks on windows
- [distributed]: a daemon that manages a Docker registry and distributes images.
- [dota-gridnav]: generates collision and navigation data from Dota 2 navgrids.
- [dota-replay-app]: Dota 2 replay fetcher.
- [dota-replay-desktop]: the Dota Replay desktop client.
- [dota-replay-export]: Dota 2 replay export tool in Go.
- [dota-replay-spreadsheet]: read and write Dota 2 replay info in a spreadsheet.
- [evexmap]: a force-directed graph visualization of the EVE Online world.
- [fuse-historian]: stores the history of live state as a stream of events.
- [fuse-reporter]: combines state reports from a machine's components into one state tree.
- [fusecloud-proto]: Protobuf definitions for FuseCloud.
- [go-artifact]: Go bindings to the Artifact game.
- [go-brotli-decoder]: pure Go Brotli decoder (decoder-only fork).
- [go-indexeddb]: IndexedDB bindings for Go WebAssembly and GopherJS.
- [go-libp2p-grpc]: GRPC proxying over libp2p.
- [go-p2pd]: a daemon for libp2p
- [go-rift-api]: League of Legends Rift API generated for Go.
- [go-underlords]: Dota Underlords client in Go, similar to go-dota2.
- [go-websocket]: minimal Go WebSocket fork without `net/http` for smaller WebAssembly builds.
- [go-winjob]: maintenance fork of Go bindings for Windows Job Objects.
- [gogame]: cross-platform games written in Go.
- [grpc-bus]: call GRPC services from the browser over WebSocket.
- [historian-view-window-js]: remote-state-stream to a browser
- [historian-view-window]: Go implementation of the historian view window.
- [hl2sdk-dota]: git mirror of the AlliedModders hl2sdk for Dota.
- [hyperline-nix]: Nix flakes for Hyperline.
- [inca-go]: inca implementation in Go
- [inca-js]: javascript implementation: [inca-counter-example-js]
- [inca]: blockchain framework for Proof of Authority
- [json-mutate]: Go library for generating mutations in JSON.
- [kvgossip]: gossip key/value store on top of Serf using RSA keys.
- [matrixserver]: peer-to-peer networking library for C#
- [meteor-dota2]: Dota 2 API for Meteor.
- [metric-stream]: stream of time-series data to the browser.
- [netproto]: abstract KCP and quic into a single api in Go
- [obd-reporter]: report OBD data from cars to Prometheus
- [objectenc-js]: object encrypt for binary blobs in Js
- [objectenc]: object encrypt for binary blobs in Go
- [objectsig-js]: object signatures implemented in js
- [objectsig]: object signatures for binary blobs in Go
- [objstore-js]: object storage in js
- [objstore]: object storage in Go
- [p2p-storageref]: common storage ref to multiple locations
- [pbobject-js]: js implementation of pbobject
- [pbobject]: protobuf object wrapper and table decoder
- [pstream]: packet stream for Go
- [quic-channel]: prototype of mesh networking with Quic channels
- [raft-grpc]: a gRPC transport for the Raft protocol in Go.
- [remote-state-stream]: streams state from a reporter into the browser.
- [rtl8821au]: RTL8821AU Wi-Fi driver updated for newer Linux kernels.
- [scratchbuild]: build minimal Docker images from scratch for cross-architecture support.
- [scriptc]: TypeScript-to-native compiler (fork).
- [sendgmailapi]: `git send-email` using the Gmail API.
- [sqlite-wasm]: bare-bones SQLite Wasm fork for minimal binary size.
- [webleague]: a DOTA 2 in-house league system (for FPL) with bots.
- [xbee-netdev]: Linux TAP network interface over Xbee radios.

[AirNet]: https://github.com/airnet/airnet/
[AwesomiumCE3]: https://github.com/paralin/AwesomiumCE3
[D2ModdinClient]: https://github.com/paralin/D2ModdinClient
[D2ModdinExpress]: https://github.com/paralin/D2ModdinExpress
[D2ModdinLegacy]: https://github.com/paralin/D2ModdinLegacy
[D2ModdinMeteor]: https://github.com/paralin/D2ModdinMeteor
[D2Solo]: https://github.com/paralin/D2Solo
[DOTAFetcher]: https://github.com/paralin/DOTAFetcher
[Dota2LobbyDump]: https://github.com/paralin/Dota2LobbyDump
[Dota2]: https://github.com/paralin/Dota2
[DotaGameConnect]: https://github.com/paralin/DotaGameConnect
[EVEXFleet]: https://github.com/paralin/EVEXFleet
[EagleEye]: https://github.com/paralin/eagleeye
[EveFleet]: https://github.com/paralin/evefleet
[EveWaitlist]: https://github.com/paralin/evewaitlist
[Hackatron]: https://github.com/TheWashingtonRedskins/Hackatron
[LivingPlanet]: https://github.com/TheWashingtonRedskins/LivingPlanet
[PlayLethalLeague]: https://github.com/paralin/PlayLethalLeague
[StateStream]: https://github.com/paralin/StateStream
[SubGames]: https://github.com/paralin/SubGamesWeb
[WebLeagueServer]: https://github.com/paralin/WebLeagueServer
[aard-browser]: https://github.com/paralin/aard-browser
[bloodshot]: https://github.com/paralin/bloodshot
[charlie]: https://github.com/paralin/charlie
[d2moddin-code]: https://github.com/paralin/D2Moddin
[d2moddin-invite-template]: https://github.com/paralin/d2moddin-invite-template
[d2tool]: https://github.com/paralin/d2tool
[deviced]: https://github.com/paralin/deviced
[diskutil]: https://github.com/paralin/diskutil
[distributed]: https://github.com/paralin/distributed
[dota-gridnav]: https://github.com/paralin/dota-gridnav
[dota-replay-app]: https://github.com/paralin/dota-replay-app
[dota-replay-desktop]: https://github.com/paralin/dota-replay-desktop
[dota-replay-export]: https://github.com/paralin/dota-replay-export
[dota-replay-spreadsheet]: https://github.com/paralin/dota-replay-spreadsheet
[evexmap]: https://github.com/paralin/evexmap
[fuse-historian]: https://github.com/paralin/fuse-historian
[fuse-reporter]: https://github.com/paralin/fuse-reporter
[fusecloud-proto]: https://github.com/paralin/fusecloud-proto
[go-artifact]: https://github.com/paralin/go-artifact
[go-brotli-decoder]: https://github.com/aperturerobotics/go-brotli-decoder
[go-indexeddb]: https://github.com/paralin/go-indexeddb
[go-libp2p-grpc]: https://github.com/paralin/go-libp2p-grpc
[go-p2pd]: https://github.com/paralin/go-p2pd
[go-rift-api]: https://github.com/paralin/go-rift-api
[go-underlords]: https://github.com/paralin/go-underlords
[go-websocket]: https://github.com/aperturerobotics/go-websocket
[go-winjob]: https://github.com/aperturerobotics/go-winjob
[gogame]: https://github.com/paralin/gogame
[grpc-bus]: https://github.com/paralin/grpc-bus
[historian-view-window-js]: https://github.com/paralin/historian-view-window-js
[historian-view-window]: https://github.com/paralin/historian-view-window
[hl2sdk-dota]: https://github.com/paralin/hl2sdk-dota
[hyperline-nix]: https://github.com/paralin/hyperline-nix
[inca-counter-example-js]: https://github.com/paralin/inca-counter-example-js
[inca-go]: https://github.com/paralin/inca-go
[inca-js]: https://github.com/paralin/inca-js
[inca]: https://github.com/paralin/inca
[json-mutate]: https://github.com/paralin/json-mutate
[kvgossip]: https://github.com/paralin/kvgossip
[matrixserver]: https://github.com/paralin/matrixserver
[meteor-dota2]: https://github.com/paralin/meteor-dota2
[metric-stream]: https://github.com/paralin/metric-stream
[netproto]: https://github.com/paralin/netproto
[obd-reporter]: https://github.com/paralin/obd-reporter
[objectenc-js]: https://github.com/paralin/objectenc-js
[objectenc]: https://github.com/paralin/objectenc
[objectsig-js]: https://github.com/paralin/objectsig-js
[objectsig]: https://github.com/paralin/objectsig
[objstore-js]: https://github.com/paralin/objstore-js
[objstore]: https://github.com/paralin/objstore
[p2p-storageref]: https://github.com/paralin/p2p-storageref
[pbobject-js]: https://github.com/paralin/pbobject-js
[pbobject]: https://github.com/paralin/pbobject
[pstream]: https://github.com/paralin/pstream
[quic-channel]: https://github.com/paralin/quic-channel
[raft-grpc]: https://github.com/paralin/raft-grpc
[remote-state-stream]: https://github.com/paralin/remote-state-stream
[rtl8821au]: https://github.com/paralin/rtl8821au
[scratchbuild]: https://github.com/paralin/scratchbuild
[scriptc]: https://github.com/paralin/scriptc
[sendgmailapi]: https://github.com/paralin/sendgmailapi
[sqlite-wasm]: https://github.com/aperturerobotics/sqlite-wasm
[webleague]: https://github.com/paralin/webleagueweb
[xbee-netdev]: https://github.com/paralin/xbee-netdev

</details>

<!-- Note: special thanks to [Gapur](https://github.com/gapur) for the original GitHub profile inspiration. -->
