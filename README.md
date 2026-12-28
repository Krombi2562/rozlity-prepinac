# Rozlitý přepínač

Obří přepínač světlého a tmavého režimu z tekutého skla. V kapce je vidět druhá verze stránky a po přepnutí se rozlije přes celou obrazovku.

## Spuštění

Otevři `index.html` v prohlížeči. Není potřeba nic instalovat ani sestavovat. Písma se načítají z Google Fonts, bez internetu se použijí náhradní.

## Ovládání

- kliknutí nebo přetažení kapky
- klávesy: mezerník, Enter, šipky vlevo a vpravo

## Déšť a zvuk

- Když se 5 sekund nic neděje, začne pršet. Pohyb myši nebo dotyk déšť zastaví.
- Zvuky jsou sestříhané skutečné nahrávky v souboru `zvuky.js`. Prohlížeč je pustí až po prvním kliknutí. Ztlumíš je ikonou v rohu.

## Použití v kódu

```js
liquidToggle.set('dark'); // nebo 'light'; jen při běžícím WebGL
addEventListener('themechange', e => console.log(e.detail));
```

Zvolený režim je v atributu `data-theme` na elementu `<html>` a ukládá se do `localStorage` pod klíčem `theme`.

## Jak to funguje

WebGL 2 ve třech krocích: vlnová rovnice, tvar hladiny, lom světla s odlesky. Bez WebGL 2 se zobrazí jednoduchý přepínač v CSS. Při omezeném pohybu v systému se režim přepne bez rozlití.

Voda láme jen nadpis a odstavec (`h1`, `p`), které se kreslí do textury ve funkci `paint()`.

## Zdroje zvuků

Všechny nahrávky jsou na Wikimedia Commons vedené jako public domain:

- déšť: [Rain (1).ogg](https://commons.wikimedia.org/wiki/File:Rain_%281%29.ogg), ezwa
- šplouchnutí: [Bathtub water splashes.ogg](https://commons.wikimedia.org/wiki/File:Bathtub_water_splashes.ogg), gradha
- kapky: [Water flowing pouring trickling.ogg](https://commons.wikimedia.org/wiki/File:Water_flowing_pouring_trickling.ogg), stephan
