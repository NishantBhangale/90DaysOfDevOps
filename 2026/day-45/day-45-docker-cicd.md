# Day 45 – Docker Build & Push in GitHub Actions

## Task
Today you build a **complete CI/CD pipeline** — code pushed to GitHub automatically builds a Docker image and ships it to Docker Hub. No manual steps.

This is exactly what happens in real production pipelines.

---

## Expected Output
- A complete workflow: `.github/workflows/docker-publish.yml`
- Your Docker image live on Docker Hub
- A status badge in your repo README
- A markdown file: `day-45-docker-cicd.md`

---

## Challenge Tasks

### Task 1: Prepare
1. Use the app you Dockerized on Day 36 (or any simple Dockerfile)
2. Add the Dockerfile to your `github-actions-practice` repo (or create a minimal one)
3. Make sure `DOCKER_USERNAME` and `DOCKER_TOKEN` secrets are set from Day 44
<img width="955" height="345" alt="image" src="https://github.com/user-attachments/assets/9115d118-a1ea-43cf-a51e-a294e06511b7" />

---

### Task 2: Build the Docker Image in CI
Create `.github/workflows/docker-publish.yml` that:
1. Triggers on push to `main`
2. Checks out the code
3. Builds the Docker image and tags it

**Verify:** Check the build step logs — does the image build successfully?
<img width="1845" height="798" alt="image" src="https://github.com/user-attachments/assets/5ac2396d-7430-449c-91c5-50cb1265d345" />

<img width="1845" height="798" alt="image" src="https://github.com/user-attachments/assets/a71b160d-81c3-42db-88b9-20022d1b5174" />


---

### Task 3: Push to Docker Hub
Add steps to:
1. Log in to Docker Hub using your secrets
2. Tag the image as `username/repo:latest` and also `username/repo:sha-<short-commit-hash>`
3. Push both tags

**Verify:** Go to Docker Hub — is your image there with both tags?

<img width="1845" height="798" alt="image" src="https://github.com/user-attachments/assets/a6d704f7-50c9-4d61-a0a2-5885d40422d4" />
<img width="1845" height="798" alt="image" src="https://github.com/user-attachments/assets/91896fe5-10b9-4244-b06d-f60800cbbdf9" />

---

### Task 4: Only Push on Main
Add a condition so the push step only runs on the `main` branch — not on feature branches or PRs.

Test it: push to a feature branch and verify the image is built but NOT pushed.
<img width="1845" height="1006" alt="image" src="https://github.com/user-attachments/assets/0a593232-688e-41a9-a923-de51aad27bb6" />
<img width="1845" height="1020" alt="image" src="https://github.com/user-attachments/assets/f0e58e8f-dff8-43f3-b1d9-0a3f8f6be17c" />

---

### Task 5: Add a Status Badge
1. Get the badge URL for your `docker-publish` workflow from the Actions tab
2. Add it to your `README.md`
3. Push — the badge should show green

<img width="1845" height="1020" alt="image" src="https://github.com/user-attachments/assets/ccdb9280-a04d-42ec-8c1e-b60240add5ae" />
<img width="1845" height="1020" alt="image" src="https://github.com/user-attachments/assets/7db3f7e0-f973-4e02-98f8-9e08b7c580fa" />

---

### Task 6: Pull and Run It
1. On your local machine (or a cloud server), pull the image you just pushed
2. Run it
3. Confirm it works
<img width="1220" height="417" alt="image" src="https://github.com/user-attachments/assets/5a538f34-de88-4b4d-a640-1ee0faf58fa2" />
<img width="1220" height="417" alt="image" src="https://github.com/user-attachments/assets/e988c23c-f372-4937-b000-b84ecf57626f" />

Write in your notes: What is the full journey from `git push` to a running container?
* After git push the github action is triggered and the workflow runs.
* In GitHub workflow 
  - The code is checked out
     - uses: actions/checkout@v4
  - LogIn to DockerHub using secrets and variables
     - uses: docker/login-action@v4
  - Code is Build, Tagged & Pushed to DockerHub
    - name: Build and push
        uses: docker/build-push-action@v7
        with:
            context: .
            file: ./Dockerfile
            push: ${{ github.ref == 'refs/heads/main' && github.event_name != 'pull_request' }}
            tags: ${{ vars.DOCKERHUB_USERNAME }}/repo:sha-${{ github.sha }}
  - You can pull the image on your local or cloud server and run
    - docker pull nishant9272/repo:sha-c2f4515baf027edd75726efd32511e8cdc496a5d
---

## Hints
- Docker login: `uses: docker/login-action@v3`
- Build and push: `uses: docker/build-push-action@v5`
- Short SHA: `${{ github.sha }}` (use `cut` or `slice` to get first 7 chars)
- Badge URL format: `https://github.com/<user>/<repo>/actions/workflows/<file>.yml/badge.svg`

---

## Documentation
Create `day-45-docker-cicd.md` with:
- Your complete workflow YAML
- Docker Hub link to your image
- Screenshot of the pipeline run
- The full journey described in Task 6

---

## Submission
1. Add `day-45-docker-cicd.md` to `2026/day-45/`
2. Commit and push to your fork

---

## Learn in Public
Share your Docker Hub image link and the green badge on LinkedIn.

`#90DaysOfDevOps` `#DevOpsKaJosh` `#TrainWithShubham`

Happy Learning!
**TrainWithShubham**
