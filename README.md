# REI Platform: Real Estate Intelligence for India

Finds Indian land 2 to 8 years before new infrastructure re-rates it.

**Status:** invite-only proof of concept. The code, data and scoring system are private. This page explains what the platform is and what it has shown so far.

## The problem

Two things make Indian land hard to price from the outside.

1. **Declared prices understate the market.** Registered values often sit below what really changes hands, so official data hides where value is.
2. **Most infrastructure announcements never get built on time.** A new metro line or expressway can re-rate nearby land, but many projects stall for years. Buying on the announcement alone is how investors lose money.

The information needed to tell the difference is public, but it is scattered across many government portals and formats.

## What REI does

REI pulls that public information into one place and turns it into a short list of locations worth a closer look, instead of a map with thousands of pins. It has two engines:

- **Infrastructure Signal Score:** a 0 to 100 rating of how likely nearby infrastructure is to lift land values.
- **Price Gap Model:** an estimate of where land trades below its true market level.

## Results so far

- **About 1.36 lakh villages** scored across Uttar Pradesh and Karnataka in the current build.
- **Historical check:** on the Panvel and Ulwe corridor, land the platform would have flagged rose 93% in INR (about 71% in USD) over five years, against roughly 0% for comparable land without the signal.
- **₹0 infrastructure cost:** the whole stack runs on free tiers and free public data.
- Presented at SIG-BI, Ritsumeikan Asia Pacific University (December 2026).

## Built with

Python, PostgreSQL and PostGIS, FastAPI, Leaflet, Vercel, Supabase.

## What is not in this repo

No source code, datasets, scoring method, weights, data sources or data collection tools. A walkthrough is available on request.
