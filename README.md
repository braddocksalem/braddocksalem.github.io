# braddocksalem.github.io

GitHub Pages site for **Braddock Salem** → **braddocksalem.com**.

## Deploy (once the `braddocksalem` org exists)
1. Create the org on github.com (Free), then:
   ```bash
   gh repo create braddocksalem/braddocksalem.github.io --public --source . --remote origin --push
   ```
2. Repo → **Settings → Pages** → Source: `main` / root.
3. Custom domain: `braddocksalem.com` (the `CNAME` file already sets this).
4. At the domain registrar, point DNS at GitHub Pages:
   - Apex `A` records → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www` `CNAME` → `braddocksalem.github.io`
5. Enable **Enforce HTTPS** once the cert provisions.

Keep every other repo in the org **private**; this one stays **public** so Pages
works on the Free plan.
