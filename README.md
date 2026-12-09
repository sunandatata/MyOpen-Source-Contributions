# Open Source Contributions

Pull requests I have submitted to open-source projects maintained by major technology companies. Each one links to the original issue, the PR and its commits, and to a write-up covering the root cause, the fix and how it was tested.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![GenAI](https://img.shields.io/badge/GenAI%20%26%20Agents-6E40C9?style=flat)

## Summary

| Submitted | Under review | Merged | Closed |
|:---------:|:------------:|:------:|:------:|
| 0 | 0 | 0 | 0 |

Counts and statuses are updated from GitHub whenever a PR changes state. A PR is listed as merged only once it has actually been merged upstream.

## Contributions

| Date | Company | Repository | Contribution | Domain | Tech | PR | Status |
|------|---------|------------|--------------|--------|------|----|--------|
| 2026-12-09 | Google | [google/adk-python](https://github.com/google/adk-python) | [Send OpenAPI tool request bodies when the media type has parameters](contributions/2026-12-09-adk-python-openapi-body-media-type.md) | AI/ML | Python, httpx, OpenAPI | Not opened yet ([branch ready](https://github.com/sunandatata/adk-python/tree/fix/openapi-body-media-type-params)) | Awaiting approval |
| 2026-12-08 | Google | [google/adk-python](https://github.com/google/adk-python) | [Reload agents in `adk web` when an editor saves by renaming](contributions/2026-12-08-adk-python-web-reload-atomic-save.md) | AI/ML | Python, watchdog | Not opened yet ([branch ready](https://github.com/sunandatata/adk-python/tree/fix/web-reload-on-atomic-save)) | Awaiting approval |

Detailed write-ups live in [`contributions/`](contributions/), one file per PR.

## Where I contribute

I only open PRs in projects under a major technology company's official GitHub organization, and only where the contribution guidelines welcome outside pull requests for that kind of change. Current shortlist:

| Repository | Company | Focus |
|------------|---------|-------|
| [google/adk-python](https://github.com/google/adk-python) | Google | AI agents |
| [aws-powertools/powertools-lambda-python](https://github.com/aws-powertools/powertools-lambda-python) | Amazon (AWS) | Serverless, observability, Python |
| [microsoft/semantic-kernel](https://github.com/microsoft/semantic-kernel) | Microsoft | AI agents, LLM orchestration |
| [microsoft/graphrag](https://github.com/microsoft/graphrag) | Microsoft | Graph-based RAG |
| [mlflow/mlflow](https://github.com/mlflow/mlflow) | Databricks | MLOps, LLM tracing and gateway |

## Repository layout

```
README.md                 this overview
contributions/
  TEMPLATE.md             structure every write-up follows
  YYYY-MM-DD-<repo>-<issue>.md
```
