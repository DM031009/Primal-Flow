# PrimalFlow

**Strumento minimalista per la disciplina e l’osservazione di sé.**  
Tracker locale per la continenza, la gestione degli impulsi e la costruzione di abitudini, progettato con principi di psicologia comportamentale.

Nessun account. Nessun server. Nessun tracking.  
Tutto vive in un unico file `index.html` e i dati restano nel browser.

---

## Caratteristiche

- **Streak giornaliero** con protezione soft e messaggio di resilienza in caso di interruzione
- **SOS adattivo**: protocolli di interruzione (fisico, respirazione, mentale) che diventano più salienti nei momenti di alta tentazione
- **Implementation Intentions**: dopo ogni protocollo SOS viene chiesto un impegno concreto per i prossimi 30 minuti, riproposto come promemoria
- **Micro-gesti a 2 minuti** dopo il completamento di un compito (per ridurre la ricerca di dopamina)
- **Log energia** (1-10) e **trigger** con correlazione automatica
- **Early Warning System**: alert visivo dopo due registrazioni consecutive di alta tentazione
- **Report di vulnerabilità** a 7 giorni
- **Analisi predittiva**: avviso calmo quando un trigger è associato a calo di energia
- **Smart Daily Surprise**: citazioni stoiche o gesti di cura contestualizzati allo stato recente (potenziamento / resilienza)
- **Grafico biofeedback** (energia, streak e picchi di tentazione)
- **Backup e ripristino** completo in JSON (export + import)
- **Export pattern** stampabile

## Filosofia

- **Calm by Design**: interfaccia silenziosa, colori naturali, nessun badge o gamification aggressiva
- **Privacy First**: zero backend, dati solo in `localStorage`
- **Friction ridotta**: micro-abitudini, framing a 2 minuti, interruzioni guidate
- **Resilienza**: l’interruzione dello streak non è trattata come fallimento

## Come usarlo

1. Scarica o apri il file `index.html`
2. Aprilo in qualsiasi browser moderno (Chrome, Firefox, Safari, Edge)
3. I dati vengono salvati automaticamente nel browser
4. Per trasferire i dati su un altro dispositivo usa **Scarica backup JSON** e poi **Importa backup JSON**

> Consigliato: usa sempre lo stesso browser/profilo. Se svuoti la cache o usi la modalità privata i dati vanno persi (a meno di non aver fatto il backup).

## Struttura tecnica

- Singolo file HTML
- Tailwind CSS (CDN)
- Chart.js (CDN)
- Vanilla JavaScript
- Schema versionato (`primalflow-v3`) con migrazione automatica dalle versioni precedenti
- Sanity check all’avvio
- Gestione errori robusta su `localStorage`

## Backup

Il file JSON esportato contiene:
- Metadati di versione
- Timestamp di esportazione
- Tutti i dati (energia, trigger, tentazione, intenzioni, motivi, streak, ecc.)

Puoi aprirlo con qualsiasi editor di testo o reimportarlo nell’app.

## Limitazioni

- I dati sono legati al browser e al dispositivo (usa il backup per spostarli)
- Non funziona offline se i CDN di Tailwind/Chart.js non sono già in cache (il core dell’app sì)
- Nessuna sincronizzazione cloud (per scelta)

## Licenza

MIT License

Copyright (c) 2026 PrimalFlow

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

*PrimalFlow – Osserva. Interrompi. Riparti.*
