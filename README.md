<div align="center">

<a href="https://youtu.be/8AJnO8cEilY"><img src="media/banner.png" alt="Heat Pump Ready? Heat pump in your home? Just call." width="100%"></a>

# Heat Pump Ready?

### Would a heat pump work in your home? **Just call.**

An AI voice agent that gives homeowners an honest heat-pump answer in one phone call,<br>
and tells the sales team which expert visits are worth driving out for.

**WATT THE HACK · Munich 2026 · challenge partner nuuEnergy**

[![Watch the demo](https://img.shields.io/badge/▶_Watch_the_demo-2:56-F2A84A?style=for-the-badge&labelColor=1C1510)](https://youtu.be/8AJnO8cEilY)

</div>

## The problem

A homeowner wanting to know whether a heat pump suits their house gets a form, a callback, and
eventually a €300 expert visit — and the installer drives out to houses that were never going to
work. Both sides spend money to learn something a good conversation could establish in ten minutes.

## Our answer

A phone call. The agent asks what it needs — building year, floor area, radiator type, insulation,
last year's gas bill — reads photos and bills the caller sends, and returns a verdict with the heat
load behind it. Every number is computed by a deterministic engine; the model only talks.

<div align="center">
<img src="media/home.png" alt="Landing page" width="49%">
<img src="media/result.png" alt="Result view with verdict and heat load" width="49%">
</div>

## AI talks. Rules decide.

The split is the point. Questions, phrasing, photo reading and bill parsing are the model's job.
The heat load, the verdict and every figure quoted to the caller come from pure functions with no
machine learning in them — and a guard checks the numbers the agent says aloud against the ones the
engine produced, so the model cannot invent a figure on the call.

<div align="center">
<img src="media/live-map.png" alt="Live lead map for the sales desk" width="49%">
<img src="media/live-detail.png" alt="Lead detail" width="49%">
</div>

## What it does

- **Speaks to older homeowners** on a real phone line, in 8 languages, with live transcripts.
- **Reads photos** of radiators and meter cabinets, and **parses a real gas bill**.
- **Produces live leads** for the sales desk: a map, the verdict, the heat load and the reasoning,
  so a human can see which visits are worth making.
- **Stays fair and private**: consented addresses only for geocoding, and the caller is told what
  the system does and does not know.

## What we measured

| Check | Result |
|---|---|
| Engine vs nuuEnergy's reference houses | 3 / 3 verdicts; heat load within +2 % / +2 % / +14 % |
| Live voice test calls (simulated older homeowners) | 2 / 2 correct verdict and heat load; the guard never had to step in |
| Radiator photos (installer-labelled, leave-one-out) | 4 / 5 right, **0 confidently wrong** |
| Real meter-cabinet / outdoor photos | 2 / 4 exact, **0 confidently wrong** |
| Real gas bill (SWM sample) | 12,945 kWh and €765.02 read correctly |
| Plain-language summaries | 5 / 5 kept every number and the verdict |
| Automated tests | **155 passing** |

Small samples — read the AI rows as signs, not accuracy figures.

## Stack

| Layer | Tech |
|---|---|
| Calculation engine | TypeScript, pure functions, no ML; Vitest |
| Agent logic | Questions, profile with provenance, state machine, tools, sales reports; SQLite sessions |
| Orchestrator | Node.js, `node:http`, `tsx`; HTTP API, number/verdict guard, custom-LLM bridge |
| Tool server | MCP SDK, stdio or HTTP |
| Model | Swappable by config; Responses API for tools, vision for photos and PDFs |
| Voice | ElevenLabs Conversational AI, live transcripts over WebSocket |
| Web app | React 19, Vite 6, Tailwind CSS 4 |
| Map | Leaflet + OpenStreetMap, Nominatim geocoding (consented addresses only) |
| Phone app | Flutter (Android), same backend |

> The demo was hosted from a machine on a private tunnel and has been **offline since the event**.
> The video shows the full call.

---

**The source code is in a private repository.** This page is the public write-up. Code walkthrough or
access on request.
