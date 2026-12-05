# Day 41 – Triggers & Matrix Builds

## Task
Your pipeline runs on push. Today you learn **every way to trigger a workflow** and how to run jobs across multiple environments at once.

---

## Expected Output
- New workflow files in your `github-actions-practice` repo
- A markdown file: `day-41-triggers.md`

---

## Challenge Tasks

### Task 1: Trigger on Pull Request
1. Create `.github/workflows/pr-check.yml`
2. Trigger it only when a pull request is **opened or updated** against `main`
3. Add a step that prints: `PR check running for branch: <branch name>`
4. Create a new branch, push a commit, and open a PR
5. Watch the workflow run automatically

  <img width="1148" height="737" alt="image" src="https://github.com/user-attachments/assets/c70ac0f4-d51b-4d0f-8d6e-12c1eaca6397" />

  <img width="1845" height="645" alt="image" src="https://github.com/user-attachments/assets/9404f8b8-3bf2-42f8-910c-dd4031239922" />


**Verify:** Does it show up on the PR page?
  <img width="1353" height="296" alt="image" src="https://github.com/user-attachments/assets/91ab994b-4a7f-429b-8d1c-da3d0ea6bfe2" />

---

### Task 2: Scheduled Trigger
1. Add a `schedule:` trigger to any workflow using cron syntax
2. Set it to run every day at midnight UTC

<img width="1219" height="522" alt="image" src="https://github.com/user-attachments/assets/4297b573-e400-452b-bebf-5229fa9ea877" />

3. Write in your notes: 00
<img width="879" height="407" alt="image" src="https://github.com/user-attachments/assets/cba19a50-d727-473f-915f-fc6dfd6e6aeb" />

---

### Task 3: Manual Trigger
1. Create `.github/workflows/manual.yml` with a `workflow_dispatch:` trigger
2. Add an **input** that asks for an `environment` name (staging/production)
3. Print the input value in a step
4. Go to the **Actions** tab → find the workflow → click **Run workflow**

**Verify:** Can you trigger it manually and see your input printed?
<img width="1216" height="523" alt="image" src="https://github.com/user-attachments/assets/f2af1859-a816-4cab-89cb-c45208411f96" />

<img width="1829" height="729" alt="image" src="https://github.com/user-attachments/assets/6c51316b-7a85-4418-b3fc-4c75933739be" />

<img width="1829" height="729" alt="image" src="https://github.com/user-attachments/assets/61cb7129-96c9-4d4e-b2df-eb0236e6849a" />


---

### Task 4: Matrix Builds
Create `.github/workflows/matrix.yml` that:
1. Uses a matrix strategy to run the same job across:
   - Python versions: `3.10`, `3.11`, `3.12`
2. Each job installs Python and prints the version
3. Watch all 3 run in parallel

<img width="1830" height="584" alt="image" src="https://github.com/user-attachments/assets/cf056f56-462a-4ca7-8714-32ac87994cd2" />
<img width="1830" height="624" alt="image" src="https://github.com/user-attachments/assets/c6cb220e-c418-48d5-b339-2a4e12b6212b" />

Then extend the matrix to also include 2 operating systems — how many total jobs run now?

<img width="1219" height="526" alt="image" src="https://github.com/user-attachments/assets/e4a5c916-b4cb-4e70-81b3-369d487a60c1" />

<img width="1830" height="624" alt="image" src="https://github.com/user-attachments/assets/daa65975-b0a1-4c5a-bcc3-4447b99eb2ba" />

---

### Task 5: Exclude & Fail-Fast
1. In your matrix, **exclude** one specific combination (e.g., Python 3.10 on Windows)
2. Set `fail-fast: false` — trigger a failure in one job and observe what happens to the rest
<img width="1021" height="542" alt="image" src="https://github.com/user-attachments/assets/1ec10cc7-4f03-4780-a7da-63f6ca04f626" />
<img width="1021" height="840" alt="image" src="https://github.com/user-attachments/assets/267a27b3-5565-4e03-ac08-3ffe69e45338" />

fail-fast: true
<img width="1067" height="687" alt="image" src="https://github.com/user-attachments/assets/9b1bed3f-2d36-4541-be17-573c45483956" />

<img width="1067" height="687" alt="image" src="https://github.com/user-attachments/assets/58c0ded2-e66c-48b8-9d3b-7e9c5aa2aea1" />



3. Write in your notes: What does `fail-fast: true` (the default) do vs `false`?
- so with failfast: false - other jobs will contunue to run only failed job mark as fail.
- so with failfast: true - other jobs will cancelled if 1 job gets failed.

---

## Hints
- PR trigger: `on: pull_request: branches: [main]`
- Cron trigger: `on: schedule: - cron: '0 0 * * *'`
- Manual trigger: `on: workflow_dispatch: inputs:`
- Matrix: `strategy: matrix: python-version: [...]`
- Exclude: `exclude: - os: windows-latest python-version: "3.10"`

---

## Documentation
Create `day-41-triggers.md` with:
- Each workflow YAML
- Screenshots of runs
- The cron expression answer from Task 2

---

## Submission
1. Add `day-41-triggers.md` to `2026/day-41/`
2. Commit and push to your fork

---

## Learn in Public
Share your matrix build screenshot — seeing multiple jobs run in parallel for the first time is a great moment.

`#90DaysOfDevOps` `#DevOpsKaJosh` `#TrainWithShubham`

Happy Learning!
**TrainWithShubham**
