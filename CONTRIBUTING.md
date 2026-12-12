# Contributing

Thanks for looking. These started as things I wanted for my own agency work, and they get better when other people use them on real projects.

## Ways in

- **Something broke or looks wrong:** open an issue. A browser, a device and a screen recording (or the console output) help most.
- **You built a pattern you keep reusing:** that's the best kind of pull request. Issues labelled `good first issue` are a good place to start.
- **You want to talk something through first:** open an issue with the idea. Half-formed is fine.

## The house rules

Each repo's README has its own setup, but the same three rules hold across both:

1. **Everything has a reduced-motion path.** A recipe or shader without a `prefers-reduced-motion` branch (or poster fallback) isn't finished.
2. **Cost is measured, not guessed.** Run `npm run measure` and put the numbers in your pull request. If it needs Chrome somewhere other than the macOS default, set `CHROME_PATH`.
3. **`npm run check` passes.** It runs the type check, the build and the README heading check.

## Pull requests

Small and focused is easiest to review. Say what you changed, why, and what you tested it on. I usually reply within a few days, and if I can't take something I'll say why.

Everything here is MIT. By sending a pull request you agree your contribution is too.
