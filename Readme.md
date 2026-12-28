<div align="center">
  <img src="banner.png" alt="SerialX Icon" width="100%">

  # SerialX Template

  ![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
  ![Qt](https://img.shields.io/badge/GUI-QML%20%26%20PySide-41CD52?logo=qt&logoColor=white)
  ![Arduino](https://img.shields.io/badge/Arduino-Serial-00979D?logo=arduino&logoColor=white)
  ![License](https://img.shields.io/badge/License-GNU-orange)

  Template completo e preconfigurato per accelerare lo sviluppo di progetti basati su **SerialX** tra Arduino e desktop.
</div>

---

**Documentazione completa:** [SerialX Docs](https://serialxproject.github.io/serialx-docs)

## Struttura del Progetto

- `firmware/` — Codice firmware (`firmware.ino`) da caricare su Arduino.
- `dashboard/` — Applicazione client per la gestione della comunicazione, la generazione di script Python su misura e l'interfaccia grafica personalizzabile.

## Caratteristiche Principali

- **GUI moderna in QML & PySide:** interfaccia grafica personalizzabile con supporto nativo per i temi **Light** e **Dark**.
- **Generazione di script su misura:** creazione dinamica di script di comunicazione basati sui parametri selezionati nell'interfaccia utente.
- **Sistema di aggiornamento (in sviluppo):** predisposto sia per ricevere aggiornamenti del template lato sviluppatore, sia per aggiornare l'applicazione finale una volta distribuita.
- **Licenza GNU:** rilasciato sotto licenza GNU; eventuali modifiche o distribuzioni devono mantenere il codice open-source.

## Requisiti di Sistema

- **Arduino IDE:** necessario per compilare e caricare il firmware.
- **Python 3.14:** richiesto per l'esecuzione della dashboard.

## Per Iniziare

1. Esegui lo script di inizializzazione `initialize_template.ps1`.
2. Scegli la directory in cui creare il nuovo progetto.
3. Inserisci le informazioni richieste per configurare il template.
4. Carica il firmware presente in `firmware/` su Arduino tramite Arduino IDE.
5. Installa la libreria dedicata seguendo le istruzioni in [SerialX per Arduino IDE](https://github.com/SerialXProject/serialx-host).
6. Spostati in `dashboard/` e avvia l'applicazione eseguendo:

```powershell
pwsh .\run_ui.ps1
```

## Aggiornamenti della Dashboard

Per facilitare gli aggiornamenti del template, limita le modifiche personalizzate ai seguenti file/cartelle:

- Contenuto della cartella `helpers/` (mantenendo invariata l'interfaccia di funzioni e classi)
- `Components` (aggiungendo componenti solo se usati in `CustomView`)
- `qml/views/CustomView.qml`
- `viewmodels/custom_viewmodel.py`

### Procedura di aggiornamento

1. Crea una copia di backup della dashboard esistente.
2. Elimina il contenuto della dashboard eccetto:
   - Contenuto di `helpers/`
   - `Components` (solo se modificati)
   - `qml/views/CustomView.qml`
   - `viewmodels/custom_viewmodel.py`
3. Copia i file del nuovo template nella cartella `dashboard/`.
4. Verifica che i file preservati mantengano la stessa interfaccia per continuare a comunicare con il resto del programma.