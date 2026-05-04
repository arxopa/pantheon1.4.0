- [x] Verify that the copilot-instructions.md file in the .github directory is created.
- [x] Clarify Project Requirements.
- [x] Scaffold the Project.
- [x] Customize the Project.
- [x] Install Required Extensions.
- [x] Compile the Project.
      Verified with `npm run check`, which runs `typecheck`, `format:check`, and `build` successfully.
- [x] Create and Run Task.
      Added the VS Code task `check` in `.vscode/tasks.json` and validated it successfully.
- [ ] Launch the Project.
      Left pending because launch/debug mode still requires explicit user confirmation.
- [x] Ensure Documentation is Complete.
      README and this file were synchronized with the current validated project state.

## DeepSeek Report Discipline

- Before claiming any phase as completed, verify the implementing code paths exist in the repository, not only in prior reports or chat summaries.
- When DeepSeek-facing project status changes, update `docs/lastchanges.md` and `docs/fullreportfordeepseek.md` in the same work slice.
- Before asking DeepSeek for approval, create or refresh `docs/temp-deepseek-report.md` as a short delta-only approval brief for the current slice.
- `docs/temp-deepseek-report.md` must contain only the current request type, scope, completed changes since last approval, current validation status, outstanding issues, next steps, and optional notes for DeepSeek. Do not duplicate the full history from `docs/lastchanges.md` or `docs/fordeepseek.md`.
- In the same work slice, copy the substantive contents of the current `docs/temp-deepseek-report.md` into a new latest entry in `docs/lastchanges.md` so DeepSeek can still see the approval delta even if the temporary file is not visible externally.
- When rolling the latest snapshot into history, use `npm run report:deepseek -- --source <snapshot.md> --title <entry title>` so `docs/fordeepseek.md` stays synchronized automatically.
- Do not restart an earlier specialist-agent phase just because a previous assistant message forgot existing work. First audit the code surface, tests, admin UI, and runtime endpoints that would prove the phase.
- If reports and code diverge, treat code as the source of truth, then correct the reports immediately.
- Distinguish project-stage completion from specialist-agent roadmap completion. A stable accepted round may still leave future specialist phases in backlog without making the current round incomplete.
- Distinguish global platform phases from specialist-agent sub-phases. Never map one numbering system onto the other without naming the subsystem explicitly.
- After DeepSeek approval, replace or remove `docs/temp-deepseek-report.md` on the next slice instead of letting it become a second permanent history log.

- Work through each checklist item systematically.
- Keep communication concise and focused.
- Follow development best practices.
