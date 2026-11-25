# dasistjainteressant.de

Static HTML/CSS site, hosted on GitHub Pages. No build step.

## Publish on GitHub Pages
1. Create a repo on github.com (public works for free Pages).
2. Push this repo:
   ```
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```
3. In the repo: Settings -> Pages -> Source: "Deploy from a branch", branch `main`, folder `/ (root)` -> Save.
4. The site will be live at `https://<you>.github.io/<repo>/` within a minute.

## Connect the custom domain
The `CNAME` file in this repo is already set to `dasistjainteressant.de`. In Settings -> Pages, enter that domain and save. Then at your domain registrar, set:

- `A` records for `@` pointing to GitHub's IPs:
  - 185.199.108.153
  - 185.199.109.153
  - 185.199.110.153
  - 185.199.111.153
- (optional) `AAAA` records for `@`: 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
- `CNAME` record for `www` pointing to `<you>.github.io`

After DNS propagates (minutes to hours), tick "Enforce HTTPS" in Settings -> Pages.

## Contact form
Submissions go through Formspree (form myewobza) and are emailed to the address configured there.
