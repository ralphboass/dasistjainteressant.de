# dasistjainteressant.de

Static HTML/CSS site. No build step.

## Setup
1. Create a free form at https://formspree.io (notification email: frage@dasistjainteressant.de).
2. In `index.html`, replace `YOUR_FORM_ID` in the form `action` with your Formspree form ID.

## Deploy (Vercel)
1. Push this repo to GitHub.
2. vercel.com -> Add New Project -> import the repo. Framework preset: "Other". Leave build/output settings empty.
3. Project -> Settings -> Domains -> add `dasistjainteressant.de` and `www.dasistjainteressant.de`, then set the DNS records Vercel shows at your domain registrar.
