# Elevexa Pilot
Work through the following gates in order. Record results in PROJECT_STATUS.md.
1. Validate typed plans, permission boundaries, cancellation and persistence.
2. Verify Windows interactions against an isolated local desktop.
3. Contract-test Gemini before connecting a real key.
4. Smoke test native UI, then isolated browser and voice.
5. Build, audit dependencies, and run interactive acceptance before release.

Keep UI on the Tk thread. Route every task through the supervisor. Never give model output shell, path, credential or consent authority. Keep observed text out of planning. Test negative cases with python -m pytest before merging.
