# WinterHacks — TODO

**Our project: Blanket Run** (volunteer logistics for winter blanket/jacket donations; stack: Amplify + Cognito + AppSync + DynamoDB + Lambda)

**Window:** Thu Dec 17, 8 AM IST → Sun Dec 20, midnight IST (treat 11:00 PM Dec 20 as the real deadline)
**Theme:** Winter & the festive season: make winter easier for someone, or give people a new way to celebrate.
**Must:** Use AWS (open-source tool or AWS service), and **show it in the demo video**.
**Submit:** public repo + YouTube demo (< 3 min, public/unlisted) + short writeup (problem, build, where AWS fits, AI tools used).

Rules: https://www.wemakedevs.org/aws/rules · Discord: https://discord.gg/wemakedevs

---

## Day 1 — Thu Dec 17: Setup + Idea
- [ ] Check in on https://www.wemakedevs.org/aws/winter (every teammate, with their own account)
- [x] Create/verify AWS Builder Center profile + student verification (https://bit.ly/abc-verify)
- [ ] Finalize team (1–4 people), split roles: frontend / backend+AWS / demo+writeup
- [x] Pick the idea: **Blanket Run**
- [x] AWS pieces: Amplify Gen 2 + Cognito + AppSync + DynamoDB + Lambda
- [ ] Set up AWS account + billing alarm; request credits if needed (https://www.wemakedevs.org/forms/winter-hacks-credits-request)
- [ ] Create the **public** GitHub repo **today** (the commit history must start after the kickoff)
- [x] Scaffold the React app (Vite) + README skeleton + local git repo with first commit
- [ ] Push the first commit to GitHub
- [ ] Join Discord

## Day 2 — Fri Dec 18: Build the core
- [ ] Define the MVP: the ONE main flow that must work end to end
- [ ] Backend: Lambda functions + API Gateway (or SAM CLI) + DynamoDB/S3
- [ ] Frontend: main screens wired to the real API
- [ ] Auth only if needed (Cognito); skip it otherwise
- [ ] Commit often with meaningful messages

## Day 3 — Sat Dec 19: End to end + polish + deploy
- [ ] Main flow works end to end with real data
- [ ] Deploy (Amplify / S3+CloudFront / Lightsail) for a live link (optional but strong)
- [ ] UX pass: a stranger should know what to do without help
- [ ] Handle empty/error/loading states on the main flow
- [ ] Write the demo video script (problem → user → live demo → AWS architecture)
- [ ] Draw a simple architecture diagram for the README and video

## Day 4 — Sun Dec 20: Demo + writeup + submit
- [ ] Freeze features by afternoon; bug fixes only
- [ ] Record demo video (< 3 min), **show the AWS console/services in it**
- [ ] Upload to YouTube (public or unlisted); test the link in a signed-out/incognito browser
- [ ] README/writeup: problem, who it's for, how it's built, where AWS fits, AI tools used, credits for libs/templates, setup steps, live link
- [ ] Make sure the repo is public and the history shows work only from Dec 17 onward
- [ ] Submit the form (once per team) **before 11 PM IST**
- [x] Student verification done

---

## Judging checklist (5 criteria)
- [ ] **Idea & impact:** clear user, clear winter/festive reason to use it
- [ ] **Built on AWS:** real usage, visible in the video (required to win a prize)
- [ ] **Design & usability:** obvious to a first-time user
- [ ] **Execution:** it works (doesn't need to be perfect)
- [ ] **Demo video:** < 3 min: what it does, who it's for, where AWS fits
