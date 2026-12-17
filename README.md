# Hours Log — Ruba

A simple page for logging work hours: enter the start and end time for each day and it calculates daily, weekly and monthly totals, with an optional hourly rate for a pay estimate.

## Data

All entries are stored in [`hours.json`](hours.json) in this repo.

- **Viewing:** anyone who opens the GitHub Pages site sees the hours from `hours.json`.
- **Editing:** open the site, scroll to **Connect GitHub to edit**, and paste a fine-grained personal access token that has **Contents: Read and write** access to this repository only. The token is saved in that browser's local storage. Each save commits the updated `hours.json` to `main`.

Create the token at GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token → Repository access: *Only select repositories* → `hours-log-Ruba` → Permissions: *Contents: Read and write*.

## GitHub Pages

Settings → Pages → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)`.
