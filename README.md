*Avec ma joie.*

*Enchanté, à https://arxiv.org/abs/2106.03176.*

*wiku30, T'AIMER Lab*

# E4D · Economics for Decentralization

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSES/LicenseRef-MITNC-1.0.txt)
[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](LICENSES/LicenseRef-MITNC-1.1.txt)
[![License: Enchanté](https://img.shields.io/badge/License-Enchant%C3%A9-red.svg)](LICENSES/LicenseRef-Enchante.txt)

*蕊 · A reading list*

I started E4D because I wanted to step back, for a while, from the question of where to apply decentralization and take the time to think about decentralization itself.

What do we mean by decentralization? Under what conditions is it desirable? And how much of what we find desirable can we actually achieve and sustain when each of us is free to pursue our own interests?

My hope is that by thinking through these questions from first principles, we will come to understand both the potential and the limits of decentralization, and ultimately be in a better position to decide when and how to pursue it.

- [SoK: Economics for Decentralization](https://arxiv.org/abs/2612.45046) · *Zhao · 2026*<br>
  Why might those of us who want to decentralize a system end up placing it in the hands of a few? In this survey, I look at how knowledge, incentives and control shape one another in blockchains, data markets and decentralized AI.

[Auctions and fees](#credible-auctions--transaction-fee-mechanisms) · [Elicitation and verification](#information-elicitation--decentralized-verification-mechanisms) · [ZK × OP](#zk-x-op-synergy-between-cryptography-and-mechanism-design) · [Adaptive mechanisms](#adaptive-mechanism-design-for-blockchain--decentralized-ai) · [Voting and consensus](#information-aggregation-voting--consensus)

## Credible Auctions & Transaction Fee Mechanisms

*Can we make it in the auctioneer’s own interest to follow the rules, even when the auctioneer gets to choose which bids enter a block?*

- [Credible Auctions: A Trilemma](https://web.stanford.edu/~mohamwad/Credible.pdf) · *Akbarpour & Li · Econometrica 2020*<br>
  An auctioneer might profit from a deviation that no bidder can detect on her own. This helps explain why an ascending auction and a sealed-bid second-price auction differ in credibility.

- [Bitcoin: A Peer-to-Peer Electronic Cash System](https://bitcoin.org/en/bitcoin-paper) · *Nakamoto · 2008*<br>
  Section 6 explains how the block subsidy and transaction fees reward miners. The miner who collects the fees also chooses which transactions to include.

- [An Incentive Analysis of some Bitcoin Fee Designs](https://arxiv.org/abs/1811.02351) · *Yao · 2018*<br>
  Under the monopolistic price mechanism, all winning bidders pay the same price. For i.i.d. values, the expected percentage discount a user can obtain by bidding strategically vanishes as the market grows.

- [Transaction Fee Mechanism Design](https://arxiv.org/abs/2106.01340) · *Roughgarden · JACM 2024*<br>
  Roughgarden uses EIP-1559 to distinguish a user’s incentive to bid truthfully, a miner’s incentive to follow the protocol and their joint incentive to strike an off-chain deal.

- [Foundations of Transaction Fee Mechanism Design](https://arxiv.org/abs/2111.03151) · *Chung & Shi · SODA 2023*<br>
  In their model, two requirements together force miner revenue to zero. Truthful bidding must be a dominant strategy for users, and the miner must have no profitable side contract with even one user.

- [Bayesian Mechanism Design for Blockchain Transaction Fee Allocation](https://arxiv.org/abs/2209.13099) · *Chen, Simchi-Levi, Zhao & Zhou · Operations Research 2025*<br>
  The authors relax user truthfulness to a Bayesian guarantee. With bounded i.i.d. values and sufficiently many bidders relative to capacity, their sealed-bid mechanism earns positive expected miner revenue while resisting collusion between the miner and one user.

- [Beyond Incentive Compatibility: Rational Harm-Proof Transaction Fee Mechanisms](https://arxiv.org/abs/2609.32005) · *Zhang, Park & Wu · WINE 2026*<br>
  A losing bidder can raise the winner’s payment at no cost to herself. Rational harm-proofness asks when a mechanism can rule out such deviations.

- [Prooφ: A ZKP Market Mechanism](https://arxiv.org/abs/2404.06495) · *Wang et al. · FC 2025*<br>
  A two-sided auction matches users who need zero-knowledge proofs with provers who can generate them. If a prover fails to deliver a valid proof on time, the mechanism uses the prover’s collateral to refund users.

## Information Elicitation & Decentralized Verification Mechanisms

*If checking is costly and the designer cannot see the truth, what can she reward that a verifier could not have reported for free?*

- [Eliciting Informative Feedback: The Peer-Prediction Method](https://nmiller.web.illinois.edu/documents/research/elicit.pdf) · *Miller, Resnick & Zeckhauser · Management Science 2005*<br>
  A rating implies a prediction about how another person will rate the same item. The mechanism scores that prediction against the peer’s report.

- [Spot Check Equivalence: an Interpretable Metric for Information Elicitation Mechanisms](https://arxiv.org/abs/2402.13567) · *Xu et al. · WWW 2024*<br>
  How often would an expert have to check a task to match the incentives provided by peer prediction? The authors use this equivalent spot-check rate to compare mechanisms.

- [Proof of Sampling: A Nash Equilibrium-Based Verification Protocol for Decentralized Systems](https://arxiv.org/abs/2405.00295) · *Zhang et al. · 2024*<br>
  The protocol randomly calls for recomputation. With a reliable way to arbitrate disagreements, honest behavior can form a pure-strategy Nash equilibrium.

- [It Takes Two: A Peer-Prediction Solution for Blockchain Verifier's Dilemma](https://arxiv.org/abs/2406.01794) · *Zhao, Chen & Zhou · 2024*<br>
  As cheating becomes rare, so do rewards for catching it. Under suitable assumptions on what verifiers observe, peer reports about harmless flags in valid submissions can sustain incentives to check.

- [Proof-of-Learning with Incentive Security](https://arxiv.org/abs/2404.09005) · *Zhao et al. · 2024*<br>
  How can a protocol reward honest training while giving verifiers a reason to check it? The prover embeds flags by using designated random seeds at selected stages, so a verifier can earn a reward even when the training trace is valid.

- [VeriLLM: A Lightweight Framework for Publicly Verifiable Decentralized Inference](https://arxiv.org/abs/2509.24257) · *Wang et al. · 2025*<br>
  A language model generates tokens sequentially. Once the answer is available, a verifier can check many token positions in parallel, changing the cost of monitoring.

- [opML: Optimistic Machine Learning on Blockchain](https://arxiv.org/abs/2401.17555) · *Conway et al. · 2024*<br>
  Two parties who disagree about an inference result narrow their disagreement to a single instruction that a contract can check on chain.

- [TAO: Tolerance-Aware Optimistic Verification for Floating-Point Neural Networks](https://arxiv.org/abs/2510.16028) · *Yao et al. · EuroSys 2026*<br>
  Two honest parties running the same model on different GPUs can get slightly different answers. TAO uses tolerances for individual operations to decide which discrepancies warrant a challenge.

## ZK x OP: Synergy Between Cryptography and Mechanism Design

*How does the ability to prove something cryptographically change what a mechanism can reward or penalize?*

- [zk-OPML: Using zero-knowledge proofs to optimize OPML](https://dk.um.si/IzpisGradiva.php?id=97584&lang=eng) · *Keršič & Turkanović · 2026*<br>
  The inference provider and the challenger both put funds at stake. A zero-knowledge proof for the disputed operation lets the contract decide whose collateral to slash.

- [Proof of Diligence: Cryptoeconomic Security for Rollups](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2024.5) · *Sheng et al. · AFT 2024*<br>
  Each watchtower applies a verifiable random function to commitments derived from the rollup’s execution. The output determines eligibility for a bounty, giving watchtowers a reason to check even when nobody commits fraud.

## Adaptive Mechanism Design for Blockchain & Decentralized AI

*When today’s actions determine tomorrow’s prices or rewards, what can the mechanism learn from strategic participants?*

- [EIP-1559: Fee market change for ETH 1.0 chain](https://eips.ethereum.org/EIPS/eip-1559) · *Buterin et al. · 2019 proposal*<br>
  Ethereum burns a base fee that rises after a block uses more gas than the target and falls after one uses less. The update rule makes block production a dynamic pricing problem.

- [Dynamical Analysis of the EIP-1559 Ethereum Fee Market](https://arxiv.org/abs/2102.10567) · *Leonardos et al. · AFT 2021*<br>
  The size of the price adjustment matters. The authors give conditions for convergence and show how larger steps can produce chaotic fee dynamics.

- [Optimality Despite Chaos in Fee Markets](https://arxiv.org/abs/2212.07175) · *Leonardos et al. · FC 2023*<br>
  Even when the base fee fails to converge, average block utilization can stay close to the target. The paper bounds this long-run average.

- [Uniswap v2 Core](https://app.uniswap.org/whitepaper.pdf) · *Adams, Zinsmeister & Robinson · 2020*<br>
  Each swap changes the pool’s reserves and thus the price facing the next trader. A fixed trading rule can generate a changing price without estimating demand.

- [Learning Algorithms for Second-Price Auctions with Reserve](https://jmlr.org/papers/v17/14-499.html) · *Mohri & Muñoz Medina · JMLR 2016*<br>
  The authors learn reserve prices from auction data and study how well the resulting revenue generalizes to new auctions.

- [Multi-agent Adaptive Mechanism Design](https://arxiv.org/abs/2512.21794) · *Han et al. · WINE 2026*<br>
  A principal learns agents’ beliefs from their reports and adjusts payments as uncertainty shrinks. The mechanism preserves truthful reporting with high probability while limiting cumulative excess payments.

## Information Aggregation, Voting & Consensus

*How much information survives the journey from a voter’s private signal to a collective decision?*

- [Information Aggregation, Rationality, and the Condorcet Jury Theorem](https://authors.library.caltech.edu/records/j7tn8-0pj80) · *Austen-Smith & Banks · APSR 1996*<br>
  A voter’s decision matters only when her vote is pivotal, and that event can itself be informative. Even jurors who all want the correct verdict may have incentives to vote against their signals.

- [Information Acquisition in Committees](https://cowles.yale.edu/sites/default/files/2022-08/d1411-r.pdf) · *Gerardi & Yariv · Games and Economic Behavior 2008*<br>
  A voting rule affects who pays to become informed. A rule that sometimes uses the available information inefficiently can be optimal before members acquire their signals.

- [Scaling Blockchains: Can Committee-Based Consensus Help?](https://arxiv.org/abs/2110.08673) · *Benhaim, Hemenway Falk & Tsoukalas · Management Science 2023*<br>
  If voters receive independent signals and enough honest candidates have a persistent advantage in approval rates, the probability of electing an honest committee approaches one as the electorate grows.

- [Iniva: Inclusive and Incentive-Compatible Vote Aggregation](https://arxiv.org/abs/2404.04948) · *Baloochestani et al. · DSN 2024*<br>
  Once a committee votes on a block, a proposer can still omit members’ votes. Iniva gives votes alternative paths to reach the aggregate and makes omission costly.

## Join the discussion

The list is very much a work in progress. If you have a paper in mind, [open an issue](https://github.com/wiku30/E4D/issues) or send a pull request. I’d love to know which paper you’d read it alongside and why.

If you’d like to give a seminar (online or in person), discuss the SoK or work together on a survey of one of these topics, please get in touch. Perhaps a workshop or a tutorial will grow out of this one day.

*For those who come after*<br>
*Pour ceux qui viendront après*

---

**[License](LICENSE)** · The original selection, arrangement and commentary in this reading list are subject to all three licenses — [MITNC-1.0 (No Claude)](LICENSES/LicenseRef-MITNC-1.0.txt), [MITNC-1.1 (No Capture)](LICENSES/LicenseRef-MITNC-1.1.txt) **and** the [Enchanté License](LICENSES/LicenseRef-Enchante.txt). The linked papers remain subject to their own terms.
