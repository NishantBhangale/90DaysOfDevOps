# Day 44 – Secrets, Artifacts & Running Real Tests in CI

## Task
Today your pipeline starts doing **real work** — storing sensitive values securely, saving build outputs, and running actual tests from your previous days.

---

## Expected Output
- New workflow files in your `github-actions-practice` repo
- A markdown file: `day-44-secrets-artifacts.md`
- A passing test run in CI

---

## Challenge Tasks

### Task 1: GitHub Secrets
1. Go to your repo → Settings → Secrets and Variables → Actions
2. Create a secret called `MY_SECRET_MESSAGE`
3. Create a workflow that reads it and prints: `The secret is set: true` (never print the actual value)
4. Try to print `${{ secrets.MY_SECRET_MESSAGE }}` directly — what does GitHub show?

<img width="956" height="776" alt="image" src="https://github.com/user-attachments/assets/431570c6-a508-4c7b-9da1-732abb811190" />
<img width="956" height="776" alt="image" src="https://github.com/user-attachments/assets/18d9fcdc-841b-4e9b-a520-01a8ef598360" />

Write in your notes: Why should you never print secrets in CI logs?
- we should never print secrets in CI logs because logs are widely visible, stored long-term, and automatic masking can be easily bypassed
---

### Task 2: Use Secrets as Environment Variables
1. Pass a secret to a step as an environment variable
2. Use it in a shell command without ever hardcoding it
3. Add `DOCKER_USERNAME` and `DOCKER_TOKEN` as secrets (you'll need these on Day 45)
   <img width="1606" height="776" alt="image" src="https://github.com/user-attachments/assets/25c29b3c-8a8a-4194-a476-bf27b6e0e90d" />

---

### Task 3: Upload Artifacts
1. Create a step that generates a file — e.g., a test report or a log file
2. Use `actions/upload-artifact` to save it
3. After the workflow runs, download the artifact from the Actions tab

<img width="881" height="626" alt="image" src="https://github.com/user-attachments/assets/01630afc-1585-4c06-8583-15086caed10c" />

**Verify:** Can you see and download it from GitHub?
<img width="1775" height="910" alt="image" src="https://github.com/user-attachments/assets/4b6d1ee2-2545-43a6-9555-a122c09f88f9" />

---

### Task 4: Download Artifacts Between Jobs
1. Job 1: generate a file and upload it as an artifact
2. Job 2: download the artifact from Job 1 and use it (print its contents)

<img width="881" height="710" alt="image" src="https://github.com/user-attachments/assets/7e93f0a0-f6d8-410e-9992-1e5be4dff742" />
<img width="1811" height="945" alt="image" src="https://github.com/user-attachments/assets/efba7528-a7f1-43ab-b0c2-13c8eb3153e5" />

Write in your notes: When would you use artifacts in a real pipeline?
- In a real CI/CD pipeline, we use artifacts whenever we need to persist files after a job finishes—either to pass compiled outputs to downstream jobs or to inspect diagnostic reports later.
---

### Task 5: Run Real Tests in CI
Take any script from your earlier days (Python or Shell) and run it in CI:
1. Add your script to the `github-actions-practice` repo
2. Write a workflow that:
   - Checks out the code
   - Installs any dependencies needed
   - Runs the script
   - Fails the pipeline if the script exits with a non-zero code
3. Intentionally break the script — verify the pipeline goes red

<img width="764" height="470" alt="image" src="https://github.com/user-attachments/assets/327fb434-f7eb-4bf3-b449-2ffebadb4c02" />
<img width="764" height="759" alt="image" src="https://github.com/user-attachments/assets/408b215e-b860-403c-a178-0466ad1b4ff8" />
<img width="1811" height="826" alt="image" src="https://github.com/user-attachments/assets/7147294d-3be6-4a1a-ae96-4c4389301fe4" />

4. Fix it — verify it goes green again
<img width="1837" height="906" alt="image" src="https://github.com/user-attachments/assets/2ecdf547-6fcb-4f4d-8437-e8eb9f7bbfc5" />
---

### Task 6: Caching
1. Add `actions/cache` to a workflow that installs dependencies
2. Run it twice — observe the time difference
<img width="1837" height="995" alt="image" src="https://github.com/user-attachments/assets/4388a8f5-1b88-48aa-afdd-ed61c78ae38a" />
<img width="1837" height="995" alt="image" src="https://github.com/user-attachments/assets/019e0cee-6a47-42eb-ab4f-affa79ed7a00" />

4. Write in your notes: What is being cached and where is it stored?
- Node_modules dependency folder is stored as a compressed archive in GitHub's cloud cache storage tied to current repository
---

## Hints
- Secrets: `${{ secrets.SECRET_NAME }}`
- Upload artifact: `uses: actions/upload-artifact@v4`
- Download artifact: `uses: actions/download-artifact@v4`
- Cache: `uses: actions/cache@v4`
- GitHub masks secret values in logs automatically

---

## Documentation
Create `day-44-secrets-artifacts.md` with:
- Screenshots of artifact download
- Screenshot of your passing test run
- What you learned about secrets management

---

## Submission
1. Add `day-44-secrets-artifacts.md` to `2026/day-44/`
2. Commit and push to your fork

---

## Learn in Public
Share your first real test run passing in CI on LinkedIn.

`#90DaysOfDevOps` `#DevOpsKaJosh` `#TrainWithShubham`

Happy Learning!
**TrainWithShubham**
