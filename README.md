# Break Those Blocks

Un gioco Brick Breaker 2D sviluppato in Unity, con sistemi di punteggio, vite e livelli progressivi.

---

## Come si gioca

- Frecce direzionali o A / D per muovere la barra
- Click sinistro del mouse per lanciare la pallina e iniziare la partita
- Distruggi tutti i mattoni per passare al livello successivo
- Non far cadere la pallina — hai 3 vite!

---

## Funzionalità

| Feature | Descrizione |
|---|---|
| Barra controllabile | Movimento fluido con limiti di campo |
| Pallina fisica | Velocità costante con rimbalzi realistici |
| Mattoni colorati | 1, 2 o 3 vite per mattone con cambio colore |
| Sistema vite | 3 vite con icona cuore e numero aggiornato in tempo reale |
| Punteggio e Record | Score per tipo di mattone, high score salvato in locale |
| Livelli progressivi | Velocità pallina e righe mattoni aumentano ogni livello |
| Effetti sonori | Suoni per rimbalzo, colpo mattone e game over |

---

## Script principali

```
Assets/Scripts/
├── BarraController.cs       # Movimento barra giocatore
├── pallinaController.cs     # Fisica e comportamento pallina
├── MattoneManager.cs        # HP, colori e distruzione mattoni
├── MattoneSpawner.cs        # Generazione griglia mattoni
├── GameManager.cs           # Flusso di gioco (start, game over, win)
├── ScoreManager.cs          # Punteggio e high score (PlayerPrefs)
├── ViteManager.cs           # Sistema vite con UI
└── NextLevelManager.cs      # Livelli progressivi e difficoltà crescente
```

---

## Requisiti

- Unity 6000.x o superiore
- Package TextMeshPro (incluso in Unity)
- Package 2D Physics (incluso in Unity)

---

## Come eseguire il progetto

1. Clona il repository:
   ```bash
   git clone https://github.com/tuo-username/break-those-blocks.git
   ```
2. Apri Unity Hub, Add project from disk e seleziona la cartella clonata
3. Apri la scena principale: Assets/Scenes/MainScene
4. Premi Play

---

## Gioca Online

[Clicca qui per giocare](https://tuo-username.github.io/break-those-blocks)

Versione WebGL — nessuna installazione richiesta, gioca direttamente nel browser.

---

## Build WebGL per GitHub Pages

1. In Unity: File -> Build Settings
2. Seleziona WebGL -> Switch Platform
3. Clicca Build e scegli la cartella docs/
4. Su GitHub: Settings -> Pages -> Source -> /docs
5. Attendi qualche minuto e il gioco è online

---

## Screenshot

*(Aggiungi qui screenshot del gioco)*

---

## Autori

Sviluppato da Samuele Livi e Tiberi Alessandro
Email: livitiberi1@gmail.com

---

## Licenza

Distribuito sotto licenza MIT. Vedi LICENSE per maggiori dettagli.
