# Space Quiz

- Keep the quiz self-contained in `index.html`: HTML, CSS, JavaScript, and question data run directly in a browser without a server or dependencies. Open it on Windows with `Invoke-Item .\index.html`.
- Questions are objects in the `questions` array; `correct` is the zero-based index into `answers`. If changing the question count, keep the HTML progress maximum and initial score and progress labels consistent.
- `showQuestion` renders answers, `selectAnswer` locks in one response and updates score and progress, and the Next and restart handlers control the quiz/results flow. Preserve the reset behavior and cancel any pending score animation on restart.
- Preserve keyboard navigation and focus changes, the live feedback message, and the separate screen-reader-friendly final score. Do not rely on color alone for answer feedback.
- Use the existing CSS variables for light and dark themes. Respect `prefers-reduced-motion` for new animations, including JavaScript-driven effects.
