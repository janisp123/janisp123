# Janis Paegle

[paegle.dev](https://paegle.dev/) · [Play Chess Predict](https://chess.paegle.dev/)

I work as an operator at a food production company in Riga. In my spare time I build tools for problems I’ve run into myself. I use ChatGPT and Codex for code, tests and documentation. My part is deciding what the tool needs to do, trying it as a user and catching the places where it falls short.

## Selected projects

- **[Chess Predict](https://chess.paegle.dev/)**: play chess against the computer or try to predict its next move. [Source](https://github.com/janisp123/chess-predict)
- **[Color Trap](https://colortrap.paegle.dev/)**: a five-minute colour and shape challenge. [Source](https://github.com/janisp123/color-trap)
- **[The Long Vigil](https://idlegame.paegle.dev/)**: an idle RPG playable as a guest, with an account for cross-device saves. [Source](https://github.com/janisp123/idle_game)
- **[Language Learning](https://janisp123.github.io/language-learning-app/learn/)**: short lessons with pronunciation and an offline option. [Source](https://github.com/janisp123/language-learning-app)
- **[Mental Health Questionnaire](https://janisp123.github.io/mental-health-questionnaire/questionnaire/)**: a tool for preparing for an appointment, not for diagnosis or screening. [Source](https://github.com/janisp123/mental-health-questionnaire)

## Why I host projects differently

**First, learn on simpler projects.** I put Chess Predict on my VPS to learn to serve a real site on its own subdomain over HTTPS. Color Trap let me practise releasing a browser game without manually logging into the server for each update. Both could run on GitHub Pages; they were useful projects to learn server operations on precisely because they had no accounts or database.

**Then, use the VPS where it earns its keep.** I left The Long Vigil until later because accounts, email verification, password recovery, and saves that follow you across devices need more than static hosting. It's where I applied what I learned about releases and added encrypted off-site database backups. I tested restoring a downloaded backup independently rather than assuming an uploaded file was enough.

**Keep simple apps simple.** Language Learning and the questionnaire run in the browser without accounts or an application backend. GitHub Pages gives each a working demo with no extra service for me to run. [paegle.dev/projects](https://paegle.dev/projects/) ties them together without making them share a host.

I keep the release and recovery procedures that worked in a shared Git playbook, so the next project can reuse them instead of starting from scratch. My default for a new browser-only app is static hosting; I use the VPS when the project needs a backend or I'm deliberately learning a server skill.

## How I work

I turn a problem into something we can check. In the language app, a learner could finish ten questions and miss the completion message on a phone. I asked for the message to stay visible into the next lesson and for a browser test that checks where it appears. [Follow the fix](https://github.com/janisp123/language-learning-app/blob/main/docs/WORK_CHECKPOINT.md).

My current focus is automating repetitive project work. I keep decisions, test results and the next step in Git so someone else can pick up the work. My goal is for each app to be easy to move, run and restore independently.
