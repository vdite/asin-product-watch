<img src="assets/icon.svg" alt="" width="96" align="right">

# ASIN Product Watch

**English** · [Deutsch](README.de.md)

Detailed article with screenshots, real-world experience and a YAML generator (in German): [Kostenlose Geniuslink-Alternative prüft Amazon-Affiliate-Links mit der Creators API](https://mizine.de/homeserver/amazon-affiliate-links-pruefen/)

A ZimaOS/Docker app that watches any ASINs through Amazon's **official Creators API** and sends Pushover notifications when something changes. The app does not read Amazon store pages and needs no browser scraper.

The web interface runs on port **8644** by default. There you can add ASINs (not links), remove them and check them right away. The web interface and the notifications are in German.

## Motivation

Amazon affiliates should regularly check whether the products they promote are still available and whether the official API still returns a Featured Offer for them. If a product becomes unavailable, disappears from the catalog or Amazon no longer returns usable offer data, the affected affiliate links can be removed, replaced or switched to a suitable alternative quickly. That is what ASIN Product Watch was built for.

> [!WARNING]
> **Only run it on your private local network.** The web interface has no login and no password protection. Do not expose port **8644** to the internet, whether through router port forwarding, a public domain or a publicly reachable reverse proxy.

![ASIN Product Watch with fictional technical demo products](assets/screenshots/dashboard-demo.png)

*The screenshot uses fictional demo products and synthetically generated product images only.*

## What is monitored

- Whether the product can still be retrieved through the API
- Availability and availability message
- Price and currency
- Title, brand/manufacturer and parent ASIN
- Seller and condition of the Featured Offer
- Product image, features, product details and classification
- Deal information
- Export of the watchlist as a plain text file with one ASIN per line

On the first check, the app stores a baseline. For a product that is available as usual, no notification is sent at that point on purpose. If it is already unavailable, out of stock or not accessible through the API on the first check, you get a warning immediately. Every later difference creates an event and a Pushover notification. If Pushover could not be reached temporarily, the notification stays in a persistent queue and is retried on the next check.

## Why the Creators API instead of PA-API 5?

Amazon has deprecated the Product Advertising API 5.0. New and existing integrations are expected to use the Creators API; old PA-API calls may be rejected with HTTP 403. The Creators API uses OAuth 2.0 with a Credential ID, a Credential Secret and a Credential Version.

Official Amazon documentation:

- [Creators API: introduction](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/introduction)
- [Registration and credentials](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/onboarding/register-for-creators-api)
- [GetItems](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/api-reference/operations/get-items)
- [PA-API 5 deprecation](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/paapiv5-deprecation)

Access requires a fully accepted Amazon Associates account. Amazon currently requires at least ten qualifying sales in the past 30 days for API access. Creators API credentials are created in Associates Central under **Tools → Creators API**. Old AWS/PA-API keys do not work.

## Required environment variables

| Variable | Meaning | Germany |
|---|---|---|
| `AMAZON_CREDENTIAL_ID` | Creators API Credential ID | required |
| `AMAZON_CREDENTIAL_SECRET` | Creators API Secret | required |
| `AMAZON_CREDENTIAL_VERSION` | determines the OAuth endpoint (`3.1`, `3.2` or `3.3`) | `3.2` |
| `AMAZON_PARTNER_TAG` | Associates tracking ID | required |
| `AMAZON_MARKETPLACE` | target marketplace | `www.amazon.de` |
| `PUSHOVER_APP_TOKEN` | API token of your Pushover application | required |
| `PUSHOVER_USER_KEY` | Pushover user/group key | required |
| `DEFAULT_CHECK_INTERVAL_MINUTES` | initial check interval | optional, `60` |
| `DEFAULT_PRICE_THRESHOLD_PERCENT` | initial price threshold in percent (`0` = every change) | optional, `10` |
| `MAX_WATCHLIST_SIZE` | maximum number of ASINs | optional, `500` |
| `TZ` | display time zone including daylight saving time | optional, `Europe/Berlin` |

Credentials are only read from the container environment. They are never written to `config.json` or `state.json` and are never shown in the web interface.

## Installation

The ready-made multi-arch image `ghcr.io/vdite/asin-product-watch:latest` for `amd64` and `arm64` is publicly available in the GitHub Container Registry. There is nothing to build. The easiest way to create your YAML is the [YAML generator in the article](https://mizine.de/homeserver/amazon-affiliate-links-pruefen/#Die_YAML_mit_dem_Generator_erstellen) (in German); alternatively, use one of the ready-made files in this repository.

### ZimaOS and CasaOS

1. Download [`zimaos-compose.yml`](zimaos-compose.yml) and fill in the empty Amazon and Pushover environment variables.
2. In ZimaOS, open **App Store → Install a customized app → Import** and upload the file.
3. Install the app and open `http://<zima-ip>:8644`.
4. First send a test message under **Pushover testen** (**Testnachricht senden**), then add ASINs.

Persistent data is stored in `/DATA/AppData/asin-product-watch`. The ZimaOS packaging follows the official Compose plus `x-casaos` format.

### Portainer

1. Open **Stacks → Add stack** and enter `asin-product-watch` as the name.
2. Choose **Web editor** and paste the contents of [`portainer-stack.yml`](portainer-stack.yml).
3. Under **Environment variables**, add at least `AMAZON_CREDENTIAL_ID`, `AMAZON_CREDENTIAL_SECRET`, `AMAZON_PARTNER_TAG`, `PUSHOVER_APP_TOKEN` and `PUSHOVER_USER_KEY`. For a marketplace other than amazon.de, also set `AMAZON_MARKETPLACE` and `AMAZON_CREDENTIAL_VERSION`.
4. Choose **Deploy the stack** and open `http://<server-ip>:8644`.

To update, open the stack and choose **Update the stack** with **Re-pull image** enabled.

### Docker Compose

```bash
cp .env.example .env
# fill in .env
docker compose up -d
```

Then open `http://localhost:8644`. Data is stored in the `./data` folder. Logs and health check:

```bash
docker compose logs -f
docker inspect --format '{{json .State.Health}}' asin-product-watch
```

To update, run `docker compose pull && docker compose up -d`.

## Image build

The workflow [`.github/workflows/docker-publish.yml`](.github/workflows/docker-publish.yml) builds images for `linux/amd64` and `linux/arm64` on every push to `main` and on `v*` tags and publishes them to GHCR. For your own changes, build the image locally with `docker build -t asin-product-watch .` or check it with the smoke test below.

## Data and behavior

- `config.json`: watchlist, interval, price threshold, products with ignored stock changes and CSRF token
- `state.json`: latest product data, events and pending Pushover notifications
- GetItems is called in batches of at most ten ASINs.
- Between batches the app waits at least one second, matching Amazon's initial limit of at most one request per second.
- A complete API or network failure does not change any product data and therefore does not trigger a false "unavailable" notification.
- If a successful GetItems response reports an ASIN as `ItemNotAccessible` or does not return it, the product counts as unavailable or not accessible.
- If `offersV2.listings` is missing or Amazon only returns an `OUT_OF_STOCK` placeholder without price and seller, the app shows a yellow "no Featured Offer in the API" instead of "out of stock". Only two consecutive checks without a Featured Offer trigger a warning. The Amazon website may still show an offer for a specific delivery address.
- Amazon product data, image URLs, events and pending notifications are removed after 24 hours at the latest if they have not been successfully refreshed through the API. ASINs are kept.
- Price changes are only reported once they reach the threshold set in the web interface (default 10 %, `0` reports every change). The comparison is made against the last reported price, so many small steps add up. Because of the 24-hour rule, this reference price expires if it has not been confirmed for a day; the most recently fetched price then becomes the new baseline. A price that disappears or newly appears and a currency change are always reported.
- Changes to the availability message, such as "Nur noch 4 auf Lager" becoming "Nur noch 5 auf Lager" (only 4 vs. 5 left in stock), are reported by default. The price threshold does not apply to them. Some sellers change their stock figures constantly. **Bestandsänderungen ignorieren** (ignore stock changes) turns this off per product: as long as the product is in stock or in scarce stock, the app then reports neither changed stock counts nor switches between "auf Lager" (in stock) and "knapper Bestand" (scarce stock). Out of stock, unavailable, a missing Featured Offer, price, seller and catalog changes are still reported. The selection is stored in `config.json` under `quiet_stock_asins`.
- The configurable check interval is therefore limited to at most 1440 minutes; by default the app checks every hour.

The web interface has no login. It must only be reachable on a trusted local network and must not be exposed to the public internet.

## License

The project's own source code is released under the [MIT License](LICENSE). Notes on Python, `tzdata` and the components of the container base image are in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

The MIT License does not apply to product data, images, trademarks or other content provided through the Creators API. Users need their own eligible Associates account, their own credentials and must comply with the [Creators API and Associates terms](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/license-agreement) that apply to their marketplace. This project is independent and is neither operated nor endorsed by Amazon.

## Tests

```bash
python -m unittest discover -s tests -v
./scripts/smoke-test.sh
```

The smoke test builds a local image, starts a temporary container on an automatically chosen free port, waits for the Docker health check, checks the web interface and `/data`, and then removes the test container again.
