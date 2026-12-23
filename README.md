# thomaskirk.io (`ocap-kirk.github.io`)

Personal website for Thomas Kirk (Director of Field Engineering at [Runlayer](https://www.runlayer.com)), built with [Jekyll](https://jekyllrb.com/) and [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes) using a custom Runlayer-inspired skin (`_sass/minimal-mistakes/skins/_runlayer.scss`).

## Deploying

Every push to `main` triggers `.github/workflows/pages.yml`, which builds the site with Ruby 3.3 + Jekyll and publishes it to GitHub Pages.

## Switching to `thomaskirk.io`

When you are ready to point `thomaskirk.io` to this site:

1. **Configure DNS at your registrar for `thomaskirk.io`:**
   - Add four `A` records for the apex domain (`@`) pointing to GitHub Pages:
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - Optional IPv6 `AAAA` records for `@`:
     - `2606:50c0:8000::153`
     - `2606:50c0:8001::153`
     - `2606:50c0:8002::153`
     - `2606:50c0:8003::153`
   - Add a `CNAME` record for `www` pointing to `ocap-kirk.github.io`.
2. **Add the custom domain in GitHub:**
   - Go to **Settings → Pages → Custom domain**, enter `thomaskirk.io`, click **Save**, and enable **Enforce HTTPS** once the certificate provisions.
3. **Update `_config.yml` and add a `CNAME` file:**
   - Create a root `CNAME` file containing a single line: `thomaskirk.io`
   - Change `url:` in `_config.yml` from `"https://ocap-kirk.github.io"` to `"https://thomaskirk.io"`.

## Local development

Requires Ruby 3.1+ (e.g., via `mise use ruby@3.3` or Homebrew `ruby`):

```bash
bundle install
bundle exec jekyll serve --livereload
```

## Replacing the placeholder avatar

Drop a square photo into `assets/images/bio-photo.jpg` and update `author.avatar` in `_config.yml`.
