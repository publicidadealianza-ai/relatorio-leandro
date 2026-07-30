# Relatório de Mídia — Anhanguera

Site estático com os relatórios de mídia paga (Meta Ads) dos polos da Anhanguera.

> Os números podem variar em até **±20%** por instabilidade de mensuração do Meta.

## Estrutura

- `index.html` — relatório consolidado (3 polos, visão por cidade)
- `parobe.html` — relatório de Parobé
- `sapiranga.html` — relatório de Sapiranga
- `taquara.html` — relatório de Taquara

Site 100% estático (HTML + Chart.js via CDN), sem build.

## Como publicar

### 1. GitHub

```bash
cd relatorio-anhanguera
git init
git add .
git commit -m "Relatório Anhanguera - Parobé, Sapiranga e Taquara"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/relatorio-anhanguera.git
git push -u origin main
```

### 2. Vercel

Opção A — pelo site: acesse vercel.com → **Add New → Project** → importe o repositório → **Deploy** (sem build, é estático).

Opção B — pela CLI:

```bash
npm i -g vercel
vercel --prod
```

O `vercel.json` já ativa URLs limpas (ex.: `/sapiranga` em vez de `/sapiranga.html`).
