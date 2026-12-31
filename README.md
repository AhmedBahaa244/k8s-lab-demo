# Northwind Pay: demo sign-in page (Kubernetes lab)

A single static page for the OrderFlow Kubernetes lab, published with GitHub Pages so it opens on any device, including a phone.

**Northwind Pay is a fictional brand.** It is not a real company, and the page copies no real payment provider's name, logo or layout.

**The form sends and stores nothing.** There is no backend, no `fetch`, no cookies, no local storage and no analytics. Submitting shows a success state inside the browser and that is all.

## What is in here

- `index.html`: the page (markup, styles and script in one file, no external requests, no web fonts)
- `favicon.svg`: the mark

## Why it exists

The lab's real page runs on nginx behind `ingress-nginx` and posts to the API and MySQL. That stack only resolves on the machine running the cluster, so this static copy is the version that can be opened from anywhere for a quick look.

The cluster side of the project lives in [k8s-gitops-platform](https://github.com/AhmedBahaa244/k8s-gitops-platform).
