# Playroom

A responsive, searchable link hub for browser games, social platforms, streaming services, and web discovery. It is a static site: no accounts, trackers, proxies, or third-party content are embedded.

## Run locally

Open `index.html` in a browser, or serve this directory with any static web server. The page can also be published with GitHub Pages.

## About links and access

Cards link to the listed services' public sites or category/search pages. Some services require an account or paid subscription. This directory does not host their content and cannot override school, workplace, regional, or network access restrictions. Do not use it to bypass an organization's acceptable-use or safety policies.

## Adding more links

Add another `.card` element inside `#cards` in `index.html`. Set `data-category` to `games`, `social`, `watch`, or `discover`, and include useful words in `data-search` so the in-page filter can find it. Use official or authorized destinations and keep `rel="noopener noreferrer"` on links that open a new tab.
