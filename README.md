# 📊 Dashboard Interattiva - Python

Dashboard interattiva per il monitoraggio ambientale urbano e degli impianti sportivi, sviluppata come prototipo funzionale in Python con visualizzazioni dinamiche e mappe georiferite.

---

## 🌐 Dashboard interattiva

👉 [Visualizza la dashboard](https://sportbusinesslabconsultancy.github.io/Dashboard-Interattiva-Python/dashboard_v2.html)

---

## 📌 Descrizione

Il progetto sviluppa un prototipo funzionale di dashboard per il monitoraggio ambientale urbano, concepito come strumento dimostrativo capace di simulare la struttura, le logiche analitiche e l'interfaccia utente di un sistema di monitoraggio destinato a essere alimentato con dati reali provenienti da reti di centraline o altre fonti ufficiali.

Il progetto include anche una sezione dedicata al monitoraggio degli impianti sportivi, che introduce una dimensione di analisi a scala micro complementare rispetto a quella urbana.

---

## 🎯 Obiettivi

- Sviluppare una dashboard interattiva per il monitoraggio ambientale in Python per l'analisi dinamica della qualità dell'aria, delle acque e delle condizioni climatiche
- Infrastrutturare un modulo di generazione dati sintetici con logiche statistiche plausibili, stagionalità e variabilità territoriale per simulare serie storiche di PM10, NO₂, temperature e precipitazioni
- Progettare un'interfaccia utente multi-sezione con grafici interattivi Plotly, filtri dinamici e sezione KPI per i valori aggregati annuali
- Implementare moduli di analisi visuale avanzata con grafici a linee per i trend temporali, grafici a barre comparativi e mappa tematica georiferita

---

## 🔬 Metodologia

Il dataset è generato artificialmente tramite Pandas e NumPy, con dati strutturati su base giornaliera per un insieme di città italiane, contenenti variabili relative alla concentrazione di PM10 e NO₂, temperatura media, precipitazioni e indice sintetico di qualità delle acque.

L'interfaccia è organizzata in cinque sezioni: sintesi tramite KPI, analisi dei trend temporali, confronto territoriale tra città, mappa tematica georiferita e monitoraggio degli impianti sportivi.

La sezione impianti sportivi utilizza un dataset distinto con misurazioni giornaliere su consumi energetici, idrici e indicatori ambientali interni per diverse tipologie di impianto (stadio, palazzetto, centro sportivo).

---

## 📊 Risultati principali

- Generato e validato un database ambientale multivariato simulato su base giornaliera per molteplici città, con pattern stagionali realistici per ciascun indicatore
- Sviluppata l'architettura logica e l'interfaccia applicativa con filtri temporali e geografici reattivi
- Realizzato il sistema di visualizzazione a tre livelli: schede KPI, serie storiche continue e grafici comparativi
- Prodotto un applicativo scalabile e predisposto per l'aggancio di dati ambientali reali

---

## 🛠️ Tecnologie utilizzate

- **Python** — elaborazione e analisi dei dati
- **Plotly** — grafici interattivi
- **Pandas / NumPy** — generazione e gestione dati
- **HTML / JavaScript** — dashboard standalone interattiva

---

## 📁 Struttura del progetto

```
Dashboard-Interattiva-Python/
├── README.md
├── pythondashboard.py
├── dashboard_v2.html
├── dataset_impianti_sportivi1.csv
├── datasetdashboard2.csv
└── download.png
```

---

## 🔗 Link utili

- 🌐 [Sport Business Lab Consultancy](https://www.sblconsultancy.it/)
