# Drop

Upload a file up to 200 MB and share it with a link. No account, no sign-in.

Live at: https://aidencullo.github.io/drop/

## How it works

This is a static site hosted on GitHub Pages. There is no server of its own:
uploads go straight from your browser to [Gofile](https://gofile.io/) using
their documented upload API, and the share link Gofile returns is what you
copy and send. The site never sees or stores your files.

- Pick a server via `GET https://api.gofile.io/servers`, then
  `POST https://<server>.gofile.io/uploadFile` with the file as multipart data.
- The first upload creates a guest account; its token is kept in your
  browser's local storage so later uploads land in the same folder.
- Past links are listed under "Your uploads on this browser", also local only.

## Limits — read this

- **200 MB per file** on this site (Gofile guest uploads allow up to 1 GB).
- **Free guest files are kept for 10 days without a download.** Each
  download resets the clock. A link goes stale if nobody downloads it
  for 10 days.
- **Anyone with the link can download the file.** Don't upload anything
  sensitive.

Need something bigger or longer-lived? [SwissTransfer](https://www.swisstransfer.com/)
sends up to 50 GB with no account, kept up to 30 days.

## Run it locally

Open `index.html` in a browser — no build step, no dependencies.
