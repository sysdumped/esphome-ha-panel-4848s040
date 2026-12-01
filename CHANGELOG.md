# Changelog

Formato basato su [Keep a Changelog](https://keepachangelog.com/it/1.1.0/),
versioni secondo [SemVer](https://semver.org/lang/it/) (in 0.x un aumento del minor può rompere la compatibilità).

## [Unreleased]

## [0.3.0] - 2026-12-01

### Aggiunto
- **Condizionatore nella pagina Stanze** (pensato per l'integrazione ConnectLife, va con
  qualsiasi entità `climate`): stato e temperatura attuale, 6 modalità (spento, ventilazione,
  deumidifica, freddo, caldo, auto), temperatura impostata con − / + e 4 interruttori
  configurabili. Gli interruttori accettano `switch.*` (on/off) o `select.*` (alterna tra
  `off` e `ac_select_on_option`, es. la modalità sonno ConnectLife).
  Nuove substitutions: `ent_ac`, `label_ac`, `ent_ac_opt_1..4`, `label_ac_opt_1..4`,
  `ac_select_on_option`, `ac_mode_auto`, `ac_temp_min` / `ac_temp_max` / `ac_temp_step`.
- CI: validazione (`esphome config`) delle varianti base e con relè, e build completa
  (`esphome compile`) su push e pull request.
- Release automatica: un tag `vX.Y.Z` pubblica la release con le note di questo file.

### Modificato
- Pagina Stanze: le 4 temperature passano da card grandi a una riga compatta in alto.

### Da sapere aggiornando
- Nessuna substitution esistente cambia: un deploy v0.2.0 compila senza modifiche.
- Imposta `ent_ac` e `ent_ac_opt_1..4` con le tue entità; senza, la card del condizionatore
  resta su "Non disponibile".
- Nelle card stanze compatte i nomi lunghi vengono troncati (circa 9-10 caratteri).

## [0.2.0] - 2026-11-23

### ⚠️ Breaking
- **Pagina Casa: la card termostato è sostituita da una terza card temperatura.**
  Nuove substitutions `ent_temp_3` / `label_temp_3`; `ent_climate` / `label_climate`
  rimosse (se restano nel deploy vengono ignorate).
- **`idle_timeout` e `brightness_idle` ora sono numeri senza unità.**
  Se nel tuo deploy li avevi impostati, aggiornali, altrimenti la build fallisce
  con `expected float`:
  - `idle_timeout: 60s` → `idle_timeout: "60"` (secondi)
  - `brightness_idle: "15%"` → `brightness_idle: "15"` (%)

### Aggiunto
- Due number regolabili da Home Assistant e mantenuti al riavvio:
  **Timeout dimming** (10–3600 s) e **Luminosità a riposo** (0–100 %).
  Le substitutions sopra ne impostano solo il valore iniziale.

### Rimosso
- Sensori del termostato e icona fiamma.

## [0.1.0] - 2026-11-11

Prima release testata su hardware reale.

### Aggiunto
- Pannello LVGL per Guition ESP32-S3-4848S040: pagina **Casa** (consumi su arco con soglie,
  temperature interna/esterna, termostato, 3 tasti luce) e pagina **Stanze** (4 temperature).
- Dimming automatico dopo inattività, disattivabile con lo switch **Dimming automatico**.
- `log_level` / `lvgl_log_level` per il debug del touch.
- Package opzionale per il modulo 3 relè.

### Corretto
- Mappatura del touch GT911 con `calibration` esplicita (il controller dichiara 1024×600
  ma invia coordinate 0..480).
- Rotazione spostata nella configurazione LVGL; testo a basso contrasto.

[Unreleased]: https://github.com/sysdumped/esphome-ha-panel-4848s040/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/sysdumped/esphome-ha-panel-4848s040/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/sysdumped/esphome-ha-panel-4848s040/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/sysdumped/esphome-ha-panel-4848s040/releases/tag/v0.1.0
