# HeyPipCode

**HeyPipCode** is a code review skill for Claude. Paste code, a diff or a pull request and ask for a review (or just say "HeyPipCode"), and Claude checks it the way a careful senior engineer would: correctness first, then security, performance, readability and tests.

It works with any programming language and answers in the language you write in.

## What you get

- **A short verdict**: the overall impression and whether the change is safe to merge.
- **Findings sorted by severity**: critical, important, minor and optional ideas, each with the file and line.
- **A concrete scenario for every bug**: which input or state triggers it, so there are no invented problems.
- **A fix in code** for every finding, not general advice.
- **What was done well**, when there is something worth pointing out.

## What it checks

1. **Correctness**: logic errors, empty values, edge cases, error handling, leaked resources and race conditions.
2. **Security**: injection, unsafe output of user data, secrets in code or logs, missing input validation and access checks, weak cryptography.
3. **Performance**: needless complexity, repeated database queries, repeated work in loops, blocking calls in asynchronous code, unbounded caches.
4. **Readability**: naming, function size, duplication, dead code and the conventions of each language.
5. **Tests**: uncovered branches and the most valuable test to add next.

## Privacy

HeyPipCode is a single instruction file for Claude. It holds only written instructions: nothing runs on your computer, and your code is not sent to any outside service: the review happens inside your normal Claude conversation.

## По-русски

**HeyPipCode** — скилл для ревью кода. Вставьте код, diff или pull request и попросите ревью (или просто напишите «HeyPipCode»). Claude проверит корректность, безопасность, производительность, читаемость и тесты, отсортирует находки по серьёзности и к каждой даст исправление в коде. Работает с любым языком и отвечает на языке запроса.

## License

MIT, Pip-Skill.
