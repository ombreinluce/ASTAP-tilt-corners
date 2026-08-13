# ASTAP — build modificata per esporre i valori d'angolo dell'ottagono

Fork di **ASTAP** (Han Kleijn, licenza **MPL 2.0**), modificato per un solo scopo.

## Perché esiste

ASTAP calcola le nove mediane di zona dell'*image inspection* (l'ottagono), ne ricava il tilt come
differenza fra angolo migliore e peggiore, scrive in header il solo scalare `TILT` — e **scarta i quattro
valori d'angolo**. Quei quattro valori sono l'unico dato che dice *quale vite del tilter girare*, e nella
versione originale si possono leggere solo a schermo, un frame alla volta. Su una sequenza da 25 frame
significa 25 aperture, 25 volte `F4`, 25 screenshot.

Questa modifica li scrive in header. Nient'altro.

> **Il criterio che questa strada soddisfa**: usare *lo stesso identico algoritmo di ASTAP*, non una
> reimplementazione. Qui non si ricalcola nulla — si stampano valori che il codice di ASTAP ha già
> prodotto e sta per buttare via. Due tentativi di reimplementazione erano già stati bocciati.

## La modifica

`unit_inspector_plot.pas`, funzione `CCDinspector`, subito dopo la riga che scrive `TILT`: quattro chiamate
a `update_text` che riportano `median_11`, `median_31`, `median_13`, `median_33`.

Ricade automaticamente sul **batch** (`astap_main.pas`, *"measure tilt and store to header keyword TILT"*),
che chiama la stessa funzione con `screenplot=false`. Risultato atteso: batch su una cartella → un clic →
ogni FITS si porta in header tilt e quattro angoli.

⚠️ La mappatura è dichiarata dal sorgente (`unit_inspector_plot.pas`, riga 400):

```
//the nine areas. FITS 1,1 is left bottom:
//13   23   33
//12   22   32
//11   21   31
```

ma `flip_xy` agisce sul disegno a schermo, quindi la corrispondenza fra indici d'array e TL/TR/BL/BR
**va accertata con una misura**, non assunta.

## Struttura

| | |
|---|---|
| `origin` | <https://github.com/ombreinluce/ASTAP-tilt-corners> |
| `upstream` | <https://github.com/CanardConfit/ASTAP> — per riallinearsi alle versioni future |
| ramo `expose-corners` | il lavoro |
| `patches/` | la modifica isolata come file `.patch`, **riapplicabile a versioni future** |

📌 Il file `.patch` è l'artefatto che conta: ASTAP esce spesso, e a ogni versione nuova si riparte dal
sorgente aggiornato riapplicando quattro righe.

**Versione di partenza del fork**: ASTAP `2026.07.30`.

## Come si compila

```
winget install Lazarus.Lazarus
lazbuild -B astap.lpi
```

⚠️ **Compilare prima il sorgente non modificato.** Se si patcha subito, un fallimento di build diventa
impossibile da attribuire alla modifica o all'ambiente.

## Documentazione

Piano completo, criterio di verifica e punti di arresto:
`f:\Telescopio\VsCode\Astrofotografia_C9.25_XLT\Studi&Verifiche\astap-mod.md`

## Licenza

Il codice di ASTAP resta sotto **MPL 2.0** — vedi `LICENSE`. Le modifiche sono limitate a
`unit_inspector_plot.pas` e sono elencate in `patches/`.
