# Veritas

Veritas is a network for settling questions with proofs instead of votes. Anyone can state a claim about anything, prove it from axioms and from facts recorded on the network, and challenge anyone else's proof. A proof that survives every challenge earns a reward in the network's own currency, sized by how much the claim matters, and a proof that others build on earns a share of what is built on it.

Nothing runs yet. The project is at the design stage, and the design is being written down as the project's rules, the ruling document, which the maintainer keeps on a rules server. This README is the short version; where it disagrees with the rules, the rules win.

## The idea in five points

1. **Facts and axioms are the building blocks.** A fact is something recorded on the network: a payment, or a statement signed by the address that makes it, such as "this address is a real human". Whom to believe starts locally: from the addresses you have verified yourself, you follow whom they vouch for, and whom those vouch for in turn. What matters enough to argue about is recorded as a fact, so most proofs need nothing from outside the network.
2. **Arguments, not votes.** Nobody votes. A claim is argued for and against with proofs and evidence, and a proof stands for as long as no counter-proof defeats it. A vote is cheap to buy or sway; a proof that anyone may challenge is not.
3. **Proofs are rewarded.** A proof that survives its challenge window earns newly minted currency, more for a claim that matters more. Stating a claim takes a stake, which goes to whoever refutes it, so spam costs money.
4. **Proofs build on proofs.** A proof can cite earlier proofs, and when it earns, part of its reward flows back to the proofs it stands on. A clear, general proof keeps earning for as long as others build on it.
5. **Zero knowledge where it is needed.** A proof can be wrapped in a zero-knowledge certificate, so a blockchain can check it quickly while private details, such as how much money someone holds, stay private.

## What it is for

Any claim: a question of fact, of evidence, or of what is good for a group. Money and credit are one use the design has in mind, a currency whose new money goes where proofs show it does the most good, lent at rates that depend on what is proven about the borrower. They are an application of the proof system, not its purpose.

## Logos

Proofs are written in [Logos](https://logoslang.dev), a language in which a program, its types and its proofs share one structure. Its proof checker is specified and not yet built; [LogosLang](https://github.com/ThobiasKnudsen/LogosLang) has the state of it.

## Open questions

- Where the network runs: on top of Kaspa, as a fork of it, or elsewhere.
- How the importance of a claim is measured, so that rewards scale with it.
- What, if anything, backs the currency at the start.
- How good and bad are defined as axioms, precisely enough to prove things from. The working answer: good is what increases existence, and bad is what decreases it.

## Contributing

Every commit needs a `Signed-off-by` line naming its author, which `git commit -s` writes for you. That line certifies the [Developer Certificate of Origin](./DCO): that you wrote the change, or that you may submit somebody else's work under this license.

## License

Veritas is free and open source under the [Apache License 2.0](./LICENSE). You may use, modify, build on and redistribute it, including commercially. Section 4 requires keeping the copyright and [`NOTICE`](./NOTICE) attributions and marking any files you change.

Copyright 2026 Thobias Melfjord Knudsen.
