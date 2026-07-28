# Funnels

Agentūros funnel'ių erdvė. Kiekvienas pakatalogis yra savarankiškas,
atskirai diegiamas Cloudflare Pages projektas.

```
funnels/
├── _shared/            bendra sistema (etalonas, nediegiamas)
│   ├── core.css        komponentų sluoksnis be spalvų
│   └── contrast-check.mjs
└── renginiai/          #1 — renginių vedėjas + DJ (LT)
```

## Kaip pradėti

| Noriu… | Skaityti |
|---|---|
| paleisti renginių puslapį gyvai | [`renginiai/DEPLOY.md`](renginiai/DEPLOY.md) |
| suprasti sistemą ir statyti naują funnel'į | [`../docs/AGENCY.md`](../docs/AGENCY.md) |
| išspręsti klaidą | [`../docs/CLOUDFLARE-KLAIDOS.md`](../docs/CLOUDFLARE-KLAIDOS.md) |

## Taisyklės, kurių verta laikytis

1. `core.css` redaguojamas **tik** `_shared/`, paskui kopijuojamas į
   funnel'ius. Kopijos sąmoningai atskiros — vieno kliento pakeitimas
   niekada neturi sugadinti kito kliento puslapio
2. Spalvos ir šriftai gyvena tik `theme-*.css`. Jei spalva atsiduria
   `core.css` — trūksta kintamojo
3. Paletė tikrinama prieš rašant puslapį:
   `node _shared/contrast-check.mjs <funnel>/public/assets/css/theme-*.css`
4. Cloudflare Pages nustatymuose `Root directory` = `funnels/<vardas>`.
   Be to formos grąžina 404, nors puslapis atrodo tvarkingas
5. Jokių išgalvotų atsiliepimų, skaičių ar skubinimo. Priežastys —
   `../docs/AGENCY.md`, 6 skyrius

## Būsena

| Funnel | Kalba | Tikslas | Būsena |
|---|---|---|---|
| `renginiai` | LT | Skambučiai | Paruošta. Reikia: telefono, domeno, nuotraukų, D1 bazės |
