# Day 47 – Advanced Triggers: PR Events, Cron Schedules & Event-Driven Pipelines

## Task
You've used `push` and basic `pull_request` triggers. But GitHub Actions supports **dozens of event types** — today you go deep into PR lifecycle events, scheduled cron jobs, and chaining workflows together.

---

## Expected Output
- Multiple workflow files demonstrating advanced triggers
- A markdown file: `day-47-advanced-triggers.md`
- At least one scheduled workflow running on your repo

---

## Challenge Tasks

### Task 1: Pull Request Event Types
Create `.github/workflows/pr-lifecycle.yml` that triggers on `pull_request` with **specific activity types**:
1. Trigger on: `opened`, `synchronize`, `reopened`, `closed`
2. Add steps that:
   - Print which event type fired: `${{ github.event.action }}`
   - Print the PR title: `${{ github.event.pull_request.title }}`
   - Print the PR author: `${{ github.event.pull_request.user.login }}`
   - Print the source branch and target branch
3. Add a conditional step that only runs when the PR is **merged** (closed + merged = true)

Test it: create a PR, push an update to it, then merge it. Watch the workflow fire each time with a different event type.

<img width="1853" height="578" alt="image" src="https://github.com/user-attachments/assets/ff5292ab-f1fe-44a5-8004-1314d087e271" />
<img width="1335" height="578" alt="image" src="https://github.com/user-attachments/assets/fbb7de8e-7e6a-4736-a02e-99fdbed60e1a" />

---

### Task 2: PR Validation Workflow
Create `.github/workflows/pr-checks.yml` — a real-world PR gate:
1. Trigger on `pull_request` to `main`
2. Add a job `file-size-check` that:
   - Checks out the code
   - Fails if any file in the PR is larger than 1 MB
3. Add a job `branch-name-check` that:
   - Reads the branch name from `${{ github.head_ref }}`
   - Fails if it doesn't follow the pattern `feature/*`, `fix/*`, or `docs/*`
4. Add a job `pr-body-check` that:
   - Reads the PR body: `${{ github.event.pull_request.body }}`
   - Warns (but doesn't fail) if the PR description is empty

**Verify:** Open a PR from a badly named branch — does the check fail?
<img width="1866" height="1003" alt="image" src="https://github.com/user-attachments/assets/991d8352-8e62-4d3e-a3fb-f55032c73525" />
<img width="1866" height="1003" alt="image" src="https://github.com/user-attachments/assets/39a98ea2-7b9f-4aa5-80ae-564ff315c719" />
<img width="1866" height="1003" alt="image" src="https://github.com/user-attachments/assets/98a0f630-d4f7-431f-a9d5-d3de4236355a" />

---

### Task 3: Scheduled Workflows (Cron Deep Dive)
Create `.github/workflows/scheduled-tasks.yml`:
1. Add a `schedule` trigger with cron: `'30 2 * * 1'` (every Monday at 2:30 AM UTC)
2. Add **another** cron entry: `'0 */6 * * *'` (every 6 hours)
3. In the job, print which schedule triggered using `${{ github.event.schedule }}`
4. Add a step that acts as a **health check** — curl a URL and check the response code

Write in your notes:
- The cron expression for: every weekday at 9 AM IST
  on:
  schedule:
    - cron: '30 3 * * 1-5'
- The cron expression for: first day of every month at midnight
  on:
  schedule:
    - cron: '0 0 1 * *'
- Why GitHub says scheduled workflows may be delayed or skipped on inactive repos
  **Auto-pause: If a public repo has no activity for 60 days, GitHub switches off its scheduled workflows on its own. This saves resources on abandoned repos.
  **Fix: Re-enable the workflow in the Actions tab, or push a new commit. Either one starts it again.
  **Busy servers: Many schedules fire at the same time, especially at the start of the hour. So runs can start late, and sometimes get dropped.
  **Best effort only: GitHub does not promise exact timing for scheduled runs.

**Important:** Also add `workflow_dispatch` so you can test it manually without waiting for the schedule.
   <img width="734" height="638" alt="image" src="https://github.com/user-attachments/assets/2300d492-505f-4d27-b1cd-e666aa393279" />

---

### Task 4: Path & Branch Filters
Create `.github/workflows/smart-triggers.yml`:
1. Trigger on push but **only** when files in `src/` or `app/` change:
   ```yaml
   on:
     push:
       paths:
         - 'src/**'
         - 'app/**'
   ```
2. Add `paths-ignore` in a second workflow that skips runs when only docs change:
   ```yaml
   paths-ignore:
     - '*.md'
     - 'docs/**'
   ```
3. Add branch filters to only trigger on `main` and `release/*` branches

   <img width="788" height="495" alt="image" src="https://github.com/user-attachments/assets/2be4386c-6427-4e60-a543-3de24e81b0d0" />

5. Test it: push a change to a `.md` file — does the workflow skip?
   <img width="1000" height="523" alt="image" src="https://github.com/user-attachments/assets/54cbce0d-e7fe-4de3-87f6-17769c3b5540" />


Write in your notes: When would you use `paths` vs `paths-ignore`?
- paths: Use it when the workflow should run only if certain files change. It is an allow-list.
  Example: run backend tests only when src/** or package.json changes.
- paths-ignore: Use it when the workflow should run on every change except certain files. It is a block-list.
  Example: run CI on everything, but skip it when only docs/** or *.md files change.

---

### Task 5: `workflow_run` — Chain Workflows Together
Create two workflows:
1. `.github/workflows/tests.yml` — runs tests on every push
2. `.github/workflows/deploy-after-tests.yml` — triggers **only after** `tests.yml` completes successfully:
   ```yaml
   on:
     workflow_run:
       workflows: ["Run Tests"]
       types: [completed]
   ```
3. In the deploy workflow, add a conditional:
   - Only proceed if the triggering workflow **succeeded** (`${{ github.event.workflow_run.conclusion == 'success' }}`)
   - Print a warning and exit if it failed

**Verify:** Push a commit — does the test workflow run first, then trigger the deploy workflow?
<img width="870" height="561" alt="image" src="https://github.com/user-attachments/assets/f35e8da5-c669-49eb-9fd4-1320c026810d" />
<img width="870" height="561" alt="image" src="https://github.com/user-attachments/assets/e9cc53e2-f8be-4858-9d49-27cb04a2a45c" />
<img width="1028" height="672" alt="image" src="https://github.com/user-attachments/assets/28c74581-6710-4b9a-9bed-3917528183b1" />
<img width="1220" height="710" alt="image" src="https://github.com/user-attachments/assets/c2252c97-1bea-4f4e-901c-aa6be226ae4c" />

---

### Task 6: `repository_dispatch` — External Event Triggers
1. Create `.github/workflows/external-trigger.yml` with trigger `repository_dispatch`
2. Set it to respond to event type: `deploy-request`
3. Print the client payload: `${{ github.event.client_payload.environment }}`
4. Trigger it using `curl` or `gh`:
   ```bash
   gh api repos/<owner>/<repo>/dispatches \
     -f event_type=deploy-request \
     -f client_payload='{"environment":"production"}'
   ```
<img width="870" height="462" alt="image" src="https://github.com/user-attachments/assets/ed11583c-76c7-4b3c-b919-751533bf86f4" />
<img width="1340" height="510" alt="image" src="https://github.com/user-attachments/assets/2ce0d99a-6dd5-40de-bfe2-9082da9bff50" />
<img width="1549" height="510" alt="image" src="https://github.com/user-attachments/assets/58871a67-8f71-41e5-85e2-f70163dfdf59" />


Write in your notes: When would an external system (like a Slack bot or monitoring tool) trigger a pipeline?
   - Slack bot: someone types /deploy prod in Slack, and the bot calls the GitHub API to start the deploy workflow.
   - Monitoring tool: an alert fires (high error rate, failed health check), and the tool triggers a rollback or diagnostic workflow.
   - Another CI/CD system or service: a build finishes in another tool, and it triggers the GitHub pipeline to continue.
   - Content or data change: a CMS publish or a new file in cloud storage triggers a rebuild.
   - Internal portal or script: a button in a company dashboard starts a release.
---

## Hints
- PR merge check: `if: github.event.pull_request.merged == true`
- Cron syntax: `minute hour day-of-month month day-of-week`
- Scheduled workflows only run on the **default branch**
- `workflow_run` gives you access to the triggering workflow's conclusion and artifacts
- `repository_dispatch` requires a personal access token with `repo` scope
- Path filters use glob patterns — `**` matches nested directories

---

## Documentation
Create `day-47-advanced-triggers.md` with:
- Your workflow YAML files
- The cron expressions from Task 3
- Screenshot of the PR checks running on a pull request
- Explanation of `workflow_run` vs `workflow_call` in your own words

---

## Submission
1. Add `day-47-advanced-triggers.md` to `2026/day-47/`
2. Commit and push to your fork

---

## Learn in Public
Share your PR validation workflow on LinkedIn — automated PR gates are a real DevOps flex.

`#90DaysOfDevOps` `#DevOpsKaJosh` `#TrainWithShubham`

Happy Learning!
**TrainWithShubham**
