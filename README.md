# maxent-price-generator

A random price and order-flow generator for an IMC Prosperity-style market, built from first principles: measure the real market, fit maximum-entropy models, and test them statistically. The aim is to then simulate a batch auction on top.

## Status

- [x] **Module 1:** distribution of one-step price moves
- [ ] Module 2: do moves add up independently? (FFT, variance ratio)
- [ ] Module 3: maximum-entropy generator
- [ ] Module 4: fast C++ version
- [ ] Module 5: continuous order book vs batch auctions

## Results so far

### Module 1: what does a price move look like?

One-step moves of the mid-price, in half-ticks, for Round 1 (days −2 to 0), compared with a normal distribution of the same mean and standard deviation:

![Move distribution](figures/moves_osmium.png)

- **Heavy tails:** large moves are far more common than a normal predicts. Kurtosis is 5.9 for ASH_COATED_OSMIUM and 7.0 for INTARIAN_PEPPER_ROOT.

- **Even/odd structure:** odd half-tick moves make up 32% of moves for ASH_COATED_OSMIUM and 43% for INTARIAN_PEPPER_ROOT. An odd move requires the spread to change, so even moves are consistent with bid and ask moving together. How strongly they're linked is tested in version 2.

- **Data cleaning:** 7.6% of rows have one side of the book missing, and the data then sets the mid to the remaining quote. Those mids are treated as missing, and moves are taken within each product and day only.

## Repository layout

    notebooks/   analysis, one notebook per module
    src/         reusable Python code
    cpp/         C++ generator (Module 4)
    tests/       checks
    figures/     saved plots

## Data

IMC Prosperity price and trade files are **not included**. To reproduce, place them in `data/Round1_csv_files/` (or whichever folder name the notebook uses).

## How to run

    python3 -m venv .venv
    source .venv/bin/activate
    pip install numpy pandas scipy matplotlib jupyter
    jupyter notebook notebooks/01_moves.ipynb