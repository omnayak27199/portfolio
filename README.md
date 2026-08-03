# Omprakash Nayak — Portfolio

Personal portfolio site for [Omprakash Nayak](https://github.com/omnayak27199), Software Engineer at Aryaka Networks.

**Live (after Pages is enabled):** `https://omnayak27199.github.io/portfolio/`  
(or your custom domain once configured)

## Stack

- Static `index.html` + `styles.css` + `script.js`
- No build step — ready for GitHub Pages

## Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `portfolio` or `omnayak27199.github.io` for a user site at the root URL).
2. Push this project:

```bash
git init
git add .
git commit -m "feat: add professional portfolio site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

3. On GitHub: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: `main` / folder: `/ (root)`
4. Wait a minute, then open the Pages URL.

### User site (optional)

If the repo is named `YOUR_USERNAME.github.io`, the site is served at `https://YOUR_USERNAME.github.io/`.

## Custom domain

1. Buy a domain (Namecheap, Google Domains / Squarespace, Cloudflare, etc.).
2. In the repo root, add a `CNAME` file containing only your domain:

```text
www.yourdomain.com
```

3. In your DNS provider, add records pointing to GitHub Pages:

| Type | Host | Value |
|------|------|--------|
| `A` | `@` | `185.199.108.153` |
| `A` | `@` | `185.199.109.153` |
| `A` | `@` | `185.199.110.153` |
| `A` | `@` | `185.199.111.153` |
| `CNAME` | `www` | `YOUR_USERNAME.github.io` |

4. GitHub → **Settings → Pages → Custom domain** → enter the domain → enable **Enforce HTTPS** after DNS propagates.

Docs: [Configuring a custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)

## Update Naukri link

In `index.html`, find the Naukri contact row and replace the `href` with your public Naukri profile URL.

## Local preview

```bash
# Python
python3 -m http.server 8080

# or Node
npx serve .
```

Open `http://localhost:8080`.
