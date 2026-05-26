# RegCM Skill

Progressive-disclosure skill for [RegCM](https://github.com/ICTP-ESP/RegCM), the ICTP Regional Climate Model.

> **Skill author:** Koutian Wu (ktwu01@gmail.com)
> **Skill version:** 0.1.0-scaffold

> ⚠️ **Disclaimer — please read before using this skill.**
> This skill is **not a gold-standard reference**. It is a helper that lowers
> the barrier for new users to **get their hands dirty** with the model. AI
> agents (and the humans drafting this material) make mistakes; commands, file
> paths, namelist options, and physics explanations here can be wrong,
> incomplete, or out of date. **Always cross-check with the official model
> documentation, the source code, and a human expert before trusting any
> output for research, publication, or operational use.**

## What This Is

A guide to RegCM for regional climate downscaling. Covers the autotools build, the preprocessor chain (terrain → SST → ICBC), the `regcm.in` namelist, domain/projection setup, and the CORDEX experiment workflow.

## Status

Scaffold. Layout and build path verified against the cloned `ICTP-ESP/RegCM` tree. Operational depth being filled in.

## Acknowledgments

**Gold-standard references for RegCM** (use these to cross-check anything in this skill):
- ICTP-ESP/RegCM repository: https://github.com/ICTP-ESP/RegCM
- ICTP-ESP/RegCM wiki and user guide: https://github.com/ICTP-ESP/RegCM/wiki
- ICTP Earth System Physics group: https://esp.ictp.it/
- CORDEX experiment design: https://cordex.org/

This scaffold exists only because of the work of other people, and any value
it has is borrowed from theirs.

- The **ICTP Earth System Physics (ESP)** group for building and
  maintaining [ICTP-ESP/RegCM](https://github.com/ICTP-ESP/RegCM), the
  preprocessor chain (terrain / SST / ICBC), the `regcm.in` namelist, and
  the user manual this skill walks new users through.
- The **CORDEX programme** for the experiment design and protocol the
  CORDEX-workflow section is built around.
- **Zesen Huang** for [laps-skill](https://github.com/huangzesen/laps-skill),
  the progressive-disclosure layout this repo borrows.

Any errors, oversimplifications, or out-of-date claims in this skill are the
skill author's responsibility, not the upstream community's. This is a
scaffold; operational depth is being filled in iteratively.

## License

MIT (skill content). RegCM itself is GPL.
