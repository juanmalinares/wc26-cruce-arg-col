# Deploy a GitHub Pages

El sitio es un único `index.html` estático. Hay dos formas: dejarle el laburo a Claude Code, o hacerlo a mano.

---

## Opción A — Con Claude Code (recomendado)

Requisitos: tener `gh` (GitHub CLI) instalado y logueado (`gh auth status`). Abrí Claude Code **parado en la carpeta de este repo** y pegá este prompt:

```
Publicá esta carpeta en GitHub Pages.
1. Verificá que `gh auth status` esté OK (si no, pará y avisame).
2. git init -b main; git add -A; git commit -m "WC26 cruce ARG x COL".
3. Creá el repo público y pusheá:
   gh repo create wc26-cruce-arg-col --public --source=. --remote=origin --push
4. Activá GitHub Pages sirviendo desde la branch main, carpeta raíz:
   gh api -X POST repos/{owner}/wc26-cruce-arg-col/pages -f "source[branch]=main" -f "source[path]=/"
   (reemplazá {owner} por mi usuario; obtenelo con `gh api user --jq .login`)
5. Esperá ~1 minuto y devolveme la URL final:
   https://<usuario>.github.io/wc26-cruce-arg-col/
6. Verificá con curl que responda 200.
```

Claude Code va a ejecutar todo y devolverte el link.

---

## Opción B — A mano (terminal)

```bash
cd wc26-cruce-arg-col

git init -b main
git add -A
git commit -m "WC26 cruce ARG x COL"

# crea el repo en tu cuenta y pushea (gh debe estar logueado)
gh repo create wc26-cruce-arg-col --public --source=. --remote=origin --push

# activa Pages desde main / raíz
OWNER=$(gh api user --jq .login)
gh api -X POST "repos/$OWNER/wc26-cruce-arg-col/pages" \
  -f "source[branch]=main" -f "source[path]=/"

echo "https://$OWNER.github.io/wc26-cruce-arg-col/"
```

Si preferís activarlo desde la web: repo → **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.

La primera publicación tarda ~1 minuto. Si cambiás el `index.html`, basta con `git commit` + `git push` y se actualiza solo.

---

## Subdominio propio (opcional, The Pont Lab)

Si lo querés bajo `cruce.thepontlab.com.ar` en vez de `*.github.io`:

1. En el repo, creá un archivo `CNAME` con una sola línea: `cruce.thepontlab.com.ar`
2. En tu DNS, agregá un registro **CNAME** `cruce` → `<usuario>.github.io`
3. En Settings → Pages → Custom domain, ingresá el dominio y activá *Enforce HTTPS*.

(Para subdominio propio quizá te resulte más cómodo Cloudflare Pages o Vercel, que ya usás en el Pont Lab.)
