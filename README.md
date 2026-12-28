# Kharchu-Veccha: welcome page

Public landing page for **Kharchu-Veccha** (ಖರ್ಚು-ವೆಚ್ಚ), a private money tracker for the US and India.
One static `index.html`: no build step, no dependencies, no tracking.

**Status: ready, not hosted.** GitHub Pages is off for this repo and the apps hub does not link here yet.

## To open it

1. Set `data-app-url` on the `<html>` tag in `index.html` to the app's address. Every "Opening soon" button then becomes a link.
2. Remove the `noindex` line in the `<head>`.
3. Move anything under "Coming next" that has shipped, and refresh `shots/` if the app looks different.
4. Switch on GitHub Pages (branch `main`, root). From then on, a push to `main` is the deploy.
5. Add the card to the apps hub.

## Conventions

- The theme key is `apps-theme`, shared with the sibling pages on the same origin.
- Colours and fonts come from the app itself.
- Only claim what the app does today. Everything else belongs under "Coming next".
- Screenshots use made-up data only.
