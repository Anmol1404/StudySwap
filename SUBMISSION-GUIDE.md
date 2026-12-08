# StudySwap — CareerSwami submission guide

## What to upload
Upload the contents of this `StudySwap` folder to one public GitHub repository named `StudySwap` (or share a viewable Drive folder). Keep the top-level `README.md`, `pom.xml`, `src/`, `database/`, `docs/`, `evidence/`, and `careerswami-starter-kit/` folders.

## Before submitting
1. Replace no source code with fabricated results. Run the app and tests on your own machine.
2. Follow `README.md` from a fresh checkout and confirm the exact commands work.
3. Complete `evidence/evidence-log.csv` with observed results and screenshot filenames.
4. Put genuine screenshots or terminal captures in `evidence/`.
5. Check that no passwords, `.env` files, private keys, or personal information are committed.
6. Disclose AI assistance and state what you personally reviewed and tested.

## Suggested evidence filenames
- `01-health-check.png`
- `02-session-list.png`
- `03-three-successful-bookings.png`
- `04-fourth-booking-rejected-409.png`
- `05-cancel-and-rebook.png`
- `06-persistence-after-restart.png`
- `07-maven-test-results.png`

These are filename suggestions only. Add files only after capturing the real evidence.

## GitHub upload
Create a public repository called `StudySwap`, then upload the project folder contents (not just this ZIP). Alternatively, use Git from the project root:

```bash
git init
git add .
git commit -m "Build StudySwap booking application"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/StudySwap.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. If Git asks you to authenticate, use GitHub's sign-in flow; never put a password or token in source files.

## CareerSwami dashboard
Paste the public repository URL into the dashboard's single submission link field. Add a short reviewer note describing the project and pointing to README.md. Submit only after checking that the link opens in a private/incognito browser window.

## Important honesty note
The project code is a starting implementation prepared with AI assistance. You must run and inspect it yourself. The evidence log currently says `NOT RUN`; update it only with results you actually observed. Do not claim completion or passing tests until verified.
