# Changelog

Tutti gli aggiornamenti sulle funzionalità sono registrati in questo file.

## [1.1.18] - 2026-12-23

### Added

- Immagine di un LUOGO

### Changed

- Visualizzazione VIRTU con fltro per culture
- Dettagliamento varie pagg.
- Deferimento carciamento immagini nelle pagine di dettaglio mappa

## [1.1.17] - 2026-12-21

### Added

- Aggiunta lista DIFETTI ad un PERSONAGGIO
- Rivelazioni per Armi, Armature, Elmi e Scudi famosi

### Changed

- Visualizzazione TESORI per la compagnia

## [1.1.16] - 2026-12-17

### Fixed

- Bug Fix Visualizzazione Scudi Famosi

## [1.1.15] - 2026-12-17

### Changed

- Bump Spring Boot 4.2.1

### Fixed

- Bug Fix Creazione Elmo Famoso

## [1.1.14] - 2026-12-17

### Added

- Ricompense Standard agli equipaggiamenti famosi
- Maledizioni per Manufatti e Oggetti Strabilianti

### Fixed

- Bug Fix Ordinamento Tesori

## [1.1.13] - 2026-12-17

### Changed

- Gestione ToString/EqualsAndHashCode lombok su tutte le entities

### Fixed

- Bug Fix Edit Oggetti

## [1.1.12] - 2026-12-17

### Changed

- Miglioramenti grafici per lista Eroi

### Fixed

- Minor Bug Fixes
- Configurazione lettura Header Forward per API dietro SSL Proxy
- 

## [1.1.11] - 2026-12-07

### Added

- CRUD completa per avversari

### Changed

- Miglioramenti grafici

### Fixed

- Minor Bug Fixes

## [1.1.10] - 2026-12-01

### Changed

- Session timeout impostato a 1h

### Fixed

- Bug Fix vari

## [1.1.9] - 2026-11-27

### Fixed

- Dual Select su varie pagine admin

## [1.1.8] - 2026-11-27

### Added

- Rivelazioni alle compagnie delle entità Mappa, Manufatto, Oggetto e Personaggio

### Changed

- Separazione logica di controllo utenza admin con ContestoGiocatoreService

### Fixed

- Errore privilegi su barra di navigazione

## [1.1.7] - 2026-11-26

### Added

- Audit Log per le operazioni di modifica via GUI (solo AUTH, EROE e COMPAGNIA al momento)

### Changed

- Concessa possibilità di modifica del proprio Eroe agli utenti giocatori
- Bump Spring Boot 4.2.0
- Gestione mappe migliorata
- Multipart impostato al massimo a 100MB

### Fixed

- Impresa Obbligatoria su Form viaggio
- Migliorie per visualizzazioni su schermi ridotti

## [1.1.6] - 2026-11-19

### Fixed

- config.yaml HA modificata sintassi per il mount della cartella share

## [1.1.5] - 2026-11-19

### Fixed

- Web Config file statici

## [1.1.4] - 2026-11-19

### Added

- FileStorageService per gestione risorse statiche del progetto.
- Funzionalità "Impersonate": un utente ADMIN può impersonare un altro utente del sistema tramite la pagina della lista Users.
- Nuova Entity: Impresa - Raggruppamento di viaggi legata funzionalmente ad una compagnia.
- Pagine di dettaglio/edit per varie entità.
- Form per admin/gm di edit di un eroe.
- Aggiunto Genere dell'Eroe.
- Percezione dell'Occhio aggiunto alla Compagnia.
- Competate pagine CRUD per tutte le entità oggetto di persistenza nel DB.

### Changed

- Spostamento delle immagini fuori dalle risorse statiche del progetto, in maniera tale da poter essere utilizzate tramite volume Docker. I nuovi path delle risorse statiche di produzione saranno */share/images* e */share/tiles*.
- Standardizzazione del formato PNG delle immagini.
- Leaflet inserito fra le librerie importate come webjars (aggiunto Leaflat.Draw per l'edit delle mappe).

### Fixed

- Creazione/Modifica compagnia concesso solo ad ADMIN/GM.
- Back button in molte pagine.
- Creazione nuovo User.
- Creazione nuovo Eroe.
- Cancellazione Eroe.

## [1.1.3] - 2026-09-09

### Changed

- Migration to Spring Boot *4.0*.
- Bump Spring Boot to *4.1.1*.
- Bump springdoc-openapi-starter-webmvc-ui to *3.1.1*.

### Added

- *DataTables* webjar per la pagina dei viaggi della compagnia.

### Fixed

- *@ToString* Lombok migliorato per varie entity.

## [1.1.2] - 2026-09-08

### Added

- Numero di versione su schermata di login.

### Fixed

- Hash value di `Eroe`.

## [1.1.1] - 2026-09-08

### Changed

- Riduzione sostanziale codice usando *@Data* lombok.

### Fixed

- Puntamento */opt/java/openjdk/bin/java* in run.sh.

## [1.1.0] - 2026-09-08

### Fixed

- `jq` dentro run.sh effettuata da root.

## [1.0.4] - 2026-09-08

### Added

- Supporto _Lombok_ per riduzione boilerplate.

### Changed

- Preparazione migrazione a *Spring Boot 4.x*.
- Rimosse annotazioni *Autowired*.

### Fixed

- Config page: version retrieved using Build Information from maven plugin.

## [1.0.3] - 2026-09-07

### Added

- Gestione options HA: HA espone le options dell'addon, Supervisor le salva in /data/options.json, lo script run.sh dovrà occuparsi di leggerle usando jq e mapparle in opportune variabili d'ambiente leggibili da Spring Boot.
- Aggiunta JAVA_OPTS da linea di comandi esposte tramite option HA.
- ApplicationConfigInfo - Visualizzazione opzioni (readonly) anche direttamente dalla GUI - Solo ROLE_ADMIN.

### Changed

- Dockerfile: supporto `jq` per lettura delle opzioni HA e impostazione JAVA_OPTS.
- run.sh: supporto `jq` e JAVA_OPTS

## [1.0.2] - 2026-09-04

### Added

- logo.png aggiunto alle risorse statiche

### Changed

- workflow CI tra i repository unicoanello e unicoanello-ha-addons: il workflow su unicoanello si attiva solo quando viene effettuato un tag del repository e si occupa di effettuare il build del progetto e dell'immagine docker; a questo punto effettua il trigger del workflow sul repository pubblico (usando il PAT HA_ADDONS_TOKEN) passando il numero di versione e nome del tag. Il workflow su unicoanello-ha-addons effettua il checkout di questo tag (usando il token UNICOANELLO_READ_TOKEN), aggiorna concordemente config.yaml, changelog e readme ed effettua commit e tag.
- Ottimizzazione Dockerfile.
- Preparazione per migrazione a Spring Boot 4.

## [1.0.1] - 2026-09-03

### Added

- Workflow Action CI/CD per pubblicazione artefatti per generare immagine docker per addon HA tramite webhook.
- .dockerignore per escludere i file IDE dal build context.

### Changed

- Variabili d'ambiente per proprietà applicative su application.yml.
- Dockerfile più specifico.

### Removed

- App Repository e Addon Home Assistant, spostato su progetto separato unicoanello-ha-addons.

## [1.0.0] - 2026-09-02

### Added

- Schema SQL con dati iniziali.
- KB Completa dal manuale base.
- UI per Edit Compagnia.
- UI per schede personaggio degli eroi.
- Onboarding Utenti.