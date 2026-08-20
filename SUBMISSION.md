# Challenge 5 Submission

This repository includes a persistent **dark-mode toggle** added to the DevMarket React/Vite application at `Milestone 05/Build-Resilient-API-Service-Layer`.

The feature is implemented at the application shell and navigation levels. It reads the saved theme from `localStorage` during initialization, persists changes under the `devmarket-theme` key, updates the control label and accessible name, and applies scoped dark-mode styling across shared UI states.

The implementation was verified with:

```bash
cd "Milestone 05/Build-Resilient-API-Service-Layer"
npm install
npm run build
```

The required interaction log is available at `Milestone 05/Build-Resilient-API-Service-Layer/PROMPTS.md`. The local demonstration video shows the verified dark-mode state and the completed audit log. The generated evidence PDF is included at the repository root as `assignment-evidence.pdf`.

The first three evidence pages in the PDF are explicitly marked as requiring genuine authenticated VS Code/Copilot captures. They are not fabricated; the sandbox cannot access the user’s VS Code/Copilot session. If the course platform requires those literal screenshots, capture them locally and replace pages 1–3 before submission.
