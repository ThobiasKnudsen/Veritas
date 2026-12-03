# Veritas

Veritas is a network for settling questions with proofs and evidence instead of votes and, in the long run, a currency of its own, so that decentralized economies can form with everything an economy needs.

Proofs are an end in themselves and the means to the rest. Anyone can state a claim about anything, prove it or bring evidence for it from axioms and from facts recorded on the network, and challenge anyone else's. The same proofs and evidence decide where credit and new money go, instead of votes or anyone's say-so.

Nothing runs yet. The project is at the design stage, and the design is being written down as the project's rules, the ruling document, which the maintainer keeps on a rules server. This README is the short version; where it disagrees with the rules, the rules win.

## The idea in five points

1. **Facts and axioms are the building blocks.** A fact is something recorded on the network: a payment, or a statement signed by the address that makes it, such as "this address is a real human". Whom to believe starts locally: from the addresses you have verified yourself, you follow whom they vouch for, and whom those vouch for in turn. What matters enough to argue about is recorded as a fact, so most proofs need nothing from outside the network.
2. **Arguments, not votes.** Nobody votes. A claim is argued for and against in two ways: *A proves B*, where logic settles it, and *A supports B*, where only evidence can, which is most of the time. Each person decides which axioms to trust, so two people may reach different conclusions from different axioms, and that is a feature: finding where they part is useful work. A proof from axioms nearly everyone trusts, such as those of cryptography and of Lean, outweighs evidence unless a counter-proof shows it is wrong in some way that matters. A vote is cheap to buy or sway; an argument anyone may challenge is not.
3. **Proofs are rewarded.** A proof or piece of evidence that holds up earns a reward, more for a claim that matters more, and stating a claim takes a stake, so spam costs money. Who pays the rewards, and how much a claim matters, are still open.
4. **Proofs build on proofs.** A proof can cite earlier proofs, and when it earns, part of its reward flows back to the proofs it stands on. A proof can stay secret behind a zero-knowledge certificate and still be built on; it earns until someone publishes it or proves it again for less.
5. **Zero knowledge where it is needed.** A proof can be wrapped in a zero-knowledge certificate, so a blockchain can check it quickly while private details, such as how much money someone holds, stay private.

## What it is for

**Proofs, for their own sake.** Any claim: a question of fact, of evidence, or of what is good for a group.

**An economy.** In the long run Veritas has its own currency, and decentralized economies form on it with everything an economy needs. New money goes where proofs and evidence show it does the most good, and a loan's interest depends on how much is borrowed, for how long, under what restrictions, and what is proven about the borrower.

## Logos

Proofs are written in [Logos](https://logoslang.dev), a language in which a program, its types and its proofs share one structure. Its proof checker is specified and not yet built; [LogosLang](https://github.com/ThobiasKnudsen/LogosLang) has the state of it.

## Kaspa

Veritas runs on top of [Kaspa](https://kaspa.org), a proof-of-work chain whose base layer can lock coins under covenants and check zero-knowledge proofs.

## Open questions

- How the importance of a claim is measured, so that rewards scale with it.
- What, if anything, backs the currency at the start.
- How good and bad are defined as axioms. The working answer: good is what increases existence and bad is what decreases it, and how much is argued with evidence, as in law.
- Who decides when a stake must move in a dispute that only evidence, not proof, can settle.

## Contributing

Every commit needs a `Signed-off-by` line naming its author, which `git commit -s` writes for you. That line certifies the [Developer Certificate of Origin](./DCO): that you wrote the change, or that you may submit somebody else's work under this license.

## License

Veritas is free and open source under the [Apache License 2.0](./LICENSE). You may use, modify, build on and redistribute it, including commercially. Section 4 requires keeping the copyright and [`NOTICE`](./NOTICE) attributions and marking any files you change.

Copyright 2026 Thobias Melfjord Knudsen.
