# Holly Films proposals

Client proposals, served at **https://proposal.hollyfilms.com** with GitHub Pages.
DNS for hollyfilms.com is in Vercel: `proposal` is a CNAME to `thisisjoey.github.io`.

## Structure

```
/
├── index.html      Redirects to hollyfilms.com
├── 404.html        Any wrong link redirects to hollyfilms.com
├── robots.txt      Keeps everything out of search engines
├── .nojekyll       Serve files as they are
├── CNAME           proposal.hollyfilms.com (do not delete)
├── _brand/         Logo, favicon and brand.css (Syne and Inter, as on hollyfilms.com)
└── <client>-<12 random chars>/
    ├── index.html  The proposal
    └── style.css
```

Link to send: `https://proposal.hollyfilms.com/<client>-<12 random chars>/`

## New proposal

```bash
id=$(LC_ALL=C tr -dc 'a-z0-9' < /dev/urandom | head -c 12)
cp -R pacer-ai-94t71vgdzzzy acme-$id
```

Edit the copy, commit and push to `main`. The site updates in about a minute.

GitHub Pages and browsers cache files for up to 10 minutes. After a CSS change, bump the version in the page's stylesheet link (`style.css?v=2` to `?v=3`) so phones load the new file.

## Rules

- One folder per proposal, named `<client>-<12 random chars>` so nobody can guess another client's link.
- Never list or link proposal folders anywhere.
- Every page keeps `<meta name="robots" content="noindex, nofollow">`.
- The repo is public: anyone who finds it can read the prices. Nothing confidential beyond that.
- Plain British English, no dashes, nothing that reads as AI written.
