# Git workflow practice

This guide records a safe contribution workflow for the music trends analytics project.

1. Synchronize local `main` with `origin/main`.
2. Create a descriptive feature branch for each focused task.
3. Keep changes small and avoid committing generated databases or temporary files unnecessarily.
4. Inspect staged changes and run relevant data and application checks.
5. Commit with a message that explains the change.
6. Push the branch and open a pull request targeting `main`.
7. Review the diff, resolve feedback, and verify the application still runs.
8. Merge only when checks pass and the pull request is mergeable.
9. Update local `main` and delete the merged branch.

When changing analytics outputs, verify that source data, transformation logic, and documented KPIs remain consistent.
