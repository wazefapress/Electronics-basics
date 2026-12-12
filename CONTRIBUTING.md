# Contributing to Electronics Basics PWA

Thank you for considering a contribution to **Electronics Basics PWA**! This repository contains an Arabic-language Progressive Web App (PWA) for learning foundational electronics concepts through lessons, calculators, and interactive demonstrations.

Contributions from developers, electronics educators, students, and reviewers are welcome.

## Ways to contribute

- Report reproducible bugs or incorrect educational content.
- Suggest lessons, examples, accessibility improvements, or interface enhancements.
- Improve Arabic wording, right-to-left (RTL) layout, and documentation.
- Improve responsive behavior, offline support, and PWA usability.
- Improve interactive demonstrations and learning activities.

## Before you start

1. Search existing Issues and Pull Requests to avoid duplicates.
2. For substantial changes, open an Issue first to discuss the proposal.
3. Never commit passwords, tokens, private data, or other secrets.
4. Report security concerns privately as described in `SECURITY.md`.

## Project-specific guidance

The repository README describes a web application built with HTML5, CSS3, vanilla JavaScript, Bootstrap 5 (RTL), Font Awesome 6, Phaser-based interactive demonstrations, and PWA technologies (Web App Manifest, Service Worker, and Cache API).

- Follow the existing structure and keep changes focused.
- Preserve Arabic RTL presentation and responsive layouts.
- Check that navigation, lesson pages, calculators, and interactive demonstrations still work.
- Keep offline caching and installation behavior in mind when changing assets or page names.
- Avoid introducing large dependencies without prior discussion.
- Verify educational explanations and calculations before submitting changes.
- Include clear units, assumptions, and limitations in technical examples.
- Use properly licensed assets and provide attribution where required.

## Development workflow

1. Fork this repository.
2. Clone your fork and create a feature branch.
3. Make a focused change.
4. Test the affected pages in a browser, including mobile layout where relevant.
5. Check offline/PWA behavior if your change affects caching, the manifest, or service worker.
6. Review your diff and remove temporary files and secrets.
7. Push your branch and open a Pull Request.

Example commands:

```bash
git clone https://github.com/YOUR-USERNAME/Electronics-basics.git
cd Electronics-basics
git checkout -b feature/short-description

# Make and test your changes

git add .
git commit -m "Improve: describe the change"
git push origin feature/short-description
```

## Pull Request checklist

- [ ] The change has a clear description and purpose.
- [ ] Relevant pages load without new console errors.
- [ ] Arabic RTL layout remains readable.
- [ ] Mobile and desktop layouts remain usable.
- [ ] Calculations and educational content have been checked.
- [ ] PWA installation/offline behavior remains intact when relevant.
- [ ] Assets are appropriately licensed and attributed.
- [ ] No secrets or unrelated files are included.
