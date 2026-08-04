# Omprakash Nayak — Portfolio

Personal portfolio site for [Omprakash Nayak](https://github.com/omnayak27199).

**Live:** [www.omprakashnayak.online](https://www.omprakashnayak.online)  
**GitHub Pages:** [omnayak27199.github.io/portfolio](https://omnayak27199.github.io/portfolio/)

## Stack

- Static `index.html` + `styles.css` + `script.js`
- Deployed with GitHub Pages (`CNAME` → `www.omprakashnayak.online`)

## Custom domain DNS

Domain: **omprakashnayak.online**

In your domain registrar DNS panel, add:

| Type | Host / Name | Value |
|------|-------------|--------|
| `A` | `@` | `185.199.108.153` |
| `A` | `@` | `185.199.109.153` |
| `A` | `@` | `185.199.110.153` |
| `A` | `@` | `185.199.111.153` |
| `AAAA` | `@` | `2606:50c0:8000::153` |
| `AAAA` | `@` | `2606:50c0:8001::153` |
| `AAAA` | `@` | `2606:50c0:8002::153` |
| `AAAA` | `@` | `2606:50c0:8003::153` |
| `CNAME` | `www` | `omnayak27199.github.io` |

Notes:

- Host `@` means the apex domain (`omprakashnayak.online`).
- Host `www` is for `www.omprakashnayak.online`.
- DNS can take a few minutes to 48 hours to propagate.
- After GitHub verifies the domain, turn on **Enforce HTTPS** in **Settings → Pages**.

Docs: [Configuring a custom domain for GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)

## Local preview

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080`.
