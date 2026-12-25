# Metrics

## Production experience behind this project
Abbott production experience (labelled, not this demo): 50,000+ requests/day, p95 3.2s→0.9s, documentation time −35%, inference cost −28%.

## This repository (measured / verifiable)
Offline demo measured 18 Dec 2026: 2 synthetic notes indexed, groundedness 1.0 on 2 queries, prompt-injection query blocked, audit chain verified (3 entries). Tests: 40 passed, 1 failed locally (golden dataset path) — see CI.

> Demo numbers are from synthetic/offline runs in this repo. Production numbers above are from Chandrahas Mididuddi's Abbott/Wells Fargo work and are labelled as such — not claimed as demo results.
