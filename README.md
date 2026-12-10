# Mark Husiev

**Full-stack developer**

I build web interfaces and the APIs and databases behind them. I also write and test smart contracts for escrow, lending, and token rewards.

<p>
  <img src="assets/stack/typescript.svg" alt="TypeScript" height="28">
  <img src="assets/stack/react.svg" alt="React" height="28">
  <img src="assets/stack/nextdotjs.svg" alt="Next.js" height="28">
  <img src="assets/stack/nodedotjs.svg" alt="Node.js" height="28">
  <img src="assets/stack/postgresql.svg" alt="PostgreSQL" height="28">
  <img src="assets/stack/solidity.svg" alt="Solidity" height="28">
  <img src="assets/stack/rust.svg" alt="Rust" height="28">
</p>

[Portfolio](https://markhusiev.de) · [LinkedIn](https://www.linkedin.com/in/d3affy/) · [Telegram](https://t.me/d3affy)

## 🚀 Featured projects

### Lancerium

Our team built a freelance marketplace that recommends matches from a CV or an AI interview. I built the React swipe cards and matching logic, contributed to the Express API and PostgreSQL models for real-time chat, and prototyped USDC escrow on Base. Editing deal terms resets both parties’ approvals.

[![Watch the Lancerium product demo on YouTube](assets/lancerium-demo.jpg)](https://youtu.be/8izlhSf17vg)

### Laboria

I built a **Next.js workspace for freelance agreements** and the **Solidity escrow contracts** that hold milestone payments on the Base Sepolia testnet. A Node.js indexer reads contract events into SQLite so the client and freelancer can follow each agreement from invitation to payout.

A client can fund milestones separately and release partial payments. Each milestone can include a freelancer bond. If a delivery is disputed, the parties can agree on a split or ask an arbitrator to review private evidence and decide. The wallet-free practice mode lets you try all three roles.

[Source code and local setup](https://github.com/d3affy/laboria-escrow)

### WhaleHunt

I built WhaleHunt’s **React Flow editor and strategy compiler**. Traders can connect a Polymarket order book to a spread check and a position limit, then backtest the graph or simulate orders on live market data.

The node library spans 162 types across 23 categories. Selecting an output shows which nodes can connect next. The editor checks AI-suggested edits against the compiler’s node definitions and highlights the input to fix when an order has an invalid size. I also built a Polygon indexer that turns Polymarket trades into datasets for replay.

[Watch the hackathon presentation](https://youtu.be/RtH_y4Z72Jg) · [Explore the Rust replay simulator](https://github.com/d3affy/whalehunt-microstructure-simulator)

## 🏆 Hackathons

- **Most Commercially Promising** · Lancerium, Pond Hackathon. [Award announcement](https://x.com/JoinPond/status/1955358461799305510)
- **3rd place, Prediction Markets track** · WhaleHunt, Synth Hackathon. [Track results](https://x.com/SynthdataCo/status/2034679657803784695)

## 📦 Public repositories

| Repository | What it does |
| --- | --- |
| [**BeforeHi**](https://github.com/d3affy/conference-contacts-g2)<br><img src="assets/stack/typescript.svg" alt="TypeScript" height="19"> | Shares conference briefs and saved contacts between Even G2 glasses and a Telegram Mini App through a Fastify API and PostgreSQL worker. [Try the demo](https://github.com/d3affy/conference-contacts-g2#try-the-networking-demo) |
| [**Laboria**](https://github.com/d3affy/laboria-escrow)<br><img src="assets/stack/solidity.svg" alt="Solidity" height="19"> | Clients and freelancers fund milestones and settle payments on Base Sepolia through a Next.js workspace. [Try it locally without a wallet](https://github.com/d3affy/laboria-escrow#try-a-deal-without-a-wallet) |
| [**WhaleHunt Simulator**](https://github.com/d3affy/whalehunt-microstructure-simulator)<br><img src="assets/stack/rust.svg" alt="Rust" height="19"> | Replays prediction-market trades and order books, models limit-order fills, and resumes from checkpoints. |
| [**Profile README**](https://github.com/d3affy/d3affy) | The Markdown and artwork for this GitHub profile. |

## ⚙️ Other engineering work

**Multi-signature treasury** · I implemented configurable approval thresholds in Solidity and tested duplicate confirmations, unauthorized signers, and attempts to execute a transfer twice.

## 🔒 Smart contract work under NDA

**DeFi lending protocol.** I implemented collateral and debt accounting, health-factor checks, and liquidations. I checked Chainlink price feeds for stale data and decimal mismatches, then verified post-liquidation balances in Foundry.

**Token vault & rewards platform.** I implemented reward-per-share accounting so an ERC-20 vault can calculate claims without looping over depositors. I tested rounding and failed transfers in Hardhat and connected contract events to a TypeScript transaction tracker.
