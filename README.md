# Dovelavedo

Lo sport in TV oggi e dove vederlo: https://dovelavedo.github.io

## Come si aggiorna il palinsesto

L'app legge tutto da `data/events.json`. Ogni evento ha questi campi:

| Campo | Significato | Esempio |
| --- | --- | --- |
| `d` | data (AAAA-MM-GG) | `"2026-11-08"` |
| `t` | ora italiana, vuota se non confermata | `"18:00"` |
| `s` | sport: Calcio, Tennis, Motori, Basket, Pallavolo, Rugby, Football americano, Freccette | `"Calcio"` |
| `c` | competizione | `"Serie A"` |
| `n` | evento, squadre separate da "–" | `"Inter–Como"` |
| `o` | piattaforme a pagamento (codici sotto) | `["seriea_dazn","seriea_sky","seriea_now"]` |
| `f` | canali gratis (facoltativo) | `["Rai 1"]` |
| `who` | squadre o atleti, se il nome non basta (facoltativo) | `["Leclerc","Ferrari"]` |
| `x` | nota per l'utente (facoltativo) | `"Su TV8 in differita."` |
| `l` | link diretti alla partita per piattaforma (facoltativo) | `{"DAZN":"https://www.dazn.com/..."}` |
| `chg` | cambio di programma (facoltativo) | `"Spostata dalle 15:00 alle 18:00"` |

Codici delle piattaforme: `seriea_dazn` (Serie A su DAZN, incluso MyClubPass), `seriea_sky` (Sky Calcio), `seriea_now` (NOW Sport), `dazn`, `sky_sport`, `now_sport`, `prime`, `eurosport`, `lbatv`, `vbtv`, `netflix`.

`chgd` (facoltativo) è la data in cui è stato segnato il cambio: dopo 3 giorni si tolgono `chg` e `chgd`.

## Dopo ogni modifica al palinsesto

```
python3 tools/build.py
```

Rigenera le pagine "Dove vedere X–Y" nella cartella `dove-vedere/` (una per evento, pensate per Google), l'elenco e `sitemap.xml`. Vanno pubblicate insieme a `data/events.json`. Le pagine degli eventi passati restano online.

## Card "Oggi in TV"

```
python3 tools/card.py [AAAA-MM-GG] [file.png]
```

Crea l'immagine con gli eventi principali del giorno (serve la libreria Pillow). Stampa il percorso del file, oppure `NESSUN_EVENTO`.

## Cosa copriamo

Serie A (con le partite anche su Sky/NOW), Serie B, Serie C (tre gironi, Sky e NOW; orari ufficiali a blocchi di giornate dalla Lega Pro, `w` finché non escono), Premier League, LaLiga, Bundesliga, Ligue 1, Liga Portugal, Champions, Europa e Conference League delle italiane, Nazionale, Formula 1 e MotoGP (qualifiche, Sprint, gare), tennis (tornei principali e italiani, Coppa Davis, United Cup, Australian Open, grandi esibizioni come il Six Kings Slam su Netflix), EuroLeague di Milano e Virtus, Serie A basket, NBA, SuperLega, rugby (Sei Nazioni, Benetton e Zebre in URC: Sky e NOW) e NFL (DAZN, voci per giornata/turno di playoff e Super Bowl).

Se cambiano pacchetti, prezzi o codici, vanno aggiornati sia in `index.html` (PK, OFFERS, PLAT, MONTH) sia in `tools/common.py`.

`tools/build.py` crea anche pagine fisse che restano sempre online: una per competizione (es. `dove-vedere/serie-a.html`) e una per ogni squadra apparsa almeno una volta nel palinsesto (es. `dove-vedere/inter-calcio.html`). L'elenco delle squadre si accumula in `data/teams.json`: non va modificato a mano.

`w` (facoltativo) indica che la data non è ancora decisa: l'evento è messo alla domenica del weekend (o al giorno del turno) e `w` contiene il periodo da mostrare, es. "16-17 gennaio". Quando la Lega pubblica giorni e orari, si aggiorna `d`, si mette `t`, si aggiungono Sky/NOW dove servono e si toglie `w`.

## Calendari caricati

Serie A e Serie B fino all'ultima giornata, Champions/Europa/Conference fino alla fine della fase campionato, Coppa Italia (ottavi e finale), EuroLeague di Milano e Virtus fino alla fine della stagione regolare, SuperLega fino all'ultima giornata, Formula 1 e MotoGP 2027. Serie A basket solo fino a inizio dicembre: il calendario completo non era leggibile dalle fonti online.

## Campionati esteri

Premier League (`sky_sport`, `now_sport`), LaLiga (`liga_dazn`: DAZN Full o DAZN Goal; Clásico e derby di Madrid anche gratis su Mediaset), Bundesliga (`sky_sport`, `now_sport`), Ligue 1 (`ligue1plus`: piattaforma Ligue 1+), Liga Portugal (`liga_dazn`: DAZN Goal, Full o Family, solo una selezione di partite per giornata; il file openfootball è `pt.1.json`). I calendari completi vengono da openfootball (https://github.com/openfootball/football.json, cartella 2026-27): le giornate senza orari ufficiali sono messe con `w` (weekend) e vanno completate man mano, come la Serie A. Ogni giorno controlla gli orari ufficiali dei prossimi 7 giorni anche per questi campionati (Premier e Liga in particolare, che spalmano le partite tra venerdì e lunedì).

## NBA

`c` = `"NBA"`, sport Basket, nome `"Squadra di casa–Squadra ospite"` con i nomi completi (es. `"Houston Rockets–Oklahoma City Thunder"`), ora italiana: le partite nella notte vanno al giorno in cui iniziano davvero (es. 02:00 di martedì) e la nota `x` dice "Nella notte tra lunedì e martedì". Mettiamo solo le partite trasmesse in Italia:
- Sky: `["sky_sport","now_sport"]`. Sky pubblica ogni settimana l'elenco su https://sport.sky.it/nba/nba-2026-2027-partite-tv-streaming-sky-now: una volta a settimana aggiungi le partite della settimana successiva.
- Prime Video: `["prime"]` (partite in prima serata italiana, annunciate a blocchi da Prime Video). Le partite gratis anche senza Prime vanno con `"o": []` e `"f": ["Prime Video"]`.
- Nota fissa in `x`: "Tutte le partite NBA si vedono anche con NBA League Pass, abbonamento a parte."

**Sfide singole (freccette, tennis, esibizioni):** appena esce l'ordine di gioco, ogni incontro diventa una voce a sé con i due nomi nel campo `n` (es. `"Littler–Cross"`) e i giocatori in `who`; l'ora è quella di inizio della sessione e in `x` si scrive il numero d'ordine nella sessione. Non lasciare la voce generica di sessione con gli sfidanti scritti solo in `x`: nella lista dell'app `x` non si vede. Sfidanti non ancora noti: `"Humphries/Wattimena–Gilding/Schindler"`.
