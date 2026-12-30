# Kharchu-Veccha: welcome page

Public landing page for **Kharchu-Veccha** (ಖರ್ಚು-ವೆಚ್ಚ), a private money tracker for the US and India.
One static `index.html`: no build step, no dependencies, no tracking.

**Status: ready, not hosted.** GitHub Pages is off for this repo and the apps hub does not link here yet.

## To open it

1. Agree the prices in the "Simple prices" section, or remove it.
2. Remove the `noindex` line in the `<head>`.
3. If the app looks different, take the pictures again: see `tests/e2e/welcomeShots.spec.ts` in the app's repo.
4. Switch on GitHub Pages (branch `main`, root). From then on, a push to `main` is the deploy.
5. Add the card to the apps hub.

## Conventions

- The theme key is `apps-theme`, shared with the sibling pages on the same origin.
- Colours and fonts come from the app itself.
- Only claim what the app does today.
- Screenshots use made-up data only.
