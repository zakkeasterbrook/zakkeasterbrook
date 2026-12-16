# Zakk Easterbrook

I build Next.js apps, wire sensors into machines, and turn photographs of real places into 3D models. I also sell real estate and shoot for Ebrook Studios.

> A well-framed problem has an obvious solution.

[Full-page portfolio](https://zakkeasterbrook.github.io/zakkeasterbrook/) · [Research](#research) · [Companies and brands](#companies-and-brands) · [Software](#software-and-systems) · [Hardware and 3D](#hardware-and-3d)

## Research

[Scroll](https://github.com/zakkeasterbrook/scroll-preservation) explores how to recover a signed document after its publisher disappears. [Try the browser experiment](https://zakkeasterbrook.github.io/zakkeasterbrook/scroll/) or [read how the original paper was recovered in Tokyo](https://github.com/zakkeasterbrook/scroll-preservation/blob/main/FIELD-TEST.md). [Cite Scroll on Zenodo](https://doi.org/10.5281/zenodo.25300521).

**[Early Bitcoin research](https://github.com/zakkeasterbrook/bitcoin/blob/main/papers/early-bitcoin.md)** · I found two solutions to Bitcoin block 18,233 in the same timestamp interval. The public mining code would have stopped at the earlier one. I’ve published the proof alongside two studies of how early wallets chose which coins to spend.

I run my own Bitcoin Core node. I keep the block parsers, early source files, and my 2025 BitBucks sketch in my [Bitcoin repo](https://github.com/zakkeasterbrook/bitcoin).

**The 559 seconds.** Bitcoin blocks 264 and 265 carry timestamps 71 seconds apart. A published mining-analysis script reported 630. I went back to the headers and found that the subtraction started one block too early. Rebuilding the stated test also changed which observations qualified. The original counted 5 gaps under five minutes out of 1,881 cases. The rebuilt test counted 276 out of 754. Both counts include negative timestamp differences. You can run the PHP and Python calculations yourself. The timestamps alone can’t tell us who mined a block. [Patoshi Timing Audit](https://github.com/zakkeasterbrook/-patoshi-timing-audit)

**How much does an AI actually need to read?** In Predictive Atom 5 (PA5), I studied when a model can certify a particular attention decision after reading only part of its key–value cache. The proof covers a bias-free linear readout in exact arithmetic. The experiments use synthetic data. I also published the floating-point counterexample where the original Python prototype confidently picks the wrong answer. It’s a two-entry example you can run in a few lines. [PA5 paper and code](https://github.com/zakkeasterbrook/PA5) · [Numerical audit](https://github.com/zakkeasterbrook/PA5/blob/main/AUDIT.md)

I also study how to allocate a limited compute budget, and how probability, combinatorics and numerical experiments can narrow an open question. The Adaptive Compute Barrier is a preliminary mathematical study. Open Problems Lab is where I’m building a place to investigate questions in public and keep the evidence with the result. [Adaptive Compute Barrier](https://github.com/zakkeasterbrook/PA5/tree/main/research/adaptive-compute-barrier) · [Open Problems Lab](https://github.com/zakkeasterbrook/open-problems-lab)

<a name="beyond-the-code"></a>

## Companies and brands

### Break Through Products and Amazon FBA

I co-founded Break Through Products LLC and serve as its chief operating officer. We started with wholesale office supplies. My work with Fulfillment by Amazon (FBA) has included sourcing products, checking supplier invoices against inventory, and documenting what goes into a shipment. With ELYTE ONE, I worked on a private-label industrial paint marker, right down to the oil-based ink, bullet tip and pack sizes. [Meet the Break Through Products team](https://breakthroughproducts.io/pages/about-us)

### ELYTE Giveaways and ELYTEWEAR

My partners and I ran vehicle campaigns through **ELYTE Giveaways**. One featured a Nissan GT-R. There’s a moment in the campaign footage when you see its wheels glow. A few seconds of video could show people something a page of copy couldn’t. [Watch the original GT-R campaign clip](https://www.youtube.com/watch?v=r72cC3tDWyw)

**ELYTEWEAR** is the apparel side of my work. The storefront brings together hoodies, tees and accessories, including a Bitcoin-inspired collection. It’s one place where my interests in design, e-commerce and early internet culture ended up on the same shelf. [ELYTEWEAR storefront](https://elytewear.com/) · [Crypto ELYTE collection](https://elytewear.com/pages/crypto-elyte)

### Ohio real estate and Ebrook Studios

I’ve been licensed in Ohio since 2014 and work with buyers and sellers in the Mahoning Valley through CENTURY 21 Lakeside Realty. My own tally through November 2026 was 239 MLS transactions and nearly $30 million in MLS sales volume, plus work outside the MLS. Pricing a house takes market data. Helping someone decide whether it’s the right house takes listening. [My real estate profile](https://zacharyeasterbrook-c21lakesiderealty.sites.c21.homes/) · [Homes by Zakk](https://www.facebook.com/HomesbyZakk)

I founded **Ebrook Studios** because I wanted buyers to understand a property from its photographs. I’ve taken more than 75,000 photographs of homes, buildings and businesses across Ohio and Pennsylvania. The studio work grew to include portraits, product photography, commercial video and editing. On the marketing side, I’ve written listing campaigns, directed shoots, built business websites and used search and audience analytics to see what actually reached people. [Ebrook Studios](https://www.ebrookstudios.com/about)

## Software and systems

I built **Spotboom** for the small-business owner who has a phone, a logo and a few minutes to make a video ad. Its “Respot” feature lets someone take an existing video idea and remake it with their own avatar and branding. I built the mobile interface with Next.js, React, TypeScript and Tailwind CSS. The app runs on Vercel, handles sign-in through Clerk, takes payments through Stripe Checkout, and tracks credits in Turso/libSQL while outside providers generate the images, voice and video. A job can take minutes. The customer needs to know where their video is and what happened to their credits if it fails. [Spotboom](https://spotboom.io) · [Architecture and generation flow](https://github.com/zakkeasterbrook/portfolio/tree/main/projects/spotboom)

| Project | What I worked on |
| --- | --- |
| [Bitchat Windows](https://github.com/zakkeasterbrook/bitchat-windows) | A C# and .NET 8 chat client for people on the same local network. Peers can exchange messages while the internet is down. |
| [TreeMaster Pro](https://github.com/zakkeasterbrook/TreeMaster_Pro) | A Windows-friendly Python and Tkinter tool for browsing file trees, scaffolding a project and editing its code in one place. |
| [Pokédex](https://github.com/zakkeasterbrook/Pokedex) | A collection app that connects a phone camera to a saved collection, using Next.js and Supabase authentication. |
| [Agent Foundry](https://github.com/zakkeasterbrook/agent-foundry) | An architecture exploration for coordinating software agents, recording evidence of their work and keeping a person in control. |
| [AtomChain](https://github.com/zakkeasterbrook/portfolio/tree/main/projects/atomchain) | A local Python blockchain prototype with signed transactions, account state and block finalization. |
| [Ascend](https://github.com/zakkeasterbrook/portfolio/tree/main/projects/ascend) | A token issuance prototype on Solana Devnet with Phantom wallet integration. |

Other builds include BlockPulse in Next.js and a digital business card designed for sharing in person. My project index links to write-ups and identifies which projects are deployed, prototypes or design studies. [BlockPulse](https://github.com/zakkeasterbrook/blockpulse-next) · [Digital business card](https://github.com/zakkeasterbrook/owens-construction-card) · [Project index](https://github.com/zakkeasterbrook/portfolio)

<a name="physical-computing-electronics-and-machine-building"></a>

## Hardware and 3D

I’ve built machines, assembled and tested mechanical components, and connected Arduino microcontrollers, single-board computers and sensors for smart-home projects. I learned networking on security-camera DVRs. Getting a picture to someone across town meant understanding what the router did to a connection on its way in. I still enjoy working on the whole path, from a physical switch or camera to the software that reads it.

### 3D and photogrammetry

For a listing photo, I choose the angle that explains a room. For photogrammetry, I walk around it and deliberately photograph the same details from several angles. Those overlapping views let me reconstruct the geometry and turn a physical place into a digital space someone can explore. That work draws on CAD, photography and browser-based 3D. My public experiments include a glTF scene and early work with augmented reality and digital identity. [Dynamic Reality Overlay](https://github.com/zakkeasterbrook/dynamic-reality-overlay) · [ARFUN](https://github.com/zakkeasterbrook/ARFUN) · [3DME](https://github.com/zakkeasterbrook/3DME)

## Technical domains

| Area | Tools and methods I work with |
| --- | --- |
| Web and infrastructure | Next.js App Router, React, TypeScript, JavaScript, Node.js, Tailwind CSS, responsive interfaces, serverless APIs, Git and deployment diagnostics. |
| Data and commercial systems | Python, SQL, SQLite, Turso/libSQL, Supabase, Firebase, authentication, webhooks, billing, background jobs and workflow automation. |
| AI and quantitative research | Model APIs, multimodal generation, AI-assisted engineering, GPU/CUDA experiments, probability, statistical inference, sensitivity analysis, sequence analysis, stylometry, permutation groups and independent replication. |
| Bitcoin and distributed systems | Bitcoin Core, raw block headers, UTXOs, ExtraNonce patterns, SHA-256, digital signatures, peer-to-peer protocols and experimental ledger design. |
| Desktop, electronics and networks | Windows, C#, .NET, Tkinter, TCP/IP, NAT, port forwarding, local networks, CCTV/DVRs, NFC/RFID readers, microcontrollers and sensor integration. |
| Creative and commercial work | CAD, photogrammetry, 3D visualization, photography, filmmaking, brand positioning, advertising, copywriting, technical SEO, email, campaign analytics and wholesale operations. |

I’m also learning Rust, Anchor, functional programming and privacy-preserving systems. With research, I start from the original data, write down what would change my mind, and keep the counterexample next to the claim.

## A little history

One of my earliest computer memories is coloring dinosaurs on the family Macintosh. The game lived on a floppy disk. Windows became my workbench. AIM, LimeWire and BitTorrent got me interested in how strangers’ computers found each other. I learned CAD early and picked up code when I needed a tool. If it worked for the one person who needed it, that usually counted as a release.

Growing up around a lock and camera business gave me a different education. A mechanical safe, a camera recorder and a network connection each have a point where you can stop guessing and observe what’s actually happening. That habit followed me into software.

## Curiosity, existence and freedom

I can measure the energy a machine spends answering a question. I still find it extraordinary that a collection of atoms can sit here wondering why it exists. Freedom, to me, is getting to decide where my atoms go and what I do with the time they have.

I learn something every day because the next question is usually more interesting than repeating yesterday’s answer. The best part is still helping someone else. I like the moment I can hand over the camera, the keyboard or the keys and hear, “I’ve got it.”

*White hat. Black felt underneath.*
