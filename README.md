# Sinulog Tour of Duty pages

**Closed on 28 December 2026.** The app officers use is now Sinulog Duty: https://slscicebphil.github.io/sinulog-duty/
The first page and `dashboard/` only show a sign that points there. The spreadsheet version still works, as the backup, at
`backup/` (phones) and `backup/dashboard/` (Base laptop). `cards/`, the ID card maker, stays where it was.
To open the old addresses again: copy the files from `backup/` over them and raise VERSION in both sw.js files.

The web pages of the Sinulog Tour of Duty Tracker (Surf Life Saving Cebu). GitHub Pages publishes the `main` branch, so every change here goes live within a few minutes.

| Folder | Page | Address |
| --- | --- | --- |
| top level | Officers' phone scanner | https://slscicebphil.github.io/sinulog-tod/ |
| `dashboard/` | Base laptop dashboard and TV view | https://slscicebphil.github.io/sinulog-tod/dashboard/ |
| `cards/` | ID card maker | https://slscicebphil.github.io/sinulog-tod/cards/ |

The top level and `dashboard/` both have files named `index.html` and `sw.js`. They are different files: never copy one over the other.

## Changing a page

1. Edit the file.
2. In the same folder, raise `VERSION` in `sw.js`, and set `APP_VERSION` in `index.html` to the same number. Phones and laptops only notice an update when that number changes. The card maker has no `sw.js`.
3. Commit with a note that says what changed.

To undo a change, revert its commit.

## Moving to another account

In both `index.html` files, change only the `CONFIG` block near the top of the script: the tracker's web app address and the Google Client ID. The new page address must also be allowed in the Google Client ID's settings.

## Privacy

This repository is public. Never add names, health details, phone numbers, real IDs or passwords. Volunteer data stays in the private tracker spreadsheet, and pages load it only after an approved officer signs in.

## Other people's code

- `jsQR.js`: reads QR codes (Apache 2.0)
- `cards/qrcode.js`: makes QR codes, qrcode-generator 1.4.4 (MIT)
