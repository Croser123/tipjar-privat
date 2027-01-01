# TipJar Privat

Interactive educational demo of shielded-pool tip payments for freelancers and service workers, built for the AnomaPay track of the BNB Chain Privacy Hackathon.

**Problem:** Getting paid onchain exposes your balance and full income history to anyone who knows your wallet address — forever.

**Demo:** A single-file, dependency-free web page (`index.html`) that simulates the three stages of a shielded-pool tip:
1. Public deposit
2. Private transfer inside the shielded pool
3. Public withdrawal

A toggle shows "what the public sees" vs "what the parties involved see", so the privacy gain — and its honest limits — are visible at a glance.

**Honest limits:** This is a concept simulation, not a production AnomaPay integration, and it processes no real funds. Deposit/withdrawal amounts and timing remain public; privacy is not full anonymity. Understanding that boundary is part of using it correctly.

## Run locally
Open `index.html` in any browser. No build step, no dependencies, no wallet required.
