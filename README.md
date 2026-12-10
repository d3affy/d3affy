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

[LinkedIn](https://www.linkedin.com/in/d3affy/) · [Telegram @d3affy](https://t.me/d3affy)

## 🚀 Featured projects

<p>
  <a href="assets/laboria-practice.gif"><img src="assets/laboria-milestones.webp" width="366" alt="Watch a Laboria practice payout. One milestone is paid and the second delivery is in review."></a>
  <a href="https://youtu.be/8izlhSf17vg"><img src="assets/lancerium-demo.jpg" width="366" alt="Watch the Lancerium product video. The matching interface shows a project, a recommended freelancer, and their matching skills."></a>
</p>

### Laboria

I built a **Next.js workspace for freelance agreements** and the Solidity escrow contracts behind it on the **Base Sepolia testnet**. A Node.js indexer reconstructs each agreement’s timeline from confirmed events.

Milestones support separate funding, optional freelancer bonds, and partial payouts. Both parties can approve a settlement, or an arbitrator can review private evidence and split the funds. Practice mode lets you try all three roles without a wallet.

**[Watch a practice payout](assets/laboria-practice.gif)** · [Earlier escrow contracts](https://github.com/d3affy/laboria-escrow)

### Lancerium

Our team built a freelance marketplace that recommends matches from a CV or an AI interview. I built the React swipe cards and matching logic, contributed to the Express API and PostgreSQL models for real-time chat, and prototyped USDC escrow on Base. Editing deal terms resets both parties’ approvals.

**[Watch the product video](https://youtu.be/8izlhSf17vg)**

## 🏆 Hackathons

- **Most Commercially Promising** · Lancerium, Pond Hackathon. [Award announcement](https://x.com/JoinPond/status/1955358461799305510)
- **3rd place, Prediction Markets track** · WhaleHunt, Synth Hackathon. [Track results](https://x.com/SynthdataCo/status/2034679657803784695)

## 📦 Public repositories

| Repository | What it does |
| --- | --- |
| [**BeforeHi**](https://github.com/d3affy/conference-contacts-g2)<br><img src="assets/stack/typescript.svg" alt="TypeScript" height="19"> | Shares conference briefs and saved contacts between Even G2 glasses and a Telegram Mini App through a Fastify API and PostgreSQL worker. [Try the demo](https://github.com/d3affy/conference-contacts-g2#try-the-networking-demo) |
| [**Laboria Escrow**](https://github.com/d3affy/laboria-escrow)<br><img src="assets/stack/solidity.svg" alt="Solidity" height="19"> | Earlier Laboria contracts. A factory creates an isolated ERC-20 escrow for each agreement, with partial payouts, refunds, and arbitration. |
| [**WhaleHunt Simulator**](https://github.com/d3affy/whalehunt-microstructure-simulator)<br><img src="assets/stack/rust.svg" alt="Rust" height="19"> | Replays prediction-market trades and order books, models limit-order fills, and resumes from checkpoints. |

## ⚙️ Other engineering work

- **WhaleHunt** · I built a React strategy editor and a Polygon indexer that turns Polymarket trades into datasets for backtesting.
- **Multi-signature treasury** · I implemented configurable approval thresholds in Solidity and tested duplicate confirmations, unauthorized signers, and attempts to execute a transfer twice.

## 🔒 Smart contract work under NDA

**DeFi lending protocol.** I implemented collateral and debt accounting, health-factor checks, and liquidations. I checked Chainlink price feeds for stale data and decimal mismatches, then verified post-liquidation balances in Foundry.

**Token vault & rewards platform.** I implemented reward-per-share accounting so an ERC-20 vault can calculate claims without looping over depositors. I tested rounding and failed transfers in Hardhat and connected contract events to a TypeScript transaction tracker.
