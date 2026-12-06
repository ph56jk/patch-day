# Patch Day

**A live-ops management sim about shipping patches under pressure.**

You run live operations for a struggling game studio. Every in-game "week" brings a flood of bug reports, balance complaints and community drama. Your job: triage bugs, decide on nerfs and buffs, write the patch notes, and ship, then watch the community react in real time.

> **Status:** concept stage. This repository holds the design and will hold the prototype as it gets built.

## Core loop

1. **Triage** incoming bug reports and player feedback (some real, some noise, some trolls).
2. **Balance**: pick nerfs and buffs with limited dev time and imperfect data.
3. **Write the patch notes**: how you phrase changes affects how players take them.
4. **Ship and react**: a simulated community (forums, social feed, streamers) responds; sentiment, player count and studio morale shift.

## Planned pillars

- A systemic community simulation that reacts to what you ship and how you describe it.
- Bugs that cascade: a rushed hotfix can break something else.
- Short, replayable "seasons" with different studios, games and crises.

## Planned tech

- Web-first (browser playable), with a PC desktop build.
- Core simulation written as a testable, engine-agnostic module.
- Automated tests and CI for the simulation, plus internal tools for authoring events and patch content.

## Roadmap

- [ ] Simulation core: bugs, balance values, community sentiment model
- [ ] Internal tools: event and patch-note authoring
- [ ] Automated tests and CI build/release pipeline
- [ ] Playable web prototype
- [ ] Devlogs on the *patch docket* YouTube channel and on X

## Author

Thanh Phong, creator of the YouTube channel *patch docket*, covering game patches and the drama around them.
