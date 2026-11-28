# Methodology (v0.1, 2026-11-28)

## Scope and audience
This project covers cyber activity attributed to North Korean (DPRK) state-linked actors, with a focus on espionage and financially motivated operations that affect South Korea and the wider region. It is written for security analysts and researchers outside Korea who need accurate, sourced context on these actors. It draws on public English and Korean-language reporting and adds translation, Korean-context analysis of lures and targeting, and structured data (ATT&CK mappings and an alias map). It does not cover non-DPRK actors, live malware analysis, or any interaction with attacker infrastructure.

## Standing questions
1. Which Korean-context lures and themes do DPRK actors use against South Korean targets, and how do they change?
2. Where do Korean and Western vendors disagree on naming and clustering of the same activity?
3. Which techniques recur across DPRK clusters that defenders can detect?

## Sourcing
- Public sources only. Every factual claim links to its source.
- I paraphrase and cite; I do not copy vendor text. Translations of Korean material are my own summaries.
- Each source is archived (original URL plus an archive link) in `collection/source-register.md`.
- Dates are UTC, written YYYY-MM-DD.

## Attribution
Attribution is a claim made by a named source. I write "Vendor X attributes this to Kimsuky" and add my own confidence. DPRK clusters overlap and share tooling, so I note when clustering is uncertain.

## Confidence language
- **Low:** plausible, but based on thin, single or conflicting sources.
- **Moderate:** credible sources, but gaps or some disagreement.
- **High:** several independent, reliable sources agree, with little contradicting evidence.

## Source grading
- **A:** established vendor or government source with a track record.
- **B:** generally reliable, but limited detail or occasional errors.
- **C:** unproven, secondary, or no original evidence shown.
Count **independent** sources: reports that repeat one original finding count once.

## Handling rules
- No malware execution outside an isolated lab. Report analysis only, for now.
- No live infrastructure interaction. Indicators are defanged (`hxxps://evil[.]com`).
- No personal data on private individuals. Victims are named only where a credible source already did.

## Corrections
Mistakes are logged in `CORRECTIONS.md`. Published reports are not silently edited.
