# Quanto lo pago?

Fotografi un oggetto al mercatino e l'app dice il prezzo massimo da pagare per rivenderlo guadagnando.

- `index.html`: tutta l'app, in un solo file, senza build.
- Riconoscimento e ricerca prezzi usano Claude tramite la pagina artifact su claude.ai (capability `sample` con `images` e `webSearch`, più `camera` per lo scatto): nessuna chiave API.
- Aperta fuori da claude.ai, la pagina mostra solo l'esempio e il calcolatore.

**Calcolo:** prezzo massimo = rivendita minima − spese di vendita − guadagno voluto, arrotondato per difetto.

**Limite noto:** il prezzo dell'usato è una stima. Vanno controllati i venduti su eBay con il link nell'app.

**Fotocamera:** funziona nel browser; nell'app Claude mobile non è disponibile e resta la galleria.
