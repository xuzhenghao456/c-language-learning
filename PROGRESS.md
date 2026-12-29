# Progress Log

| Date | Chapter | What I did | Stuck on |
|------|---------|------------|----------|
| 2026-12-28 | 01 Hello World | First program compiled and ran (Runoob online compiler, in Chrome); changed the text to print his own name and ran it again | — |
| 2026-12-28 | 02 Variables | int / double / char, `%d` `%.1f` `%c` | — |
| 2026-12-28 | 03 Input/output | `scanf` — program asks a question and reads the answer | — |
| 2026-12-28 | 05 Sum exercise | Hand-typed a program himself: `int a=3, b=5; int c=a+b;` — first version had 3 syntax errors (missing `()` after main, missing `;`, printf quote/argument), he fixed all three and it ran, output `c=8` | Missing `()` and `;`, printf argument placement |
| 2026-12-28 | 05 Sum exercise (scanf version) | `scanf("%d %d", &a, &b)` — first tried `"%d,%d"` with `&a,&b` inside the quotes, then fixed the quote boundary; first run gave `c=0` because the format wanted a comma but the input used a space; changed to `"%d %d"` | scanf quote boundary; format must match the input; order: input before calculating |
| 2026-12-28 | 04 If/else | Pass/fail with `if (score >= 60) ... else ...`, tested with 85 (Pass) and 45 (Fail) | — |

## Session summary — 2026-12-28, ~13:50–15:00

First C session, zero-base start. Ran in the Runoob online compiler (GitHub was
unreachable from the laptop, so the repo is still to be created).
- Hello World, then printed his own name.
- Variables: int / double / char.
- Input/output: scanf, and the lesson that the scanf format must match the input.
- Hand-typed sum program, debugged 3+ errors himself with guidance.
- If/else: pass/fail.

Core idea learned: a program is input → process → output; variables are boxes;
code runs top to bottom; errors are read, fixed, and re-run — that loop is the
real skill.

## Next up

- [ ] 03 Input/output: `scanf`, reading a number and printing it back
- [ ] 04 If/else: odd or even, pass or fail
- [ ] 05 Loops: `for` and `while`, multiplication table
-2026-12-29:创建仓库，上传了前5课的代码
