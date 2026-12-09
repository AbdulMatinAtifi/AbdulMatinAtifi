# Abdul Matin Atifi

![Abdul Matin Atifi. Multilingual NLP, summarization, factuality checks, and evaluation.](profile-overview.png)

I build local tools for multilingual summarization. My current work explores how to check generated summaries against their sources and how to measure when those checks reject faithful text.

## Selected work

### ResearchFlow API · Research software

[![ResearchFlow API. A project contains tasks, and each task can have several experiments.](images/researchflow-overview.svg)](https://github.com/AbdulMatinAtifi/researchflow-api)

If two experiments use different settings, how can a researcher trace each result back to the work that produced it? I built ResearchFlow to keep the method, parameters, and metrics together under the task they belong to. A project summary then shows progress across those tasks.

**One engineering decision.** An experiment stores only its parent task ID. The API follows that relationship to look up its project, so the same record cannot point to two different projects.

**One reliability test.** Before releasing v1.1.0, I rehearsed upgrading a database created by v1.0.0 and restoring its backup. The release passed 238 tests with 98.40% application coverage.

[Explore the read-only demo](https://researchflow-readonly-demo-production.up.railway.app/docs) · [Inspect a sample project summary](https://researchflow-readonly-demo-production.up.railway.app/api/v1/projects/1/summary) · [Read the migration design](https://github.com/AbdulMatinAtifi/researchflow-api/blob/main/docs/migrations.md)

### SmartSummarize AI · Multilingual NLP

**[SmartSummarize AI](https://github.com/AbdulMatinAtifi/smartsummarize-ai)** is a local research preview covering seven languages, including Pashto, Dari, and Persian. It pairs a supported extractive baseline with experimental Qwen Guarded mode. When the source check fails, the app labels the extractive fallback.

- [Watch the one-minute demo](https://github.com/AbdulMatinAtifi/smartsummarize-ai/releases/tag/v1.0.0)
- [Read the development evaluation](https://github.com/AbdulMatinAtifi/smartsummarize-ai/blob/main/docs/evaluation.md)
- [See the independent evaluation plan](https://github.com/AbdulMatinAtifi/smartsummarize-ai/blob/main/docs/independent-validation.md)

The preview makes no independently validated quality claim. The planned evaluation separates generated summaries, fallbacks, and faithful drafts rejected by the gate.
