# .NET + Husky Example

This project demonstrates using Husky to run `dotnet test` as a pre-commit hook in a .NET project.

## How it works
- On every `git commit`, Husky runs `dotnet test`.
- If tests fail, the commit is blocked.

## Setup (already done for you)
- .NET project initialized
- Husky installed and configured
- Pre-commit hook runs `dotnet test`

## Usage
1. Make changes and stage them (`git add .`).
2. Commit (`git commit -m "your message"`).
3. Husky will run `dotnet test` before the commit is finalized.

## Notes
- Husky v9+ shows deprecation warnings for shell lines in hooks, but the hook still works.
- For Windows, ensure you have Git Bash or a compatible shell for hook scripts.

---

For more details, see Husky documentation: https://typicode.github.io/husky/#/
