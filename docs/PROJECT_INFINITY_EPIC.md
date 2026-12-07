# W0W — PROJECT INFINITY
## Nothing is too big (or small).

An open, explorable multiverse of humanity's imagination.

**Founding project epic — v0.3.0 (public-facing review draft)**  
**Revision:** W0W navigation, public project framing and scale exploration  
**Status:** Vision and architecture proposal; pre-implementation  
**Working names:** Infinity Engine · Infinity Creator · Infinity Explorer  
**First destination:** a scientifically modelled, Niven-scale ringworld

> Wikipedia for places that don't exist. Except you can go there.

> We don't have to finish the universe. We just have to finish the machinery that creates it.

---

## 1. How this happened

The project began with a deceptively modest question: what would the surface of Larry Niven's *Ringworld* actually look like to someone standing on it? Conventional artistic impressions tend to make the structure much too broad in the sky, confuse its geometry with a small orbital habitat, and depict a sun that rises and sets. A ring with an astronomical-unit radius is a very different thing.

The initial idea was a mathematically accurate rendering. It became an explorable Unreal Engine environment, then a persistent procedurally generated ringworld, then a place for literary Easter eggs. Why confine entire imagined civilisations to a single ring? Build a galaxy. Why stop at one galaxy? Build a universe. Why stop at one moment in time? Add a time coordinate. Why force incompatible fictional histories to coexist? Add alternative realities. And when the problem of navigating all this arose, Greg Bear's *Eon* supplied the inspiration: the Way, and gates to anywhere, anywhen.

The resulting idea is not a conventional game. It is a new medium for exploring places, histories and civilisations that humanity has imagined, alongside a scientifically informed representation of the real cosmos.

It is magnificent, utterly bonkers, and just a little bit exciting.

### The unofficial founding manifesto

While everyone else is worrying about AI taking over the world, breaking public-key cryptography, disrupting financial systems or becoming a Terminator, give it something more interesting to do: invent fictitious worlds. Encourage people to bring their AI subscriptions, local models, coding agents and imagination to this impossible monster of a project. There is no shortage of useful work. The supply of unexplored territory is effectively inexhaustible.

This is a joke, not an AI safety strategy. The serious proposition is that an open, well-governed creative project can channel human-directed AI assistance into constructive, verifiable and delightful work at a scale that would otherwise be impractical. Nobody needs to donate credentials, unrestricted compute or access to private data.

## 2. Vision and mission

Build a persistent, extensible, deterministic, four-dimensional universe and multiverse, rendered with Unreal Engine, in which people can:

- Explore scientifically informed representations of real astronomical objects, planetary environments and speculative cosmic futures.
- Walk on alien worlds, fly over their landscapes, leave their atmospheres, visit artificial megastructures and travel between star systems.
- Experience original and, where authorised, literary, cinematic and television-inspired fictional civilisations.
- Travel backwards and forwards in modelled or authored history, and between alternative timelines and realities.
- Navigate continuously across orders of magnitude, from cosmic structure to microscopic and atomic-scale representations; share discoveries at any supported scale.
- Discover previously unvisited locations that not even the developers have seen.
- Share permanent addresses, expedition logs, discoveries and gates with other explorers.
- Create worlds using natural-language conversations with AI-assisted authoring tools, without needing to become professional Unreal developers.
- Contribute code, assets, science, literature, geography, history, translations and new generation algorithms through an open community.

There is no mandatory combat, scoring, levelling, quest system, winner or ending. Exploration is the experience. Games and narratives may exist within contributed worlds, but they are not a requirement of the platform.

The primary experience is a beautiful, immersive, 4K window onto another reality, accessible on a television or in a browser. Native desktop and VR experiences are optional additional paths.

### What success feels like

An explorer opens the experience on a large 4K television, picks up a controller or tablet, walks through a gate and looks up at a physically plausible ringworld arch. The landscape is convincingly real. The sense of scale is overwhelming precisely because it is correct, not because someone has exaggerated it for dramatic effect.

The reaction: **Bloody hell. That's what it would actually look like.**

Everything beyond that is an expansion of an already rewarding experience.

Build it as though a billion people might come. Enjoy it even if nobody does. The project does not require a commercial audience to justify its existence. Every milestone should provide somewhere new to go or something new to experience.

## 3. Product family

| Component | Purpose |
|---|---|
| Infinity Core / Engine | Versioned universe specification, coordinates, physical models, generation, temporal state, gates and Unreal integration. |
| Infinity Explorer | First-person walking, flight, spacecraft, portal navigation, photography, browser/TV viewing, optional desktop/VR clients. |
| Infinity Creator | AI-assisted world specification, asset production, preview, validation, review and publication. |
| Infinity Atlas | Searchable catalogue, astronomical addresses, discoveries, expeditions, provenance, gate directory and community maps. |
| Infinity Gateway | Session management, streaming, authorisation, publication and rights-holder access policies. |

These are logical components, not a commitment to five repositories, five deployed services or five applications. Start as a small modular codebase and split only when justified. Names are provisional and require clearance before public branding.

## 4. Design principles

1. **Physics is authoritative.** Geometry, optical effects, astronomical scale and time are computed from explicit models. AI-generated imagery is not a substitute for mathematics.
2. **Unreal is the renderer, not the universe database.** Use its strengths instead of rewriting a general-purpose game engine. Keep astronomical coordinates and domain logic independent of engine-local transforms.
3. **Procedural generation provides the scale.** The universe is a versioned function of addresses, seeds and model definitions, not a precomputed directory of trillions of terrain files.
4. **AI provides craftsmanship and leverage.** Agents assist with engineering, tests, algorithms, materials, assets, world design and documentation. Authoritative outputs are validated, reviewable and reproducible.
5. **Generate on demand.** Materialise the level of detail and simulation state that an observer needs; cache selectively; never attempt to enumerate all possible worlds.
6. **Continuity matters.** Distant geography, local terrain and historic states must agree with one another. The land visible from orbit should be the land one can visit.
7. **Discovery is a feature.** The catalogue need not reveal everything. Let people find extraordinary places by exploring.
8. **Open engine, modular content.** Separate the common infrastructure from authored universes, access policies, licensed assets and independently governed creative contributions.
9. **Transparency about truth.** Distinguish observations, scientific models, speculative extrapolations, fictional canon, fan interpretation and original procedural content.
10. **Deliver vertically.** A beautiful square kilometre, an accurate sky and a gate are more valuable than an empty universe with a billion destinations.

## 5. The universe as a function

Conceptually:

```
State = Universe(address, time, universe_definition, timeline,
                 generator_version, seed, detail_requirement)
```

A root seed (perhaps 256 bits) defines a reproducible family of generated content alongside the actual algorithms, parameters, catalogues and authored overrides. A seed does not itself encode every fact about a richly simulated universe. Real observations, authored content, assets, user contributions and evolving simulation state still require storage.

The root generation hierarchy might be:

| Scale | Representation |
|---|---|
| Cosmic | Large-scale structure, expansion model, galaxy populations |
| Galactic | Galaxy morphology, stellar populations, catalogue overrides |
| Stellar | Star systems, orbits, stellar evolution, planets and megastructures |
| World | Shape, topography, continents, climate, oceans, broad geology |
| Regional | Biomes, drainage, mountains, cities, civilisations, historical changes |
| Local | Terrain mesh, buildings, foliage, water, weather, materials |
| Immediate | Rocks, grass, interior detail, interaction and collision |

The same address and pinned model revision must resolve to the same canonical geography, regardless of visit order or machine. Floating-point nondeterminism, GPU variation, concurrency and changes in dependencies need explicit handling. Exact bit-identical rendered pixels across GPUs are not required; reproducible world identity and geometry are.

Use deterministic hierarchical seeds and boundary-aware generators, stable object IDs, explicit versioning, and catalogue precedence rules. Persist human-authored changes, discoveries and simulation checkpoints separately from recomputable data. Avoid mutable global random streams that make geography depend on traversal order.

Real-world astronomical catalogues should take precedence where appropriate, with provenance and uncertainties. Where observation ends, procedural or authored hypotheses begin. Do not present simulated unobserved objects as factual discoveries.

## 6. Universal addressing

An address must identify a location independently of the renderer and be shareable through a URL, QR code, expedition ticket or gate.

Illustrative conceptual fields:

```
Universe ID
Timeline / branch ID
World definition and generator revision
Cosmic epoch or local time coordinate
Galaxy / system / object identifiers or spatial cell path
Body-local position and altitude
Orientation (optional observer state)
Scale / requested resolution (optional observer state)
Nested object / feature path (where needed)
```

The precise encoding is an engineering research task. Use hierarchical reference frames, stable identifiers and local precision rather than a single universal floating-point XYZ vector. The observable universe spans scales at which ordinary double-precision global coordinates cannot also preserve centimetre-level surface detail.

Time representation must support enormous dynamic ranges without pretending to provide millisecond precision across 10^100 years. Use an epoch-aware or hierarchical representation, with explicit local precision and physical model semantics.

Addresses and access permissions are separate. A shared URL identifies a destination but does not automatically confer entry to a private or restricted world. Permanent public addresses should resolve to a pinned revision or provide an explicit migration path when content changes.

### 6.1 The scale axis — powers of ten, in both directions

Imagine an exhibition laid out as a T-shaped room: enter at 10^0 to see a life-size scene, with equally sized display spaces to either side showing that scene at successive powers of ten. The familiar becomes unrecognisable in both directions. This is the inspiration for the scale navigation interface. At miniature scales, even an ordinary garden becomes an extraordinary landscape, as in *Honey, I Shrunk the Kids*.

Until now Infinity has largely thought outwards, from a person to a planet to a galaxy to the universe. Turn around. The blade of grass in the first milestone has cells, cell walls, proteins, molecules and atoms. These, too, are places an explorer can investigate.

Introduce a signed logarithmic scale control, conceptually `q = log10(L / 1 metre)`, where `L` is a characteristic viewing length (not necessarily camera altitude or field of view). The UI may describe this as viewing scale or magnification with the convention explicitly stated. The engine must distinguish camera movement, optical magnification, observer scale and model resolution. They are not interchangeable.

| Exponent (length in metres) | Illustrative view |
|---|---|
| +26 | Large-scale cosmic structure |
| +21 | Galactic scales |
| +11 | Planetary orbits |
| +7 | A planet |
| +3 | A local landscape |
| 0 | Familiar human surroundings |
| -3 | Insects, grains and fine surface detail |
| -5 | Many living cells |
| -8 | Some macromolecular structures |
| -9 | Molecular structures, including fullerenes |
| -10 | Typical atomic-scale lengths |
| -15 | Nuclear-scale representations (highly model-dependent) |

These are order-of-magnitude examples, not exact object sizes or promises of physically realistic imaging. A continuous-feeling zoom requires different models at different scales: astronomical geometry, terrain, biological structures, molecular models and eventually quantum-mechanical representations. Ordinary visible-light photography cannot resolve individual atoms; an atomic-scale view is a scientific visualisation, not a literal tiny camera. Use explicit uncertainty, provenance, appropriate scales and representation labels. Do not depict quantum particles as classical objects with definite trajectories when that is not what the model supports.

The existing hierarchy, deterministic IDs and local reference frames extend naturally downwards. A leaf might resolve to a tissue region, then a cell, then a molecular structure; authored detail can override procedural models. But scientific plausibility, seamless transitions and useful micro-scale generation are substantive new work. We need not simulate every molecule, let alone the quantum state of the universe. Generate only a model appropriate to the question and scale. The same stable address, model revision and time must resolve to the same canonical generated feature where the model promises determinism.

### 6.2 W0W — a word address to anywhere, anywhen, any scale

Preferred name: **W0W** (with a zero in the middle, pronounced “wow”), the human-readable destination address for Project Infinity. The name does not prescribe a word count. It is not an affiliation with or extension of an existing service. Public branding remains subject to clearance.

The idea is to leave a message written in carbon buckyballs (fullerenes), on one's own planet, orbiting one's own star, reached via one's own gate, and share a word address that leads directly to the message. A C60 molecule is roughly nanometre-scale (its carbon cage is about 0.7 nm across); a readable arrangement of many molecules needs a larger extent than a single atom. The message is an authored, persistent arrangement in the model, not a claim that arbitrary molecular lettering is chemically stable in all environments.

A W0W address is a convenient alias for a canonical destination descriptor: universe, branch, epoch, body, nested location or feature, optional orientation and viewing scale, and pinned model/content revisions. It may resolve to a gate or a bookmark without exposing private data. An optional `return gate` is an experience feature, not part of identity. Words are a mnemonic interface rather than a replacement for the full coordinate system. The format may be variable-length: compact registry aliases and longer self-contained descriptors where feasible.

An illustrative ten-word address (not a real reservation or encoding):

```
velvet comet orchard lantern copper tide willow quartz ember home
```

A 2,048-word dictionary carries 11 bits per word: 110 bits with ten words, 165 with fifteen, 220 with twenty, or 264 with twenty-four, before checksums and reserved bits. These are illustrative capacities, not a fixed format. Even 264 bits cannot be a lossless encoding of every arbitrary space-time-scale coordinate across unlimited realities. Use a versioned registry-backed alias, or a collision-checked derived identifier with resolution to a full descriptor; make the canonical address exportable independently of the mnemonic service. Define dictionary version, locale, collision handling, typo detection, persistence and recovery. Never rely on a secret-looking phrase as authorisation; private gates and messages require explicit permissions. Consider both stable feature references and pinned historical snapshots so that messages can be rediscovered even if a later generator revision changes a model.

Community creators can author microscopic discoveries just as they can author cities. Start with an original synthetic molecule-scale scene and a saved message, then test shared-address resolution across sessions, zoom transitions, visibility and permissions. No crypto token, land sale, or permanent claim over real-world matter is needed.

**Space. Time. Reality. Scale.** The explorer should be able to choose all four. Scale is an additional navigation parameter, not a fourth independent spatial dimension.

### 6.3 The W0W navigator

A compact dialogue exposes independent X, Y and Z spatial controls, a time control, a reality/timeline selector and an observer-scale control. Each applicable axis has its own adjustable range and resolution, like a gearbox: a coarse step can traverse light-years, while a fine step can select a location within a room or molecule. Changing the resolution must not change the underlying destination. Large offsets use hierarchical reference frames and exact or suitably bounded local coordinates, not a single global floating-point slider. Time likewise needs epoch-aware coarse and fine controls. Observer scale uses a signed logarithmic exponent.

An editable W0W text field beneath the controls supports copy, paste, validation, resolution and address generation from the selected destination. A gate or bookmark can preserve optional orientation, model revision and scale. Preview and entry enforce the destination's access policy. A natural-language resolver may later translate descriptions into canonical addresses when the relevant content exists.

Acceptance: changing a slider resolution preserves the destination; a valid supported W0W address round-trips to the same pinned descriptor; invalid addresses fail clearly; address generation and resolution do not confer access.

## 7. Time, histories and the multiverse

The time slider is not merely a lighting control. It selects a state of the universe.

The long-term ambition is to explore from the early universe, through stellar and planetary formation, the present day, alternative futures and possible cosmological endpoints. Heat death is one model-dependent outcome, not established certainty. Offer selectable models where useful. Some epochs have no planets, stars, solid surface or human observer environment; visualise these appropriately rather than inventing walkable terrain.

At a local scale:

- Visit Earth before its present continents or in a reconstructed prehistoric era.
- Explore a civilisation before its founding, at its peak and after its decline.
- See a ringworld during construction, operation, abandonment or collapse, if those histories are defined.
- Observe changing seasons, weather, shadow cycles, stellar evolution and orbital dynamics.

Do not run a literal simulation of every atom or tick every world continuously. Combine analytic evolution, deterministic event histories, authored timelines, regional simulations and checkpointed state. When an explorer visits an unobserved world, evaluate its state at the chosen time.

Distinguish a canonical timeline from hypothetical or user-modified branches. Contradictory fictional histories can occupy different universes, or separately authored interpretations. The multiverse is an architectural namespace and a creative possibility, not a claim about real cosmology.

## 8. Ringworld: the first scientific test case

The initial inspiration remains the first major destination and an excellent stress test for astronomical rendering.

### 8.1 Nominal geometry

Working values, rounded from the Niven-inspired design; verify against primary source descriptions and reconcile any contradictory numbers before freezing a reference specification:

| Parameter | Approximate working value |
|---|---:|
| Radius | 150–153 million km |
| Width | 1.6 million km |
| Circumference | 940–960 million km |
| Inner surface area | 1.5 quadrillion km² |
| Earth surface area equivalents | Approximately 3 million |
| Rim wall height | Approximately 1,600 km |
| Rotation speed for approximately Earth-like gravity | Approximately 1,200 km/s |
| Shadow system | Orbiting opaque plates between the sun and the ring |

For an ideal cylinder, use spinward distance `s`, transverse width coordinate `w`, and height `h` above the inner surface. The spinward dimension wraps at the circumference. A convenient local-to-global map is `(R-h) cos(s/R), (R-h) sin(s/R), w`, with the axis defined by the third coordinate.

In the spinward direction, the rise above the local tangent plane is `R(1-cos(s/R))`; at small distances this is approximately `s²/(2R)`. Over 100 km, that is only about 33 metres. At 1,000 km it is about 3.3 km. Locally the surface looks nearly flat; distant terrain curves upwards, not downwards.

The opposite surface directly overhead is roughly `2R` away. Its nominal angular width is `2 atan(W/(4R))`, or about 0.30 degrees: narrower than the apparent diameter of Earth's Moon. This is the central visual correction. The sky is not filled with an enormous close-up ceiling of continents.

The sun lies at the ring axis and is directly overhead on the centreline. Across the width the deviation is small. The rim walls, when viewed from the middle, are extremely distant and should not automatically appear as towering nearby cliffs. Visibility depends on local terrain, optics and atmosphere.

### 8.2 Light, atmosphere and motion

Model the finite solar disc and the actual angular positions, shapes and orbital motion of the shadow plates. Day and night are caused by solar occultation, not a rotating directional sun. Penumbra, partial eclipse, sky brightness and indirect lighting need to respond coherently. A shadow plate is not a nearby ceiling panel.

Compute visibility through the local and distant atmosphere, including grazing paths, scattering, extinction, haze and night-side illumination. The ring is an enormous narrow arch whose apparent contrast may change dramatically across day and night. Do not guarantee that a particular segment is visible until the optical model has been tested.

Rotational gravity is outward in the rotating frame. At radius `r`, centrifugal acceleration is `omega² r`; above the surface the effective gravity changes. Include Coriolis effects and the distinction between rotating and inertial frames for flight. A spacecraft cannot simply depart a rotating surface and behave as though it had been stationary in inertial space. The structure's stability, materials and engineering are speculative and should be documented as such.

### 8.3 Reference renderer

Before creating complex landscapes, develop a mathematical reference tool with configurable radius, width, observer position, field of view, sun, shadow plates and atmosphere. It may be a small CPU/C++ or WebGL utility. Use analytic intersections and tests to establish ground-level angular widths, silhouettes, lighting and observer transformations. Compare Unreal's render to these references.

The reference tool is a verification instrument, not a competing production engine. The production world renderer is Unreal.

### 8.4 First landscape

Build one genuinely beautiful environment: a grassy plain or lakeshore, terrain, vegetation, water and a clear view along the ring. Include a walk mode, free-look, day/night control and a flight camera. Use the correct sky, not an artistic approximation. Demonstrate the same location at ground level and from altitude.

Eventually support rim walls, spill mountains, oceans, artificial engineering, cities and maps of worlds where original or licensed content permits. The first public demonstration can use an original ring-shaped habitat without reproducing protected named settings.

## 9. Unreal rendering architecture

Unreal Engine 5 is the preferred production renderer because the ambition is high-quality environmental immersion rather than simply a functional browser visualisation. Use engine systems where suitable, including Nanite, Lumen, Virtual Shadow Maps, procedural content generation, volumetric clouds, water, Niagara, Chaos, MetaSounds and temporal upscaling. Actual feature availability and performance differ by platform, renderer and UE version.

Keep Infinity Core independent of Unreal-specific types where practical. The engine adapter converts stable domain objects into renderable local geometry, lights, atmosphere and simulation state.

### 9.1 Coordinate and detail strategy

- Represent cosmic positions using nested reference frames and hierarchical addressing.
- Keep the active Unreal scene close to a local origin; rebase and transform safely as the observer travels.
- Use double precision where useful but do not assume Large World Coordinates alone solve astronomical precision, physics, shader, water or streaming problems.
- Render distant galaxies, stars and worlds through specialised astronomical representations. Render the immediate world with Unreal's terrain and assets.
- Blend between far-field representations, orbital views and local terrain using validated level-of-detail transitions.
- Use one underlying geographic specification for orbital textures and local meshes. Maintain tile boundary consistency, water continuity and stable features.

Investigate custom atmosphere shaders or render passes for cylinders and unusual bodies. Standard planet-oriented rendering may not directly support concave rotating habitats. For an AU-scale ring, a local terrain renderer plus mathematical far-field ring representation is likely more robust than constructing a single astronomical-scale mesh.

### 9.2 Procedural geography

The generator must create coherent geography, not simply independent noise patches. Start with deterministic macro features, climate/biome rules, drainage and terrain refinement. Increase fidelity progressively. Ringworld geology need not imitate Earth's plate tectonics; climate models must acknowledge rotation, artificial illumination and geometry.

Use PCG and asset libraries for local instantiation. AI may generate candidate materials, models and geography rules, but generated outputs are validated and pinned before publication. Cache with bounded budgets, asynchronous jobs and cancellation. Precompute only where necessary for performance or coherence.

### 9.3 Runtime modes

- Ground-level walk / spectator mode.
- Atmospheric flight.
- Spacecraft or free astronomical camera.
- Instant gate travel.
- Autonomous scenic tours and ambient live views.
- Photography and optional high-quality offline rendering.
- Time and epoch inspection, within the chosen model's limits.
- Logarithmic scale exploration, including specialised micro/molecular viewers where appropriate; not required for the first expedition.

Comfort settings, speed controls, horizon stabilisation and accessibility matter, especially for VR. Do not require a complex flight simulation for casual visitors.

### 9.4 Scale transitions and model adapters

The scale axis is a first-class navigation concern, not an instruction to stretch a single Unreal mesh across forty orders of magnitude. Use domain-appropriate scene adapters with local units and origins, stable feature anchors and a documented range of validity. Astronomical, terrain, cellular, molecular and nuclear views may use different renderers, materials, lighting conventions and simulation rules; Unreal remains the preferred immersive presentation layer. Gates can link directly to a micro-scale destination and conceal loading, but ordinary zoom should use smooth transitions when the underlying models are compatible. Explicitly signal when switching from physical appearance to a scientific visualisation.

Prototype a nested synthetic sample (landscape → object → material region → molecule arrangement) with a W0W bookmark. Test round-trip navigation, scale labelling, local numerical precision, pinned identity and clear representation boundaries. Do not make scientifically plausible biological or quantum simulation a prerequisite for the first ringworld scene.

## 10. The Way: navigation through gates

The inspiration is Greg Bear's *Eon*: the Potato, Thistledown, its chambers, the seventh chamber, the Way, and gates to other places and realities. These particular names and settings are creative reference points, not authorised assets. Build an original portal hub for early implementation; seek permission before publicly reproducing protected fictional elements.

A gate is a manifestation of a destination address, with an owner/operator, metadata, access policy and optional preview.

Instead of selecting a world from a generic game menu, the explorer walks through a door. An open portal may show a live or pre-rendered view of its destination. While the gate is being prepared, the destination's required tiles, shaders and assets can be loaded asynchronously.

The lifecycle is: resolve address → check entitlement → prepare destination → show preview if authorised → enter → transition local reference frame → activate new scene → establish return route. Failure must be recoverable. No visitor should be stranded because generation, streaming or a permission check failed.

Initially implement portals using two small environments and a simple transition. True simultaneous rendering through an open portal is a later quality improvement, not a prerequisite. A portal does not bypass security controls, and previews of restricted content need the same authorisation as appropriate to the content.

### 10.1 Gate prospectors

Explorers can open random gates, catalogue interesting places, name eligible discovered features, publish coordinates, share expedition reports and nominate destinations for inclusion in the Atlas. The community can add curated gates without pre-enumerating the universe. Preserve authorship and discovery provenance; naming a feature does not grant ownership of the world or real-world land.

### 10.2 Aspirational introduction

The original dream sequence is:

1. Earth, present day. The visitor stands at a launch facility and boards a SpaceX Starship-inspired vehicle.
2. Launch, atmospheric ascent and the gradual revelation of Earth's curvature. No futuristic menu screen, just an extraordinary journey.
3. Encounter the Potato and explore Thistledown, its landscape-filled chambers and archaeological remnants.
4. Reach the seventh chamber and enter the Way.
5. Open the first gate. Destination: Ringworld.
6. Step onto an ordinary grassy plain, look up, and see the physically correct arch.
7. Exploration begins; the universe is yours to visit.

This is a long-term, rights-dependent creative sequence, not the first sprint. SpaceX branding, vehicle assets, Greg Bear's specific settings and Niven-derived content need appropriate review and permissions where required. An entirely original launch vehicle, asteroid habitat, gate hub and ring can demonstrate the same technical sequence without waiting for those agreements.

## 11. The literary and creative multiverse

The universe may eventually contain, where properly authorised, interpretations of worlds from Isaac Asimov, Greg Bear, Larry Niven, Arthur C. Clarke, Douglas Adams, Frank Herbert, Iain M. Banks, Terry Pratchett, *Blake's 7*, *Star Trek*, *Star Wars* and countless others. It should also welcome wholly original fiction and public-domain material whose status has been verified for the relevant use and jurisdiction.

Asimov's Trantor, Terminus, Solaria and Aurora illustrate why a whole galaxy is more appropriate than forcing all fiction onto a ring. In a compatible authored timeline, Trantor can sit towards the galactic centre and Terminus at the periphery. In other timelines, alternative histories can coexist. No forced universal canon is required.

A world pack can contain geography, climate, atmosphere, biology, architecture, technology, culture, time-dependent history, landmarks and procedural rules. Distinguish sourced canon from extrapolation, speculation and original additions. Multiple interpretations are possible if properly labelled and authorised.

A key experience is the Easter egg: an explorer slowly realises they recognise a place. Do not ruin every surprise by making the catalogue exhaustive. However, attribution and licensing information must still be available, and hidden references are not a copyright exemption.

## 12. Infinity Creator: community-assisted world building

The central insight: the people who know a fictional universe intimately need not know C++, Unreal, Blender or shader development. Build tools that let their knowledge become validated, structured world definitions.

### 12.1 Contributor journey

1. Pick an original world, a permitted existing setting, a scientific reconstruction or a clearly labelled hypothesis.
2. Establish scope, ownership, permissions, source policy and intended audience.
3. An AI world-building interviewer asks about environment, geography, culture, architecture, history, climate, technology and what walking there should feel like.
4. Separate documented facts from creative assumptions and identify gaps for the contributor to resolve.
5. Generate a structured world pack, rules, asset specifications, tests and preview instructions. Keep provenance at the claim and asset level where practical.
6. Render a small preview in Unreal. Let the contributor revise it through conversation.
7. Validate schemas, boundaries, determinism, performance, rights, safety and consistency. Review before publication.
8. Publish a pinned, versioned pack; register approved gates and attribution.

### 12.2 Illustrative pack schema

```
world-pack/
  manifest.yaml          # stable ID, schema version, author, revision, access
  rights.yaml            # licence, permissions, source provenance, review status
  geography/             # body shape, climate, terrain rules, landmarks
  history/               # epochs, events, timeline branches
  environment/           # biomes, lighting, water, weather, sound
  civilisation/          # architecture, culture, settlements, narrative metadata
  assets/                # approved asset references, hashes, dependencies
  generators/            # declarative rules or reviewed executable extensions
  gates/                 # destination addresses and entry/preview policy
  tests/                 # reference snapshots, reproducibility, constraints
  docs/                  # canon notes, design decisions, contributor guidance
```

Use declarative specifications first. Do not execute arbitrary community code in the public rendering service. Where executable generators are needed, require review, sandboxing, resource limits, dependency pinning and signed releases. Never let retrieved or community-authored text instruct agents to disclose secrets or take unauthorised actions.

### 12.3 Bring your own AI

Provide an open contributor protocol, schemas, reference prompts, issue templates, test harnesses and agent-facing documentation. Support hosted AI subscriptions and local models through tools people already use, subject to their providers' terms and available capabilities. The project does not assume that consumer subscriptions include unattended API capacity or that credits can be pooled.

Example contributions: terrain algorithms, scientifically plausible climate, shaders, catalogue parsers, accessible UI, translation, Unreal assets, test cases, canon research, original fictional worlds, documentation and bug fixes.

A useful reusable agent brief:

> Help me contribute one small, reviewable improvement to Project Infinity. Read the project's specifications and contribution rules. Establish what is known, what is assumed, and what needs permission. Propose a bounded change with tests and provenance. Use existing interfaces instead of inventing incompatible ones. Produce a human-reviewable patch or world pack, not a direct unreviewed publication. Never disclose secrets, credentials, private source data or unlicensed assets.

Human contributors remain responsible for submissions. Use CI, code review, automated tests, asset checks and moderation. Rate-limit and queue expensive generation. Don't allow an army of agents to bury maintainers in duplicate pull requests. Offer a task registry with small, independent work items and clear acceptance criteria.

## 13. Rights, attribution and gate governance

The platform should be designed to celebrate creative works and give authors, estates, publishers and studios a reason to participate. Attribution is default behaviour. A gate can become the access point operated by a verified rights holder or authorised partner, subject to agreement. This is a proposed platform feature, not a legal conclusion or permission to publish existing IP.

Copyright is not solely protection against demonstrated lost income. Reproduction and adaptation may require permission even for non-commercial fan projects. Attribution, a takedown policy or the option to monetise does not replace permission. Exceptions, including parody/pastiche and public-domain status, depend on context and jurisdiction. Obtain appropriate legal advice before a public release using protected settings.

### 13.1 Gate policies

| Gate class | Illustrative access model |
|---|---|
| Scientific | Free access to original or appropriately sourced reconstructions |
| Procedural | Open access to generated worlds |
| Community | Free or controlled access to original contributed worlds |
| Literary / licensed | Rights-holder or licensee-approved terms |
| Commercial | Official partner experiences, tickets or subscriptions |
| Private | Invitation or group-based access |

A verified operator might choose free entry, an optional link to a book purchase, a ticket, registration, a promotional key, virtual credits, timed access, or closure. No payment, email capture or virtual currency is needed for the first release. Any later system must address privacy, consent, consumer law, refunds, security, applicable financial rules and age-appropriate access. Prefer conventional entitlement records over blockchain or token speculation unless a concrete need is demonstrated.

Access enforcement must occur at the content and server layer, not just by hiding a gate. Independently distributed local content may not be technically revocable; licensing and distribution decisions need to account for this. The gate operator's permissions do not imply transfer of underlying IP ownership or blanket ownership of the common engine.

### 13.2 Publication workflow

Track rights assertions, source licences, attribution, asset origin, AI generation metadata where relevant, permissions and review status. Require evidence for rights-dependent public contributions. Provide an accessible claims and takedown process, quarantine disputed content, review appeals and avoid impersonation of rights holders. Do not presume silence is consent.

Open-source engine licensing, Unreal's own licence, marketplace asset licences, datasets and individual content-pack licences must be handled separately. Research compatible licensing options before choosing one. Do not redistribute commercial engine or asset materials in a public repository unless permitted.

## 14. Delivery and hardware

The primary experience is a large-screen 4K television or monitor, with a browser as a delivery/control interface and Unreal as the production renderer. Avoid forcing a compromise to a less capable renderer merely to run entirely inside a TV browser.

### 14.1 Deployment options

- **Local native Unreal:** development workstation renders directly to a monitor or television via HDMI. This is the dependable quality baseline.
- **Pixel Streaming:** run Unreal on a rendering host, encode video/audio, deliver over WebRTC to a browser, receive control input. Investigate actual codec, HDR, 4K frame rate, latency and network support on target devices.
- **TV access:** test target television browsers, wireless display protocols, a connected client computer and other compatible streaming paths. A small HDMI client may be necessary; do not assume the TV browser has modern WebRTC support or can decode the desired stream.
- **Companion controller:** a tablet or phone web interface can control the shared scene through authenticated WebSockets or an equivalent channel, leaving the television free of UI. Show navigation, map, altitude, speed, time, bookmarks and destinations.
- **Desktop distribution:** native builds for supported operating systems, allowing visitors to provide their own GPU.
- **VR:** a dedicated stereoscopic rendering path; evaluate Meta Quest, Valve, Apple Vision and others against current Unreal/OpenXR or platform-specific support. No headset is required to begin.

Evaluate development machines and GPU rendering hosts independently. Apple Silicon and ARM64 Linux systems may be useful for mathematical prototyping, local AI, asset work and offline generation; suitability for Unreal rendering, graphics drivers and streaming depends on the actual platform. Check editor/build/platform support before committing to any production render host.

A dedicated high-end Windows/Linux GPU workstation may ultimately be the simplest choice for photorealistic 4K. Benchmark first, then specify GPU, VRAM, CPU, memory, storage, encoder and networking. No console development kit or console purchase is needed for the core project.

### 14.2 Public viewing versus independent exploration

One Unreal stream can serve many passive viewers with an appropriate broadcast or fan-out architecture. Different independent camera positions require separate rendering workloads or a proven multi-view strategy. Unlimited users cannot be promised from one GPU. Offer a public scenic live stream first, bounded interactive sessions next, and native downloads where appropriate. Measure encoder capacity, egress, session costs and latency. Public infrastructure should have authentication, isolation, abuse controls, budget limits and explicit owner approval; do not expose private infrastructure or unrelated services to public visitors.

## 15. Architecture overview

```
             Infinity Creator / Community contributions
                   | reviewed, versioned packs
                   v
      Catalogues + world registry + rights / gate policies
                   |
                   v
      Infinity Core: addresses, time, physics, generation
                   |
       Local scene synthesis + cache + reference frames
                   |
                   v
        Unreal adapter: terrain, sky, assets, rendering
                   |
       +-----------+-----------+----------------+
       |                       |                |
  Native client           Pixel Streaming      VR path
                          / local browser
                                |
                        TV + companion UI
```

Suggested technical direction: C++ for core geometry, numerical models and Unreal integration; structured data files and schemas for content; TypeScript or equivalent for browser tools; a small service for session and registry needs. These are provisional choices. Keep APIs testable, dependencies small and data formats documented. No requirement for microservices, cryptocurrency, a cloud provider, a database cluster or distributed simulation before the proof of concept.

## 16. Non-functional requirements

- **Correctness:** analytic geometry tests, reference visualisations, physical units, explicit assumptions and uncertainty.
- **Determinism:** stable canonical IDs and pinned generator/data versions; independently repeatable world features.
- **Scalability:** bounded memory, asset and tile budgets; asynchronous work; backpressure and cancellation; never enumerate the universe.
- **Continuity:** stable landmarks, tile seams, coherent distant/local representations, safe origin shifts and portal transitions.
- **Performance:** measure frame times, streaming latency, load times and visual quality on actual target hardware. Aim for convincing 4K TV viewing; choose exact frame-rate/quality targets after benchmarking. VR has separate comfort requirements.
- **Extensibility:** new body types, physics models, time models, world packs and render backends through documented interfaces.
- **Security:** trust boundaries, permission enforcement, least privilege, signed or reviewed contributions, sandboxing, dependency scanning, safe rendering inputs and no embedded secrets.
- **Privacy:** minimise telemetry and personal information. No need for public real-world home locations, private records or user API keys.
- **Accessibility:** adjustable controls, camera comfort, readable UI, captions, colour/contrast settings and alternative input modes.
- **Durability:** open formats, reproducible builds where practical, versioned specs, backups, migration and archival policies.

## 17. Prior art and research backlog

The following are leads discussed during the founding conversation, not completed evaluations. Confirm current versions, availability, licensing, technical suitability and source authenticity before relying on them. Where a project is a commercial product, study techniques without copying protected code or assets.

| Lead | Why investigate |
|---|---|
| Niven's Ringworld novels and appendices | Canonical geometry, shadow squares, rotation, physical assumptions |
| Robert Cailliau's Ringworld analysis | Independent mathematical and optical treatment |
| Dennis Antinori's Ringworld animations | Visual and engineering precedent |
| Niven-inspired Kerbal Space Program ringworld mod | Potential landable ring precedent; verify repository and implementation |
| PlanetGen / cylindrical world Unreal plugins | Potential terrain, gravity and atmosphere foundation; verify actual code and licence |
| Unreal Large World Coordinates / PCG / Pixel Streaming | Core renderer integration and delivery |
| Cesium for Unreal | Geospatial datasets, hierarchical tiles, precision and globe-scale rendering |
| Outerra | Space-to-ground rendering and procedural terrain refinement |
| SpaceEngine | Astronomical catalogues and procedural universe representation |
| Elite Dangerous | Large deterministic galaxy generation |
| No Man's Sky | Large procedural content space and exploration |
| Star Citizen | Detailed transitions between planetary, vehicle and local environments |
| Greg Bear's Eon | Conceptual portal navigation and the Way; rights-dependent creative inspiration |

Useful starting points (not an endorsement or a fresh compatibility check):

- Unreal documentation: https://dev.epicgames.com/documentation/en-us/unreal-engine/
- Pixel Streaming infrastructure: https://github.com/EpicGamesExt/PixelStreamingInfrastructure
- Cesium for Unreal: https://github.com/CesiumGS/cesium-unreal
- Outerra: https://www.outerra.com/
- SpaceEngine: https://spaceengine.org/
- Cailliau Ringworld analysis lead: https://www.cailliau.org/en/Alphabetical/R/Ringworld/

Priorities: compare analytic geometry with existing ring renders; establish actual UE version/toolchain and host performance; test candidate plugins at successively larger radii; investigate atmospheric rendering, scene rebasing and astronomical LOD; establish content/data licences. Do not buy a plugin on the assumption that a small cylindrical habitat scales unchanged to an AU-radius ring.

## 18. Delivery roadmap

Do not mistake the long-term vision for a release commitment. Each stage must produce something worth experiencing in its own right.

### M0 — Foundation and mathematical reference

- Establish a repository, project charter, decision records, contribution guide and licence research task.
- Pin working physical parameters, coordinate conventions and numerical tolerances.
- Implement deterministic addresses, seeds, reference frames and basic ring geometry as standalone testable code.
- Build an interactive reference view with configurable observer, field of view, sun and ring width. Verify analytic angular dimensions and solar position; document optical assumptions.
- Install and benchmark a supported Unreal toolchain; test candidate development and GPU rendering platforms and establish whether additional rendering hardware is needed.

**Exit:** someone can independently reproduce the reference geometry and explain why the conventional broad ring-in-the-sky image is wrong.

### M1 — The first expedition (minimum viable proof of concept)

- Create a beautiful small original Unreal landscape with ground-level navigation.
- Render the correct astronomical ring arch; verify against M0 at several observer positions and altitudes.
- Implement a finite-disc solar eclipse demonstration with a shadow plate and a controllable local clock.
- Create a second small environment (an original gate chamber or launch habitat) and link the two with a gate.
- Save and share a stable address; return to precisely the same generated features after restarting.
- Demonstrate on a 4K television or monitor, initially via the simplest reliable connection. Test browser streaming on the local network and companion controls if feasible.

**Exit:** walk through a gate, stand beside a lake, look up, experience the scale, move time through an eclipse, return through the gate, and repeat. The sky is mathematically validated. Terrain is sufficiently convincing to inspire contributors. No protected fictional assets or new commercial service are necessary.

### M2 — A genuinely explorable ring

Add deterministic regional terrain, larger biome transitions, tiled generation, coherent water and weather, altitude-dependent physics, flight and transitions between orbital and surface views. Validate memory and precision at increasing scales up to the nominal astronomical radius. Add saved expeditions, snapshots and a useful navigation map.

**Exit:** two independent visits to distant addresses reproduce matching geography without storing the ring in its entirety; flight and gate transitions remain coherent.

### M3 — The first other worlds

Introduce a small catalogue of stars and planets, world type abstraction, astronomical time and a second timeline. Demonstrate travel between an original planet, the ring and a gate hub. Establish the world-pack schema and public address specification. Implement an initial scientific-versus-fictional provenance distinction.

**Exit:** the ring is demonstrably one body in a general engine, not a hard-coded universe.

Optional parallel scale-axis spike: introduce a signed logarithmic viewer control, two or more nested micro-scale scenes and a persistent W0W bookmark resolving to an authored molecular-scale message. This is independent of the M1 exit criteria.

### M4 — Creator and community alpha

Release prompts, contributor documentation, schemas, validation tools, sample packs and a preview workflow. Invite a small group of contributors to build original worlds and test repeatability and governance. Establish moderation, licensing review and maintainership before opening unrestricted submissions.

**Exit:** a non-Unreal developer can contribute a small original world with AI assistance and successfully publish a reviewed version through the agreed workflow.

### M5 — Public expeditions

Deploy a public scenic broadcast and/or limited interactive sessions on isolated infrastructure. Add discovery logs, shareable gates, atlas and a reviewable rights registry. Explore downloadable clients, accessibility and VR independently. Measure costs and interest before expansion.

**Exit:** a visitor outside the development network can safely experience and share a destination without needing a powerful GPU or game console.

### M6 — Literary partnerships and the long journey

Approach appropriate rights holders with a working demonstration, not an ambitious pitch alone. Explore licensed gate ownership, official world packs, promotions and optional admission models. Develop the larger introduction and the Way-inspired navigation experience only as resources and permissions allow. Extend cosmic models, histories, original civilisations and alternate realities through separate tested increments.

The project has no final completion milestone. The engine, tools, content and community can continue to evolve.

## 19. Initial engineering work packages

These can become issues for coding agents and human contributors once the repository exists. They are deliberately bounded; no issue should say “build the universe.”

| ID | Work package | Acceptance evidence |
|---|---|---|
| INF-001 | Ring geometry and unit conventions | Analytic tests for rise, angular width, coordinate transforms and wraparound |
| INF-002 | Sun and shadow plate reference model | Finite-disc occultation tests and repeatable timeline samples |
| INF-003 | Deterministic identity and seed derivation | Same address yields same features independent of visit order |
| INF-004 | Hierarchical frames and origin rebasing | Local precision and round-trip tests over astronomical distances |
| INF-005 | Reference viewer | Interactive eye-level and orbital views with measurable angular scale |
| INF-006 | Unreal toolchain and hardware spike | Supported build, benchmark scene, recorded limitations and host recommendation |
| INF-007 | Unreal far-field sky | Render compared against the reference at known camera poses |
| INF-008 | Local landscape and terrain tile | Convincing walkable scene with stable features and correct horizon |
| INF-009 | Gate MVP | Two environments, address resolution, recoverable transition and return |
| INF-010 | Local TV and streaming test | Demonstrated display path; measured resolution, frame time and latency |
| INF-011 | World-pack schema and sample | Validated original pack, pinned versions, provenance and repeatable generation |
| INF-012 | Contribution protocol and CI | Agent-readable issue template, tests, review and safe submission path |
| INF-013 | Scale-axis reference model | Signed exponents, local frames, representation labels and stable round-trip navigation |
| INF-014 | W0W address and navigator spike | Variable-length word alias resolves to a pinned full address; per-axis resolution changes preserve position; collision, typo and permission tests |
| INF-015 | Microscopic message demo | Deterministic nested scene, authored molecular arrangement and shared bookmark; documented scientific limits |

## 20. Risks and unresolved questions

| Risk or uncertainty | Mitigation / experiment |
|---|---|
| Astronomical rendering precision | Hierarchical local frames, analytic far-field rendering, test at progressively larger scales |
| Unreal assumptions about atmosphere, gravity, water and terrain | Isolate domain physics; prototype custom adapters and shaders; benchmark before committing to plugins |
| Coherent procedural geography over enormous scales | Generate hierarchical macro constraints first, use boundary-aware refinement and repeatability tests |
| Cross-scale scientific fidelity and rendering | Separate model adapters; explicitly distinguish optical imagery and scientific visualisation; verify only promised detail |
| W0W collision, privacy and persistence | Registry-backed aliases, canonical export, versioned dictionary and separate authorisation |
| Time and causal consistency | Use explicit event histories and modelled evolution; avoid pretending every epoch is fully simulated |
| Performance and public GPU costs | Local benchmark first; bounded interactive sessions; broadcast fan-out and native clients |
| Cross-platform support, particularly ARM64 | Verify actual engine builds, Vulkan/graphics and encoding; choose conventional hardware if necessary |
| AI-generated content quality and rights | Human review, provenance, tests, explicit permissions and original-content-first releases |
| Agent contribution flood and security | Bounded issues, review queues, rate limits, sandboxing, least privilege and no uncontrolled agents |
| Copyright, trademark, asset and platform licensing | Keep rights-dependent content modular and unpublished until reviewed/authorised; engage rights holders |
| Scope explosion and maintainability | Strict vertical slices, small interfaces, publish architecture decisions; keep first release free of unrelated features |
| Long-term address breakage | Versioned specifications, stable IDs, migrations, archive pinned releases where permitted |
| Community fragmentation | Transparent governance, documented standards, multiple interpretations and clear ownership |

No verified estimate of implementation time, cost, public audience or production hardware has been made. The ambition is not evidence of feasibility at every level. The minimum viable demonstration is intentionally scoped to test the most consequential assumptions early.

## 21. Decisions and proposals register

### Direction established in the founding discussion

- Start with a physically accurate, ground-level view of a full-scale ring rather than another artistic impression.
- Use Unreal as the production world renderer; a mathematical reference renderer is for verification.
- Prioritise browser delivery and 4K large-screen viewing; VR and consoles are not prerequisites.
- Use deterministic, hierarchical, on-demand generation rather than a precomputed world database.
- Design for astronomical addresses, time, alternate realities, gates and the signed scale axis from the beginning.
- Use W0W as the preferred name and human-readable address concept, with no fixed word count; support microscopic discoveries and private messages.
- Welcome community contributions supported by AI and human review; allow both original and appropriately authorised fictional worlds.
- Make attribution, provenance and gate governance explicit architectural concerns.
- Begin with a small vertical slice, not the entire universe.

### Proposals, not yet commitments

- Project and component name clearance; repository layout, licence and governance model.
- Exact physical parameters, simulation models, catalogue selections and world-pack format.
- W0W name clearance, dictionary, word count and encoding; molecular and other microscopic model implementations, precision limits and release timing.
- C++/TypeScript implementation split, specific Unreal version and plugins.
- Rendering host, headset, streaming method and public infrastructure.
- The Starship/Thistledown/Way introduction and named literary destinations, subject to permissions and resources.
- Rights-holder gate policies, commercial access, virtual currency, community discovery naming and monetisation.
- Fully persistent weather, historical reconstruction, multiplayer, VR and real-time portal previews.

## 22. Optional physical navigation console

A gloriously unnecessary, tactile, soft-functioned control console could map guarded switches, rotary encoders, dials, motorised sliders, lamps and a thermal receipt printer to navigation and gate control.

Reserve one illuminated switch: **OPEN GATE**.

```
        INFINITY EXPEDITIONS
        --------------------
        Origin: Earth
        Destination: Unknown
        Universe: 00000001
        Temporal offset: +4,826 years
        Atmospheric conditions: Unknown
        Return gate: Established

        Have a pleasant expedition.
```

This is emphatically not a dependency of M1. It is an optional hardware interface for enthusiasts.

## 23. Preservation and next action

Store this epic as `docs/PROJECT_INFINITY_EPIC.md` (or initially at repository root), commit it to version control, and maintain a copy independently of any chat session. After review, tag the first approved public version. Preserve earlier private drafts separately; do not publish them or their history. This revision includes the scale axis, W0W and microscopic authored discoveries without expanding the initial proof-of-concept exit criteria. Add architecture decision records as decisions are made rather than silently rewriting history. Keep this epic as the north star and use separate specifications, issues and test plans for implementation.

Suggested initial repository structure:

```
project-infinity/
  README.md
  docs/
    PROJECT_INFINITY_EPIC.md
    decisions/
    physics/
    addresses/
    research/
  core/
  reference-viewer/
  unreal/
  schemas/
  examples/
  tests/
  CONTRIBUTING.md
```

This document is a proposal, not evidence of a deployed service, rights agreement or hardware purchase. It proposes a starting structure. External research leads require verification. Preserve the excitement, but require evidence before turning proposals into technical commitments.

---

## Closing statement

**W0W — Project Infinity. Nothing is too big (or small).**

Books tell us about imagined places. Films show us somebody else's view of them. Project Infinity would let us visit them.

A community of explorers, physicists, engineers, writers, artists, fans and their AI assistants can build the machinery that creates worlds no individual could ever finish exploring.

We are not setting out to simulate every atom in the universe. We are setting out to make the next place worth visiting, and to make the system capable of creating another place after that.

**First milestone: one blade of grass, under the correct sky.**

**Project scope: everything. Everywhere. Everywhen. At every scale.**