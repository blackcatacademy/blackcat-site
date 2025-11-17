# BlackCat Website (Customer Portal)

Repo pro hlavní web/marketing site + developer portal (public). Bude zobrazovat modul katalog, blog, docs. Obsahuje Vite/Next setup, CI/CD.

## Struktura
- `content/pages/` – markdown copy (např. `home`, `pricing`).
- `bin/site` – jednoduchý preview CLI (`php bin/site home`).
- `docs/ROADMAP.md` – plán implementace (Stage 1 content scaffolding hotovo).

```bash
php bin/site home
php bin/site pricing
```
