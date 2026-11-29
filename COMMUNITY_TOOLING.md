# Open Source Community & Educational Tooling

Contributions covering web interface maintenance, XSS remediation, and UI rendering optimizations across SugarLabs and the Linux Foundation's AsyncAPI initiative.

---

### Repo: `sugarlabs/musicblocks`

Visual programming environment for educational music composition.

#### Pull Requests Authored (Merged)
* [#7160](https://github.com/sugarlabs/musicblocks/pull/7160) - Optimized canvas rendering loops by migrating from blocking `setTimeout` calls to `requestAnimationFrame`.
* [#7125](https://github.com/sugarlabs/musicblocks/pull/7125) - Remediated DOM-based XSS vulnerabilities across UI widgets by replacing raw `innerHTML` injections with programmatic DOM node generation.
* [#7110](https://github.com/sugarlabs/musicblocks/pull/7110) - Refactored `js/activity.js` to eliminate unsafe `innerHTML` string concatenation.

#### Security Issues Created
* [#7153](https://github.com/sugarlabs/musicblocks/issues/7153) - Proposed migrating rendering timers to `requestAnimationFrame` to eliminate frame stutter (fixed via PR #7160).
* [#7122](https://github.com/sugarlabs/musicblocks/issues/7122) - Audited and reported remaining `innerHTML` XSS vectors across UI widget modules (fixed via PR #7125).
* [#7109](https://github.com/sugarlabs/musicblocks/issues/7109) - Documented DOM XSS vulnerabilities in activity initialization (fixed via PR #7110).

---

### Initiative: AsyncAPI (Linux Foundation)

Event-driven architecture specifications and conference portals.

#### Repo: `asyncapi/conference-website`

##### Pull Requests Authored (Merged)
* [#912](https://github.com/asyncapi/conference-website/pull/912) - Fixed Tailwind CSS transition property typo on `PastEditionCard` to restore hover animations.

##### Issues Created
* [#909](https://github.com/asyncapi/conference-website/issues/909) - Documented transition property syntax error breaking edition cards (fixed via PR #912).
