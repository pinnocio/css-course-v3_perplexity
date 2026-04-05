# Contributing

Contributions of all kinds are welcome — bug reports, typo fixes, new exercises, improved explanations, and additional real-world examples.

## Reporting a Bug

Open an [issue](../../issues) with:
1. The module file and chunk name where the error occurs
2. Your R version (`R.version$version.string`)
3. The full error message
4. What you expected to happen

## Submitting a Fix or Improvement

1. Fork the repository
2. Create a branch: `git checkout -b fix/module-03-reverse-coding`
3. Make your changes
4. Verify the module knits cleanly: open `css-course.Rproj` and knit the affected `.Rmd`
5. Commit with a descriptive prefix:
   - `fix:` — corrects a bug
   - `feat:` — adds new content
   - `docs:` — improves documentation/comments
   - `style:` — formatting only (no logic change)
6. Push and open a pull request

## Code Style

- Use 2-space indentation
- Prefer `<-` for assignment (not `=`)
- Use `tidyverse` style: pipe chains, `dplyr` verbs, `ggplot2` for all plots
- Add comments above non-obvious code blocks explaining *why*, not just *what*
- Never leave `set.seed()` out of stochastic sections
