# Somos 26 — Cruce ARG × COL

Simulador interactivo del cuadro final del Mundial 2026 centrado en el posible cruce entre **Argentina** y **Colombia**.

Elegís el resultado de hoy de cada partido (gana / empata / pierde) y se recalculan:
- la posición de grupo de cada equipo,
- el **veredicto del cruce** (cuartos vs. final),
- las **rutas** ronda por ronda de ARG y COL,
- la **pizarra táctica** con los 4 cuartos,
- el **árbol completo** de 32avos a la final, con el **favorito proyectado** de cada llave y el punto de cruce en oro.

Tema claro / oscuro incluido.

## Stack

Un único archivo `index.html`, 100% estático. Sin backend ni build. Las únicas dependencias externas son las fuentes de Google Fonts (CDN), así que necesita conexión para verse con la tipografía correcta.

## Correr local

Abrí `index.html` en el navegador. Nada más.

## Deploy (GitHub Pages)

Ver `DEPLOY.md` — incluye un prompt listo para Claude Code y los comandos manuales.

URL una vez publicado:
`https://<usuario>.github.io/wc26-cruce-arg-col/`

## Notas

- Datos y proyecciones al **27·jun·2026**, sujetos al cierre de grupos y al ranking de los 8 mejores terceros (495 combinaciones posibles).
- Los favoritos del árbol son **heurísticos** (fuerza relativa por selección), no un modelo probabilístico.
- Identidad visual inspirada en el sistema de marca del **FIFA World Cup 26**: construcción modular del "26", paleta negro · hueso · oro, verde malaquita.
