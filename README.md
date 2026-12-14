# Robot Air Hockey Challenge Website

Source of [air-hockey-challenge.robot-learning.net](https://air-hockey-challenge.robot-learning.net), built with [Jekyll](https://jekyllrb.com/) and hosted on GitHub Pages.

## Editing content

| What                         | Where                                  |
| ---------------------------- | -------------------------------------- |
| Home page                    | `index.html`                           |
| Other pages                  | `*.md` in the repo root (Markdown)     |
| Menu entries                 | `_data/navigation.yml`                 |
| Important dates (all pages)  | `_data/dates.yml`                      |
| Organizers                   | `_data/organizers.yml`                 |
| News on the home page        | `_data/news.yml` (hidden while empty)  |
| Participants on the home page | `_data/participants.yml` (hidden while empty) |
| Images                       | `assets/img/`                          |
| Looping clips (MP4 + poster) | `assets/video/`, embedded with `{% include video.html name="..." %}` |
| Font (self-hosted Inter)     | `assets/fonts/`                        |
| Styles                       | `assets/css/style.css`                 |

Every push to `main` is rebuilt and published by GitHub Pages automatically.

## Local preview

Needs Docker:

```bash
docker compose up
```

Then open http://localhost:4000. Pages reload automatically when you save a file. The first start takes a few minutes while the gems install.

## Publishing (one-time setup)

1. In the GitHub repo, open **Settings → Pages**, set **Source** to "Deploy from a branch", branch `main`, folder `/ (root)`.
2. Custom domain: enter `air-hockey-challenge.robot-learning.net` under **Custom domain** (this creates a `CNAME` file), then point the DNS record for that subdomain to `<org>.github.io` with a `CNAME` record. Enable **Enforce HTTPS** once the certificate is issued.
