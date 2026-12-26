# Filtro offerte Amazon

App web per valutare le offerte Amazon di elettronica in base al ribasso reale.

## File
- `index.html`: l'app. Doppio clic per aprirla nel browser.
- `avviso-offerte.md`: impostazioni e istruzioni dell'avviso giornaliero.

## Due versioni, dati separati
- **Versione locale** (`index.html`): salva i prodotti nel browser del computer in cui la apri. Non si sincronizzano, nemmeno tramite OneDrive. Se cancelli i dati del browser o sposti il file, l'elenco può risultare vuoto.
- **Versione online**: https://claude.ai/artifact/4p6mH1JSqz61MfYngPsGqn
  Salva i prodotti nell'account Claude ed è quella da usare sul telefono.

## Regole
- Ribasso = (prezzo abituale - prezzo attuale) / prezzo abituale
- "Buona offerta": dalla soglia scelta. "Prezzo anomalo": dal 50%.
- "Prezzo raggiunto": prezzo attuale pari o inferiore a quello desiderato.
- "Sconto da verificare": manca il prezzo abituale.

## Limiti
I prezzi si inseriscono a mano: l'app non legge Amazon.
È una pagina web, non un'app Android installabile (APK).
