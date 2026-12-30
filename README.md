# Kop IQ

An unofficial Liverpool FC fan quiz. The daily round draws seven questions from a bank of 112 familiar, varied prompts, so the full pool supports 16 days of daily play before repeating. Topics include club history, well-known players and managers, major trophies, famous European nights, Anfield and supporter culture. Questions focus on widely known facts rather than season-by-season individual match results.

Each bank entry contains a topic, prompt, and accepted answer groups for 1×, 2×, and 3×. Answers within a group are separated with pipes, and optional aliases follow a colon. Avoid changing question order during a live round.

Run `node server.js` with Node 24 and visit `http://localhost:3000`. SQLite stores guest state in `quiz.db`. Run `node export.js` to generate the browser-only `KopIQ.html` edition; it includes the answer bank and saves progress locally.

This is an unofficial Liverpool FC fan project.
