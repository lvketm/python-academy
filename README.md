# Python Academy

A static, browser-based Python revision platform designed for terminal-first learners preparing for CS50P and freeCodeCamp's Scientific Computing with Python certification.

## Included

- Dashboard and seven structured courses
- 18 chapters and 37 lesson pages (course content is stored in `course.js`)
- Explanations, code examples, terminal-based exercises, hints/solutions and quizzes
- Automatic progress tracking and a revision queue
- CS50P topic checklist and freeCodeCamp project checklist
- Light/dark themes
- JSON progress export/import
- Search, responsive layout and keyboard shortcut (`Cmd/Ctrl + K`)

## Run locally

No build step or package installation is required.

1. Download and unzip this project.
2. Open `index.html` in a browser.
3. For a local web server, run from this directory:

   ```bash
   python3 -m http.server 8000
   ```

4. Visit `http://localhost:8000`.

Exercises are intentionally completed in your own terminal/editor. The site gives you the prompt, a suggested filename, checks to perform and (where appropriate) a possible solution.

## Publish with GitHub Pages

1. Create a new **public** repository on GitHub, for example `python-academy`.
2. Upload `index.html`, `styles.css`, `app.js`, `course.js` and this `README.md` to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for the Pages deployment to finish. Your site will be available at `https://YOUR-USERNAME.github.io/python-academy/`.

If the repository is named `YOUR-USERNAME.github.io`, the site is served from the root URL instead.

## Progress and privacy

Progress is stored in `localStorage` on the browser/device being used. It is not sent to a server and does not automatically sync between devices. Use Settings & data to export/import a JSON backup.

## Learning references

- CS50P: https://cs50.harvard.edu/python/
- freeCodeCamp Scientific Computing with Python: https://www.freecodecamp.org/learn/scientific-computing-with-python/
- Python tutorial: https://docs.python.org/3/tutorial/

This is an independent revision aid, not an official CS50 or freeCodeCamp product. Course outlines and certification requirements may change; verify current requirements with the providers.
