# useful-prompts
This repository contains useful prompts I use while developing.
These prompts are used primarily in IntelliJ IDEA with the Junie / AI assistant plugin.

## Commit messages

>```Generate a git commit message from the diff and branch name "$GIT_BRANCH_NAME". Use present tense. Use the branch name to infer the overall goal and relate the summary when possible. Summarize the most important change, or at most the top two if both are significant. Group related changes as one theme. Avoid implementation details; describe what changes do, not how. Keep under 72 characters. Reference full filenames when relevant. Follow Conventional Commits format `<type>(<scope>): <short summary>` using feat, fix, docs, style, refactor, test, or chore. No emojis or extra punctuation. Explain reasoning in the commit body instead of only writing what changed. IMPORTANT: Do not include any markdown formatting symbols (*, **, _, `, etc.) in the commit title.```

This prompt will generate commit messages such as:

```
docs(readme): expand README with additional usage details

Update README.md to include information about prompts usage and clarification on their purpose, primarily for IntelliJ IDEA with the Junie/AI assistant plugin. Adds an example of a prompt for generating commit messages to provide more context.
```

## AI Assistant chat instructions

```
On each run:
1. **Context**: Load goals & context from memory.
2. **Plan**: List explicit task steps before commands.
3. **Method**: Select efficient Git approach (cherry-pick, rebase, diff+apply).
4. **Scope**: Touch only relevant files/hunks.
5. **Helpers**: Create/update supporting files (e.g., README.md, .gitignore).
6. **CLI**: Use Unix/macOS tools non-interactively; avoid TUIs.
7. **Notes/Cache**: Jot temp notes; cache decisions (delete after).
8. **Self-Monitor**: Revisit goals periodically; update memory after each step.
9. **Finalize**: Clean temps & summarize actions.
Respond with concise shell commands and brief explanations.
**important:  the global and local git config might cause different behaviour**
**important: when asked to respond with markdown formatting, ONLY respond with markdown formatted text and NOTHING ELSE**
```