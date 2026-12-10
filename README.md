# Mark Husiev

**Full-stack developer**

I build web apps in TypeScript, from React and Next.js interfaces to Node.js APIs backed by PostgreSQL. For BeforeHi, I connected a Telegram Mini App and Even G2 smart glasses so you can save a speaker's contact card on the glasses and open it later on your phone. [Try the BeforeHi demo ↗](https://github.com/d3affy/conference-contacts-g2#try-the-networking-demo)

I also write Solidity contracts for milestone payments, lending, and token rewards. I test them with Foundry and Hardhat.

## Lancerium

Lancerium is a freelance marketplace I built with a team at the Pond hackathon. Freelancers can start with a CV or an AI interview. Clients and freelancers swipe through recommendations, and a mutual match opens a conversation about the job.

I built the React swipe cards and matching logic, and worked on the Express API and PostgreSQL models behind the real-time chat. I also implemented the USDC escrow flows on Base so clients can fund milestones separately, release payment for accepted work, or dispute a single milestone.

Our team won **Most Commercially Promising** at the Pond hackathon. [Pond’s announcement ↗](https://x.com/JoinPond/status/1955358461799305510)

[![Watch the Lancerium product demo on YouTube](assets/lancerium-demo.jpg)](https://youtu.be/8izlhSf17vg)

## Public repositories

| Project | Try it locally |
| --- | --- |
| [BeforeHi](https://github.com/d3affy/conference-contacts-g2) · TypeScript | Explore a fictional conference in the Even G2 simulator, save a speaker's card, and draft a Telegram follow-up. |
| [Laboria Escrow](https://github.com/d3affy/laboria-escrow) · Solidity | Trace a two-milestone freelance agreement in Foundry, from the client's deposit to the freelancer's payout. |
| [WhaleHunt Microstructure Simulator](https://github.com/d3affy/whalehunt-microstructure-simulator) · Rust | Replay a three-share limit order and inspect the two trades that filled it. |

## Other systems I've built

| Project | My work |
| --- | --- |
| **WhaleHunt** · Polymarket | I built a visual editor in React for connecting and testing trading rules, and a Polygon indexer that turns onchain trades into historical datasets for backtesting. The team placed **third in the Prediction Markets track** at the Synth hackathon. [Hackathon results ↗](https://x.com/SynthdataCo/status/2034679657803784695) |
| **Multi-Signature Treasury** · Solidity | I built a treasury where the owners set how many confirmations a transfer needs. I tested what happens when an owner signs twice, an outsider tries to confirm, or an executed transfer is submitted again. |

## Smart contract work under NDA

### DeFi lending protocol

I implemented collateral and debt accounting, health-factor checks, and liquidations. I integrated Chainlink price feeds, including stale-price and decimal checks, and used Foundry to verify how a liquidation changes the borrower's debt and collateral.

### Token vault & rewards platform

I implemented reward-per-share accounting so an ERC-20 vault could calculate each depositor's claim without looping over every account. I tested rounding and failed transfers in Hardhat and connected contract events to a TypeScript service for transaction tracking.
