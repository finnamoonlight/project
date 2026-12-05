# Syndrome Atlas — Verification Lab

Research-preview demonstration of portable hardware equivalence evidence. This repository contains the standalone browser demonstration, not the proprietary Atlas discovery engine.

## Try the demonstration

Open `index.html` in a modern browser. No install, backend, third-party JavaScript library, telemetry, or upload service is required.

- Compare two fixed synthetic named AAG circuits with eight inputs and eight zero-reset latches across all 65,536 state/input valuations.
- Replay a 45-addition RUP refutation of the archived 154-clause CNF (234 positive hints).
- Detect a deliberately changed circuit.
- Reject a truncated proof.

The archived evidence is from the frozen Syndrome Atlas external-review fixtures `local_8.zip` and `local_8_mutated.zip`. The demo checks circuit semantics and the CNF proof separately. It is not a general LRAT checker, a machine-checked source translation, a production certification, or an independent human endorsement.

## Verification status

13 Node.js tests passed in the development environment, including mock-DOM UI handlers. Graphical browser acceptance and public hosting have not yet been verified. Fresh CakeML acceptance remains pending. No general performance advantage is claimed.

## Publication gate

This repository is staged privately. Obtain publication and licensing clearance for the demonstration and embedded evidence before making it public. No license or commercial rights are granted by this README.

After clearance, an account administrator can configure GitHub Pages under Settings > Pages, select Deploy from a branch, and choose main / (root). On a plan that does not support Pages from a private repository, change the visibility of this demo-only repository to public first. Do not change visibility of the separate research repository. Verify the deployed HTTPS site from a signed-out browser before sharing it.

## Feedback requested

Independent reproduction, counterexamples, proof-replay criticism, and suggestions for nonconfidential held-out hardware benchmarks are welcome. Do not submit confidential designs.
