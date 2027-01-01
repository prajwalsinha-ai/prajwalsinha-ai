# Prajwal Sinha

CSE-AIML student. I build AI agents, the safety tools they need, and open source software around them. I also recruit on the side.

[prajwalsinha51@gmail.com](mailto:prajwalsinha51@gmail.com)

## Featured projects

| Project | What it is | Result |
|---|---|---|
| [open-context-memory](https://github.com/prajwalsinha-ai/open-context-memory) | One shared memory for a team and its AI agents. Engines, typed memories, session briefs, search with sources, team roles, REST API and MCP, self hosted. | Listed on ToolIndex and Glama. Hybrid BM25 and vector search, auth, import and export, 80 tests, CI green. |
| [clone-trap](https://github.com/prajwalsinha-ai/clone-trap) | Plants fake keys, decoy modules and fake routes around a real app, so an AI trying to clone it wastes time and tokens while real users see no change. | Audit, harden, weave and remove flows, integrity checks, binary header parsing, MCP server with 12 tools, 58 tests. |
| [rust-hotspot](https://github.com/prajwalsinha-ai/rust-hotspot) | Finds the slowest Python function, records real calls, rebuilds simple numeric code in Rust, and only switches it on after verification. | Every fifth call is held out for testing. Generated Rust crates compiled and matched Python, 74 tests, CI green. |
| [opendive](https://github.com/prajwalsinha-ai/opendive) | Always-on Windows screen agent with screen memory, streaming commands, local fast-path routing and free Gemini or OpenRouter keys. | Per-clause execution, click by label, safety gate, premium local UI, 27 tests, CI green. |
| [multi-agent-coder](https://github.com/prajwalsinha-ai/multi-agent-coder) | A mini Claude Code: planner agent, worker agents, MCP-style GitHub, terminal, browser and database tools, and internal RAG over your docs. | Works with any OpenAI-compatible key, mock demo included, 9 tests. |
| [agent-eval-suite](https://github.com/prajwalsinha-ai/agent-eval-suite) | Evaluation harness for AI agents with golden datasets, rule and LLM judges, trajectory scoring and replay of recorded runs. | Precision and recall reporting with a CI gate that blocks merges when agent behaviour drifts, 8 tests. |
| [hitl-gate](https://github.com/prajwalsinha-ai/hitl-gate) | Human approval routing for AI agents. Safe actions run, risky actions pause for a person, and every decision is logged. | Confidence never overrides a high-risk or destructive action, 9 tests, CI green. |
| [vibe-app-auditor](https://github.com/prajwalsinha-ai/vibe-app-auditor) | Audits your own vibe coded app for security holes, with a route map, proof snippets and fixes. | Static checks for injection, secrets, unsafe routes and weak settings, score out of 100, CI gate, 8 tests. |

## Open-source contributions

| Project | Contribution | Status |
|---|---|---|
| [aetherux (Google)](https://github.com/google/aetherux) | Kept tool hints and the form link in generated Flutter agent-tool descriptors, which were dropping `untrustedContentHint`, `exposedTo`, `sourceFormNodeId` and `autoSubmit` ([#318](https://github.com/google/aetherux/pull/318)). | Merged |
| [gbench (Google DeepMind)](https://github.com/google-deepmind/gbench) | Made the CLI refuse an eval selection that expands to no suites, so `--evals plugins` with no plugins discovered errors instead of exiting 0 with zero suites run ([#313](https://github.com/google-deepmind/gbench/pull/313)). | Merged |
| [Mesa](https://github.com/mesa/mesa) | Fixed SQL recorder identifier quoting ([#5065](https://github.com/mesa/mesa/pull/5065)), ContinuousSpaceDrawer `lw` and `ls` aliases ([#5130](https://github.com/mesa/mesa/pull/5130)), Altair container sizing across layers ([#5184](https://github.com/mesa/mesa/pull/5184)), and DiskStore rejecting valid Recorder dataset names ([#5264](https://github.com/mesa/mesa/pull/5264)). SQLRecorder now also needs to create its database folder ([#5390](https://github.com/mesa/mesa/pull/5390)). | 5 merged, 1 open |
| [ToolIndex](https://github.com/OpenRootdev/toolindex) | Added the Open Context Memory listing, with install steps, setup notes and honest limits, then fixed the review warnings with a release and listing badge ([#703](https://github.com/OpenRootdev/toolindex/pull/703)). | Merged |
| [Mesa-LLM](https://github.com/mesa/mesa-llm) | Fixed the `LLMAgent.step()` wrapper forwarding step arguments into `pre_step()` and `post_step()`, which crashed parameterised steps ([#412](https://github.com/mesa/mesa-llm/pull/412)). | Open |
| [A2A Python SDK](https://github.com/a2aproject/a2a-python) | Made REST and JSON-RPC transports ignore foreign-domain `ErrorInfo` entries, so gateway errors cannot hide the real A2A error type or metadata ([#1758](https://github.com/a2aproject/a2a-python/pull/1758)). | Open |
| [freefall](https://github.com/walidboulanouar/freefall) | Expanded credential redaction for GitHub, Google OAuth, AWS, GitLab, npm, PyPI and Docker token shapes, with a linked bottleneck issue ([#261](https://github.com/walidboulanouar/freefall/pull/261)). | Open |

---

## GitHub Stats and Activity

<p align="center">
  <img height="165" src="./stats.svg" alt="GitHub stats" />
  <img height="165" src="./profile-summary-card-output/github_dark/2-most-commit-language.svg" alt="Most commit language" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=prajwalsinha-ai&hide_border=true&background=0D1117&ring=58A6FF&fire=58A6FF&currStreakNum=FFFFFF&sideNums=FFFFFF&currStreakLabel=58A6FF&sideLabels=C9D1D9&dates=8B949E" alt="GitHub streak" />
</p>
