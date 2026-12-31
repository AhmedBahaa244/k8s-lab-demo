# k8s-lab-demo

A single static page published with GitHub Pages so it can be opened from any device, including a phone.

The page is a plain form with two fields, a name and a short message, and one button. On submit it shows the values on the page. It sends and stores nothing: no backend, no `fetch`, no cookies, no local storage, no analytics.

## Files

- `index.html`: the page (markup, style and script in one file, no external requests)
- `favicon.svg`: the icon

## Note

This is a static demo copy. The real page in the lab runs on nginx behind `ingress-nginx` and posts to the Flask backend and MySQL, which only resolve inside the cluster.
