# Customer Portal

Customer-facing web application. **Own Git repo** (submodule of `platform`) with its own commits, CI, and specs.

## Layout

```
customer_portal/
├── .github/          # CI and PR templates for this module
├── spec/             # flows and screen specs (see spec/GUIDE.md)
└── README.md
```

## Development

```bash
cd customer_portal
git checkout main
git pull origin main
git add .
git commit -m "Your message"
git push origin main
```

## Specs

Read [`spec/GUIDE.md`](spec/GUIDE.md) before UI or flow changes.

## Remote

```bash
git remote add origin git@github.com:<org>/customer-portal.git
git push -u origin main
```
