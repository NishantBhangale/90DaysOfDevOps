# Day 46 – Reusable Workflows & Composite Actions

## Task
You've been writing workflows from scratch every time. In the real world, teams **don't repeat themselves** — they create reusable workflows that any repo can call like a function. Today you learn `workflow_call` and composite actions.

---

## Expected Output
- A reusable workflow and a caller workflow in your `github-actions-practice` repo
- A custom composite action
- A markdown file: `day-46-reusable-workflows.md`

---

## Challenge Tasks

### Task 1: Understand `workflow_call`
Before writing any code, research and answer in your notes:
1. What is a **reusable workflow**?
   - It's a workflow written once so that other workflows can call it, like a function. Instead of copying the same build, test or deploy jobs into every repo, we define them in one place and call them wherever needed.
     Updating it in one place updates every caller.
2. What is the `workflow_call` trigger?
   - It's the trigger that makes a workflow callable by other workflows. Without on: workflow_call, the file can't be reused.
     
3. How is calling a reusable workflow different from using a regular action (`uses:`)?
    | | Action | Reusable workflow |
    |---|---|---|
    | Where `uses:` goes | At **step** level | At **job** level |
    | What it is | A single step inside a job | One or more complete jobs |
    | Where it runs | On the caller job's runner | On its own runner(s), as defined in the called workflow |
    | Reference format | `actions/checkout@v4` | `org/repo/.github/workflows/build.yml@main` or `./.github/workflows/build.yml` |
    | Passing data | `with:` | `with:` for inputs, `secrets:` (or `secrets: inherit`) for secrets |
    
    ## Examples
    
    ### Using a regular action (step level)
    
    ```yaml
    jobs:
      build:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4
    ```
    
    ### Calling a reusable workflow (job level)
    
    ```yaml
    jobs:
      call-build:
        uses: ./.github/workflows/build.yml
        with:
          node-version: "22"
        secrets: inherit
    ```
4. Where must a reusable workflow file live?
     - In the .github/workflows/ directory of a repository, and directly in that folder, since subfolders aren't supported. The caller can be in the same repo
    ---
 ### Task 2: Create Your First Reusable Workflow
  Create `.github/workflows/reusable-build.yml`:
    1. Set the trigger to `workflow_call`
    2. Add an `inputs:` section with:
       - `app_name` (string, required)
       - `environment` (string, required, default: `staging`)
    3. Add a `secrets:` section with:
       - `docker_token` (required)
    4. Create a job that:
       - Checks out the code
       - Prints `Building <app_name> for <environment>`
       - Prints `Docker token is set: true` (never print the actual secret)
    
  **Verify:** This file alone won't run — it needs a caller. That's next.
<img width="785" height="791" alt="image" src="https://github.com/user-attachments/assets/71f092fb-1caf-423e-9c07-f541bdc76da7" />

      ---
   

### Task 3: Create a Caller Workflow
Create `.github/workflows/call-build.yml`:
1. Trigger on push to `main`
2. Add a job that uses your reusable workflow:
   ```yaml
   jobs:
     build:
       uses: ./.github/workflows/reusable-build.yml
       with:
         app_name: "my-web-app"
         environment: "production"
       secrets:
         docker_token: ${{ secrets.DOCKER_TOKEN }}
   ```
3. Push to `main` and watch it run

**Verify:** In the Actions tab, do you see the caller triggering the reusable workflow? Click into the job — can you see the inputs printed?

<img width="785" height="486" alt="image" src="https://github.com/user-attachments/assets/11bf50ae-cc1c-457c-9bb4-eafffd3a6679" />

<img width="1788" height="677" alt="image" src="https://github.com/user-attachments/assets/dc1212f8-1f3f-4049-b0b5-5a1d14fb5717" />


---

### Task 4: Add Outputs to the Reusable Workflow
Extend `reusable-build.yml`:
1. Add an `outputs:` section that exposes a `build_version` value
2. Inside the job, generate a version string (e.g., `v1.0-<short-sha>`) and set it as output
3. In your caller workflow, add a second job that:
   - Depends on the build job (`needs:`)
   - Reads and prints the `build_version` output

**Verify:** Does the second job print the version from the reusable workflow?
<img width="1130" height="842" alt="image" src="https://github.com/user-attachments/assets/d86a7998-3b01-45e9-aa65-c2c95b5f5f3b" />

<img width="1094" height="534" alt="image" src="https://github.com/user-attachments/assets/f3c8611c-84bc-4f19-a84b-ad3d4476eedc" />

<img width="1094" height="273" alt="image" src="https://github.com/user-attachments/assets/6ae54bb9-b980-482a-b012-b192d1b8c220" />


---

### Task 5: Create a Composite Action
Create a **custom composite action** in your repo at `.github/actions/setup-and-greet/action.yml`:
1. Define inputs: `name` and `language` (default: `en`)
2. Add steps that:
   - Print a greeting in the specified language
   - Print the current date and runner OS
   - Set an output called `greeted` with value `true`
3. Use the composite action in a new workflow with `uses: ./.github/actions/setup-and-greet`

<img width="1016" height="781" alt="image" src="https://github.com/user-attachments/assets/57c3bcaa-0e80-4717-bfe4-1551051052ae" />

<img width="1016" height="781" alt="image" src="https://github.com/user-attachments/assets/c2bb3ca0-f78e-412a-9cc4-375fa4b67f30" />


**Verify:** Does your custom action run and print the greeting?

<img width="1288" height="842" alt="image" src="https://github.com/user-attachments/assets/990b8052-cb18-461c-abe1-7788e06b974b" />

---

### Task 6: Reusable Workflow vs Composite Action
Fill this in your notes:

| | Reusable Workflow | Composite Action |
|---|---|---|
| Triggered by | `workflow_call` | `uses:` in a step |
| Can contain jobs? | Yes, one or more jobs, each with its own runner | No, only steps |
| Can contain multiple steps? | Yes, inside its jobs | Yes, and every `run:` step needs `shell:` |
| Lives where? | `.github/workflows/` (directly in that folder, no subfolders) | Any folder with an `action.yml`, usually `.github/actions/<name>/action.yml` |
| Can accept secrets directly? | Yes, through a `secrets:` block under `workflow_call` | No, there is no `secrets:` block, so pass them as inputs or `env:` |
| Best for | Reusing a whole pipeline (build, test, deploy) across workflows or repos | Reusing a group of steps inside a job (setup, install tools, greet) |

---

## Hints
- Reusable workflows must be in `.github/workflows/` directory
- Caller syntax: `uses: ./.github/workflows/file.yml` (same repo) or `uses: org/repo/.github/workflows/file.yml@main` (cross-repo)
- Composite action: `action.yml` with `runs: using: "composite"`
- Reusable workflow outputs: `on: workflow_call: outputs: name: value: ${{ jobs.job-id.outputs.name }}`
- A reusable workflow can be called by at most 20 unique caller workflows in a single run

---

## Documentation
Create `day-46-reusable-workflows.md` with:
- Your reusable workflow and caller workflow YAML
- Your composite action YAML
- The comparison table from Task 6
- Screenshot of the caller workflow triggering the reusable one

---

## Submission
1. Add `day-46-reusable-workflows.md` to `2026/day-46/`
2. Commit and push to your fork

---

## Learn in Public
Share how you built your first reusable workflow on LinkedIn — this is a real production skill.

`#90DaysOfDevOps` `#DevOpsKaJosh` `#TrainWithShubham`

Happy Learning!
**TrainWithShubham**
