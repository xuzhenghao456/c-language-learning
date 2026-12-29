# Setup Checklist (Windows)

## 1. GitHub account (do this first)

1. Open https://github.com/signup in your browser.
2. Pick a username (this is public — use something clean, e.g. `xu-learns-c`).
3. Use an email you check often. Do NOT share your password with anyone, including me.
4. Verify the email GitHub sends you.
5. Tell me your username — then I can help you create the repo.

## 2. Create the repo on GitHub

1. Click **+ → New repository**.
2. Name: `c-language-learning`
3. Description: `Learning C from zero for 专升本 Software Engineering (2028).`
4. Choose **Public**.
5. Tick **Add a README file**.
6. Create repository.

## 3. Put these starter files in

Upload the files from this folder (`README.md`, `PROGRESS.md`, `01-hello-world/hello.c`, `02-variables/variables.c`) via **Add file → Upload files**, or use Git (step 4).

## 4. Install Git + a C compiler on your laptop (next step)

Your laptop currently has no `git`, `gcc`, or VS Code on PATH, so we install them next:

- Git for Windows: https://git-scm.com/download/win
- MinGW-w64 GCC (or install VS Code + the C/C++ extension, which guides you to a compiler)

Once installed, the daily workflow is:

```bash
git clone https://github.com/<your-username>/c-language-learning.git
cd c-language-learning
# edit a .c file, compile and test it
git add .
git commit -m "Learned variables: int, double, char"
git push
```

## 5. Student Developer Pack (January, with the repo)

Apply at https://github.com/settings/education/benefits with a dated student ID photo (or class schedule / transcript / school email). Benefits: free GitHub Pro, Copilot Student, JetBrains IDEs, $100 Azure credit.
