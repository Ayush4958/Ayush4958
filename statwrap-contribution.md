# My Contributions to StatWrap (StatTag)

Contributions cover performance engineering, core dependency migrations (Electron, React), multi-language parser integrations, security safeguards, and community reviews in `StatTag/StatWrap`.

---

### Repo: `StatTag/StatWrap`

#### Pull Requests Authored

##### Merged
* [#479](https://github.com/StatTag/StatWrap/pull/479) - Re-enabled and hardened `SearchService` query caching with invalidation safety and race guards, reducing repeated query latency by 50x.
* [#457](https://github.com/StatTag/StatWrap/pull/457) - Added unit test coverage for path conversion utilities (`absoluteToRelativePathForAssetGroups`) in `app/utils/project.js`.
* [#453](https://github.com/StatTag/StatWrap/pull/453) - Configured ESLint to strictly enforce curly braces across all inline control statements to prevent logic bugs.
* [#446](https://github.com/StatTag/StatWrap/pull/446) - Resolved recursion bottlenecks during large project imports by decoupling AST generation ($O(N \cdot H)$) and adding a 10k-file circuit breaker.
* [#392](https://github.com/StatTag/StatWrap/pull/392) - Modernized Electron architecture to the latest stable release, refactoring window creation into promise-based workflows.
* [#385](https://github.com/StatTag/StatWrap/pull/385) - Upgraded core React dependencies to modern stable releases and updated component property lifecycles across the application.
* [#368](https://github.com/StatTag/StatWrap/pull/368) - Added Java language detection and UI icon assets for project workspace views.
* [#367](https://github.com/StatTag/StatWrap/pull/367) - Fixed raw JSON output in project logs, formatting `categories` and `description` attributes cleanly in the UI.
* [#364](https://github.com/StatTag/StatWrap/pull/364) - Introduced Rust language parser and file tracking support across the analysis engine.
* [#356](https://github.com/StatTag/StatWrap/pull/356) - Added SQL dialect support for scanning database assets and basic I/O operations.
* [#343](https://github.com/StatTag/StatWrap/pull/343) - Fixed layout bug on the Dashboard page where the topic input container was constrained to 10% of its available width.
* [#342](https://github.com/StatTag/StatWrap/pull/342) - Integrated Go language detection and AST asset scanning with associated unit tests.
* [#339](https://github.com/StatTag/StatWrap/pull/339) - Fixed UI layout overflow where user notes on the People page expanded beyond their parent container boundaries.
* [#336](https://github.com/StatTag/StatWrap/pull/336) - Implemented metadata scanning to automatically extract and suggest contributor names from RMarkdown and Quarto headers.
* [#327](https://github.com/StatTag/StatWrap/pull/327) - Built security warning system that alerts users when sensitive or confidential files are inadvertently tracked by Git.

##### In Review / Open
* [#495](https://github.com/StatTag/StatWrap/pull/495) - Fixed search index cache pollution by ensuring project metadata, notes, and asset groups are purged from FlexSearch when a project is removed.
* [#492](https://github.com/StatTag/StatWrap/pull/492) - Offloaded Git version control status checks for the Reproducibility Checklist to background workers to eliminate UI thread freezing.

#### Pull Requests Reviewed & Triaged (Non-Author)
* [#335](https://github.com/StatTag/StatWrap/pull/335) - **UX Review** - Advised on button hierarchy and proposed vertical layout for workflow filter actions (adopted by project maintainer).
* [#365](https://github.com/StatTag/StatWrap/pull/365) - **Code Review** - Guided contributor on file structure conventions for adding C++ language icon assets and configuration mappings.
* [#411](https://github.com/StatTag/StatWrap/pull/411) - **Triage** - Flagged stale PR addressing closed dependency scanning issues to keep maintenance backlog clean.

#### Issues & Proposals
* [#400](https://github.com/StatTag/StatWrap/issues/400) - Authored technical evaluation and architectural migration roadmap for upgrading StatWrap to React 19.
* [#357](https://github.com/StatTag/StatWrap/issues/357) - Reported raw JSON serialization bug in project log metadata views (fixed via PR #367).
* [#338](https://github.com/StatTag/StatWrap/issues/338) - Reported CSS width constraint bug on Dashboard topic inputs (fixed via PR #343).
* [#334](https://github.com/StatTag/StatWrap/issues/334) - Reported lack of whitespace truncation and sanitization in Project and People note creation.
* [#333](https://github.com/StatTag/StatWrap/issues/333) - Documented note container DOM overflow bug on the People page (fixed via PR #339).
