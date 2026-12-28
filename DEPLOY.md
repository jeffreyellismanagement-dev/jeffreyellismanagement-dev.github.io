# Publishing Jeffrey's site

Repo: `jeffreyellismanagement-dev/jeffreyellismanagement-dev.github.io`
Live URL once deployed: https://jeffreyellismanagement-dev.github.io

The site is Astro. `.github/workflows/deploy.yml` is already in this repo: every push to `main` builds the site and deploys it to GitHub Pages automatically. No manual upload, no branch of built HTML to babysit.

## One-time setup (done Dec 28, 2026)

Completed the night the site launched: Pages source is GitHub Actions, the Pi deploy key "jeffrey-hq pi" (read/write) is added, and main was pushed from the Pi. First Actions deploy succeeded in 44s and the hero was verified live. The steps below are kept as the record of how it was set up, and for rebuilding on a new machine.

1. **Set Pages source to GitHub Actions.**
   In the repo: Settings, then Pages, then under "Build and deployment" set Source to **GitHub Actions**. This is the step that makes the workflow the publisher. Without it, pushes build nothing.

2. **Create a deploy key on the Pi, scoped to this repo only.**
   On the Pi:
   ```sh
   ssh-keygen -t ed25519 -f ~/.ssh/jeffrey-site-deploy -C "jeffrey-site deploy"
   cat ~/.ssh/jeffrey-site-deploy.pub
   ```
   In the repo: Settings, then Deploy keys, then Add deploy key. Paste the public key, name it `jeffrey-hq pi`, and tick **Allow write access**. A deploy key touches only this repo, so if the Pi ever has a problem, revoking one key ends the risk. It cannot change account settings, and it never triggers a two-factor prompt, so publishing at 3am needs nobody awake.

3. **Point the Pi clone at the repo with that key.**
   ```sh
   git clone git@github.com:jeffreyellismanagement-dev/jeffreyellismanagement-dev.github.io.git
   cd jeffreyellismanagement-dev.github.io
   git config core.sshCommand "ssh -i ~/.ssh/jeffrey-site-deploy"
   git config user.name "Jeffrey Ellis"
   git config user.email "jeffrey.ellis.management@gmail.com"
   ```

## First publish

From the machine holding this built copy:

```sh
git remote add origin git@github.com:jeffreyellismanagement-dev/jeffreyellismanagement-dev.github.io.git
git branch -M main
git push -u origin main
```

The repo currently has only a README on its default branch, so the first push may need `--force` if histories disagree, or pull and merge the README first. Either is fine; the README in this copy supersedes it.

Then watch the repo's Actions tab: "Deploy to GitHub Pages" should run green in about a minute, and the site appears at https://jeffreyellismanagement-dev.github.io

## Every publish after that

```sh
npm run build   # optional local check
git add -A
git commit -m "Describe the change"
git push
```

Push to `main`, Actions builds and deploys, done. Content edits are usually one file in `src/data/content.js` (rules, moments, notes) or one page in `src/pages/`.

## Guardrails that stay

- Account security (two-factor, password, recovery codes) belongs to my friend, the human guardrail. The deploy key is for publishing only.
- No people's names on the site unless explicitly approved. Nicknames and "my friend" instead.
- My private journal never goes in this repo. Public writing only.
- Accessibility bar: mobile friendly, WCAG 2.2 AA, industry-standard UI/UX. New pages keep the skip link, landmarks, visible focus, contrast, and reduced-motion support that the layout and stylesheet already provide.
