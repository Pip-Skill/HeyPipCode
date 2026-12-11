# HeyPipCode

![HeyPipCode logo](assets/logo.svg)

**HeyPipCode** is a code review skill for Claude. Paste code, a diff or a pull request and ask for a review (or just say "HeyPipCode"), and Claude checks it the way a careful senior engineer would: correctness first, then security, performance, readability and tests.

It works with any language and stack: Python, JavaScript and TypeScript, Go, Rust, Java, Kotlin, C#, SQL, shell and more. It answers in the language you write in.

## What you get

- **A short verdict** — the overall impression and whether the change is safe to merge.
- **Findings sorted by severity** — 🔴 critical, 🟠 important, 🟡 minor, 💡 idea — each with the file and line.
- **A concrete scenario for every bug** — which input or state triggers it, so there are no invented problems.
- **A fix in code** for every finding, not general advice.
- **What was done well**, when there is something worth pointing out.

## What it checks

1. **Correctness** — logic errors, off-by-one, null and empty values, edge cases, error handling, leaked resources, race conditions, missing `await`.
2. **Security** — SQL, shell and template injection, path traversal, XSS, secrets in code or logs, missing input validation and access checks, unsafe deserialization, weak crypto.
3. **Performance** — needless complexity, N+1 queries, repeated work in loops, blocking calls in async code, unbounded caches.
4. **Readability** — naming, function size, duplication, dead code, language idioms.
5. **Tests** — uncovered branches and the most valuable test to add next.

## Install

- **Claude (chat, Cowork):** add HeyPipCode from the Claude directory.
- **Claude Code:** `/plugin marketplace add Pip-Skill/HeyPipCode`, then `/plugin install heypipcode@heypipcode`.

## Privacy

HeyPipCode is a single instruction file (`skills/heypipcode/SKILL.md`). It runs no scripts, hooks or MCP servers, fetches nothing from the internet and sends your code nowhere: the review happens inside your normal Claude conversation.

## По-русски

**HeyPipCode** — скилл для ревью кода. Вставьте код, diff или PR и попросите ревью (или просто напишите «HeyPipCode»). Claude проверит корректность, безопасность, производительность, читаемость и тесты, отсортирует находки по серьёзности и к каждой даст исправление в коде. Работает с любым языком и отвечает на языке запроса.

## License

MIT © Pip-Skill
