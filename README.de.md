<img src="assets/icon.svg" alt="" width="96" align="right">

# ASIN Product Watch

[English](README.md) · **Deutsch**

Ausführlicher Beitrag mit Screenshots, Erfahrungen aus dem Alltag und YAML-Generator: [Kostenlose Geniuslink-Alternative prüft Amazon-Affiliate-Links mit der Creators API](https://mizine.de/homeserver/amazon-affiliate-links-pruefen/)

Eine ZimaOS-/Docker-App, die beliebige ASINs über Amazons **offizielle Creators API** beobachtet und bei Änderungen Pushover-Nachrichten sendet. Die App liest keine Amazon-Shopseiten aus und benötigt keinen Browser-Scraper.

Die Weboberfläche läuft standardmäßig auf Port **8644**. Dort lassen sich ASINs (keine Links) hinzufügen, entfernen und sofort prüfen.

## Motivation

Amazon Affiliates sollten regelmäßig prüfen, ob ihre beworbenen Produkte noch verfügbar sind und von der offiziellen API weiterhin mit einem Featured Offer ausgeliefert werden. Fällt ein Produkt aus, verschwindet aus dem Katalog oder liefert Amazon keine verwertbaren Angebotsdaten mehr, können betroffene Affiliate-Links zeitnah entfernt, ersetzt oder auf eine passende Alternative umgestellt werden. Genau dafür wurde ASIN Product Watch gebaut.

> [!WARNING]
> **Nur im privaten lokalen Netzwerk betreiben.** Die Weboberfläche besitzt keinen Login und keinen Passwortschutz. Port **8644** darf nicht per Router-Portfreigabe, öffentlicher Domain oder öffentlich erreichbarem Reverse Proxy ins Internet gestellt werden.

![ASIN Product Watch mit fiktiven technischen Demo-Produkten](assets/screenshots/dashboard-demo.png)

*Der Screenshot verwendet ausschließlich fiktive Demo-Produkte und synthetisch erzeugte Produktbilder.*

## Was überwacht wird

- Erreichbarkeit des Produkts über die API
- Verfügbarkeit und Verfügbarkeitshinweis
- Preis und Währung
- Titel, Marke/Hersteller und Parent-ASIN
- Verkäufer und Zustand des Featured Offers
- Produktbild, Merkmale, Produktdetails und Klassifizierung
- Deal-Informationen
- Export der Watchlist als reine Textdatei mit einer ASIN pro Zeile

Beim ersten Abruf speichert die App einen Startwert. Für ein normal verfügbares Produkt wird dabei absichtlich noch keine Meldung gesendet; ist es bereits bei der Erstprüfung nicht verfügbar, nicht auf Lager oder nicht über die API zugänglich, kommt sofort eine Warnung. Jede spätere Abweichung erzeugt ein Ereignis und eine Pushover-Nachricht. Konnte Pushover vorübergehend nicht erreicht werden, bleibt die Nachricht in einer persistenten Warteschlange und wird bei der nächsten Prüfung erneut versucht.

## Warum Creators API statt PA-API 5?

Amazon hat die Product Advertising API 5.0 abgekündigt. Neue und bestehende Integrationen sollen die Creators API verwenden; alte PA-API-Aufrufe können mit HTTP 403 abgewiesen werden. Die Creators API verwendet OAuth 2.0 mit Credential ID, Credential Secret und Credential Version.

Offizielle Amazon-Dokumentation:

- [Creators API – Einführung](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/introduction)
- [Registrierung und Credentials](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/onboarding/register-for-creators-api)
- [GetItems](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/api-reference/operations/get-items)
- [PA-API-5-Abkündigung](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/paapiv5-deprecation)

Für den Zugriff ist ein final akzeptiertes Amazon-PartnerNet-/Associates-Konto nötig. Amazon nennt aktuell mindestens zehn qualifizierte Verkäufe in den vergangenen 30 Tagen als Voraussetzung für den API-Zugriff. Die Creators-API-Zugangsdaten werden in Associates Central unter **Tools → Creators API** erzeugt. Alte AWS-/PA-API-Keys funktionieren nicht.

## Benötigte Umgebungsvariablen

| Variable | Bedeutung | Deutschland |
|---|---|---|
| `AMAZON_CREDENTIAL_ID` | Creators API Credential ID | erforderlich |
| `AMAZON_CREDENTIAL_SECRET` | Creators API Secret | erforderlich |
| `AMAZON_CREDENTIAL_VERSION` | bestimmt den OAuth-Endpunkt | `3.2` |
| `AMAZON_PARTNER_TAG` | PartnerNet Tracking-ID | erforderlich |
| `AMAZON_MARKETPLACE` | Ziel-Marktplatz | `www.amazon.de` |
| `PUSHOVER_APP_TOKEN` | API-Token deiner Pushover-Anwendung | erforderlich |
| `PUSHOVER_USER_KEY` | Pushover User/Group Key | erforderlich |
| `DEFAULT_CHECK_INTERVAL_MINUTES` | Startwert des Intervalls | optional, `60` |
| `DEFAULT_PRICE_THRESHOLD_PERCENT` | Startwert der Preisschwelle in Prozent (`0` = jede Änderung) | optional, `10` |
| `MAX_WATCHLIST_SIZE` | maximale Anzahl ASINs | optional, `500` |
| `TZ` | Anzeigezeitzone inklusive Sommerzeit | optional, `Europe/Berlin` |

Zugangsdaten werden nur aus der Container-Umgebung gelesen. Sie landen weder in `config.json` noch in `state.json` und werden nie in der Weboberfläche ausgegeben.

## Installation

Das fertige Multi-Arch-Image `ghcr.io/vdite/asin-product-watch:latest` für `amd64` und `arm64` liegt öffentlich in der GitHub Container Registry. Bauen musst du nichts. Am bequemsten erstellst du die YAML mit dem [YAML-Generator im Beitrag](https://mizine.de/homeserver/amazon-affiliate-links-pruefen/#Die_YAML_mit_dem_Generator_erstellen), alternativ nimmst du eine der fertigen Dateien aus diesem Repository.

### ZimaOS und CasaOS

1. [`zimaos-compose.yml`](zimaos-compose.yml) herunterladen und die leeren Amazon- und Pushover-Umgebungsvariablen ausfüllen.
2. In ZimaOS **App Store → Benutzerdefinierte App installieren → Import** öffnen und die Datei hochladen.
3. Die App installieren und `http://<zima-ip>:8644` öffnen.
4. Zuerst unter **Pushover testen** eine **Testnachricht senden**, dann ASINs hinzufügen.

Persistente Daten liegen unter `/DATA/AppData/asin-product-watch`. Die ZimaOS-Verpackung folgt dem offiziellen Compose- plus `x-casaos`-Format.

### Portainer

1. **Stacks → Add stack** öffnen und `asin-product-watch` als Namen eintragen.
2. **Web editor** auswählen und den Inhalt von [`portainer-stack.yml`](portainer-stack.yml) einfügen.
3. Unter **Environment variables** mindestens `AMAZON_CREDENTIAL_ID`, `AMAZON_CREDENTIAL_SECRET`, `AMAZON_PARTNER_TAG`, `PUSHOVER_APP_TOKEN` und `PUSHOVER_USER_KEY` eintragen. Für einen anderen Marktplatz als amazon.de zusätzlich `AMAZON_MARKETPLACE` und `AMAZON_CREDENTIAL_VERSION`.
4. **Deploy the stack** wählen und `http://<server-ip>:8644` öffnen.

Für ein Update den Stack öffnen und **Update the stack** mit aktiviertem **Re-pull image** wählen.

### Docker Compose

```bash
cp .env.example .env
# .env ausfüllen
docker compose up -d
```

Danach `http://localhost:8644` öffnen. Die Daten liegen im Ordner `./data`. Logs und Healthcheck:

```bash
docker compose logs -f
docker inspect --format '{{json .State.Health}}' asin-product-watch
```

Ein Update holst du mit `docker compose pull && docker compose up -d`.

## Image-Build

Der Workflow [`.github/workflows/docker-publish.yml`](.github/workflows/docker-publish.yml) baut bei jedem Push auf `main` und bei Tags `v*` Images für `linux/amd64` und `linux/arm64` und veröffentlicht sie in GHCR. Für eigene Änderungen baust du das Image lokal mit `docker build -t asin-product-watch .` oder prüfst es mit dem Smoke-Test unten.

## Daten und Verhalten

- `config.json`: Watchlist, Intervall, Preisschwelle, Produkte mit ignorierten Bestandsänderungen und CSRF-Token
- `state.json`: frischer Produktstand, Ereignisse und ausstehende Pushover-Nachrichten
- GetItems wird in Batches von maximal zehn ASINs aufgerufen.
- Zwischen mehreren Batches wartet die App mindestens eine Sekunde, passend zum anfänglichen Amazon-Limit von höchstens einem Request pro Sekunde.
- Ein kompletter API-/Netzwerkfehler ändert keinen Produktstand und löst deshalb keine falsche „nicht verfügbar“-Meldung aus.
- Ein erfolgreiches GetItems-Ergebnis, in dem eine ASIN als `ItemNotAccessible` gemeldet oder nicht zurückgegeben wird, gilt als nicht verfügbar bzw. nicht zugänglich.
- Fehlt `offersV2.listings` oder liefert Amazon lediglich einen `OUT_OF_STOCK`-Platzhalter ohne Preis und Verkäufer, zeigt die App gelb „kein Featured Offer in der API“ statt „nicht auf Lager“. Erst zwei aufeinanderfolgende Prüfungen ohne Featured Offer erzeugen eine Warnung. Die Amazon-Webseite kann für eine konkrete Lieferadresse trotzdem ein Angebot anzeigen.
- Amazon-Produktdaten, Bild-URLs, Ereignisse und ausstehende Nachrichten werden spätestens nach 24 Stunden entfernt, wenn sie nicht erfolgreich über die API erneuert wurden. ASINs bleiben erhalten.
- Preisänderungen werden erst gemeldet, wenn sie die in der Weboberfläche einstellbare Schwelle erreichen (Standard 10 %, `0` meldet jede Änderung). Verglichen wird mit dem zuletzt gemeldeten Preis, sodass sich viele kleine Schritte aufsummieren. Wegen der 24-Stunden-Regel verfällt dieser Vergleichspreis, wenn er einen Tag lang nicht bestätigt wurde; dann gilt der zuletzt abgerufene Preis als neuer Ausgangswert. Ein verschwundener oder neu auftauchender Preis und ein Währungswechsel werden immer gemeldet.
- Änderungen am Verfügbarkeitshinweis, etwa von „Nur noch 4 auf Lager“ auf „Nur noch 5 auf Lager“, werden standardmäßig gemeldet. Die Preisschwelle gilt dafür nicht. Manche Händler ändern den Bestand ständig. Mit **Bestandsänderungen ignorieren** lässt sich das pro Produkt abschalten: Solange das Produkt auf Lager oder knapp auf Lager ist, meldet die App dann weder geänderte Stückzahlen noch den Wechsel zwischen „auf Lager“ und „knapper Bestand“. „Nicht auf Lager“, „nicht verfügbar“, ein fehlendes Featured Offer, Preis, Verkäufer und Katalogänderungen werden weiter gemeldet. Die Auswahl steht in `config.json` unter `quiet_stock_asins`.
- Das konfigurierbare Prüfintervall ist deshalb auf höchstens 1440 Minuten begrenzt; standardmäßig wird stündlich aktualisiert.

Die Weboberfläche besitzt keinen Login. Sie darf ausschließlich im vertrauenswürdigen lokalen Netzwerk erreichbar sein und nicht ins öffentliche Internet freigegeben werden.

## Lizenz

Der eigene Quellcode ist unter der [MIT-Lizenz](LICENSE) veröffentlicht. Hinweise zu Python, `tzdata` und den Komponenten des Container-Basisimages stehen in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

Die MIT-Lizenz gilt nicht für Produktdaten, Bilder, Marken oder sonstige Inhalte, die über die Creators API bereitgestellt werden. Nutzer benötigen ein eigenes berechtigtes Associates-/PartnerNet-Konto, eigene Zugangsdaten und müssen die für ihren Marktplatz geltenden [Creators-API- und Associates-Bedingungen](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/license-agreement) einhalten. Das Projekt ist unabhängig und wird weder von Amazon betrieben noch unterstützt.

## Tests

```bash
python -m unittest discover -s tests -v
./scripts/smoke-test.sh
```

Der Smoke-Test baut ein lokales Image, startet einen temporären Container auf einem automatisch gewählten freien Port, wartet auf den Docker-Healthcheck, prüft Weboberfläche und `/data` und räumt den Testcontainer anschließend wieder auf.
