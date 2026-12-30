# Mobile Proxies
[![mobile-proxies](https://raw.githubusercontent.com/oxylabs/mobile-proxies/refs/heads/main/mobile-proxies-banner.png)](https://oxylabs.io/products/mobile-proxies?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/products/mobile-proxies?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/products/proxies/mobile-proxies?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

- [What are Mobile Proxies?](#what-are-mobile-proxies)
    + [How the Proxy Pool Works](#how-the-proxy-pool-works)
    + [Core Features](#core-features)
    + [Advanced Filtering Features](#advanced-filtering-features)
- [How Mobile Proxies Work](#how-mobile-proxies-work)
    + [Basic Setup Flow](#basic-setup-flow)
    + [Proxy List and Port Mapping](#proxy-list-and-port-mapping)
    + [Available Protocols](#available-protocols)
    + [Authentication](#authentication)
- [Mobile Proxies vs Other Proxy Types](#mobile-proxies-vs-other-proxy-types)
- [When to Use Mobile Proxies](#when-to-use-mobile-proxies)
- [Fair Usage Policy](#fair-usage-policy)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn More](#learn-more)
- [Contact Us](#contact-us)

Welcome to the official repository overview for Oxylabs' [Mobile Proxies](https://oxylabs.io/products/mobile-proxies?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877) This guide provides a technical overview of how our mobile proxies work, their core features, and how to implement advanced filtering to optimize your web scraping infrastructure.

## What are Mobile Proxies?

Mobile proxies route your internet traffic through an intermediary server that uses an IP address assigned by a mobile carrier to a real handheld device connected over cellular data — 3G, 4G, LTE or 5G.

Because carriers hand the same mobile IP to many subscribers in turn, these addresses carry a high trust score with target servers, which gives developers reliable access to public data from the exact market and carrier they need.

### How the Proxy Pool Works

When your scraper sends a request through our network, it connects to a central Oxylabs backconnect gateway. The gateway then automatically assigns an available IP address from our continuously updated global pool of real mobile devices.

Developers can configure the gateway to:
- **Rotate IPs:** Assign a new IP address for every single request — this is the default behaviour, no parameter needed.
- **Maintain Sticky Sessions:** Keep the same IP address for a specified duration (up to 24 hours), which is essential for navigating multi-step forms or complex login flows.

### Core Features

To provide the best mobile proxies for enterprise-level data extraction, our infrastructure is built around these technical pillars:

- **Large mobile pool:** Access 30M+ ethically sourced mobile IPs across 140+ countries
- **Real carrier networks:** Exit nodes sit on 3G, 4G, LTE and 5G cellular networks, not in a data center
- **Precise geo-targeting:** Filter requests down to the continent, country, state, city, coordinate or ASN level, with no extra fee
- **Multiple country selection:** Target up to 20 countries from one request by listing them in the username, instead of running a separate request per market
- **Carrier (ASN) targeting:** Pin requests to a specific mobile operator, for example `ASN-21928` for T-Mobile US
- **Flexible session control:** Choose between per-request IP rotation or sticky sessions (up to 24 hours)
- **Strict one-IP sessions:** `sessid_oneip` binds a session to a single exit node instead of rotating away from it
- **Lookalike sessions:** When an exit node goes offline, continue on an IP matched to the previous one — same city, ISP and device platform — instead of an unrelated address
- **Automatic rotation:** Every request gets a new IP by default, with no proxy list to import or maintain
- **Unlimited concurrent sessions:** Scale your scraping operations without artificial connection limits
- **Stable gateway and port model:** Connect via a single endpoint `pr.oxylabs.io` without managing individual IP lists
- **Country-specific entry nodes:** Optional per-country hostnames such as `de-pr.oxylabs.io` for rotating or sticky traffic
- **Multi-protocol support:** `HTTP`, `HTTPS`, `HTTP/3` (MASQUE) and `SOCKS5` over both `TCP` and `UDP`
- **Flexible authentication:** Credentials (username/password) or IP whitelisting
- **Centralized management:** Track usage, manage sub-users, and configure limits via the Oxylabs dashboard

### Advanced Filtering Features

To maximize success rates on strictly protected targets, Oxylabs allows developers to pass specific parameters to the proxy gateway.

#### 1. Carrier (ASN) Targeting

You can route a request through a specific mobile operator by passing its ASN number in the username. T-Mobile's ASN in the US, for example, is `21928`:

```bash
curl -x pr.oxylabs.io:7777 \
  -U "customer-USERNAME-ASN-21928-sessid-abcde12345:PASSWORD" \
  https://ip.oxylabs.io/location
```

Each request uses either the country or the ASN parameter — if both are present, only the country parameter applies. Some ASNs are reserved for KYC-approved clients and answer `403 Access denied: restricted ASN`; if no IPs are available under the ASN at that moment, the request returns `502`.

Read more in the [ASN targeting documentation](https://developers.oxylabs.io/products/proxies/mobile-proxies/location-settings/asn-targeting?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877).

#### 2. Coordinate Targeting

Instead of a named place, you can ask for an exit node within a radius of a latitude/longitude pair by sending the `X-Oxylabs-Geolocation` header, formatted as `Latitude:Longitude;Accuracy radius in miles`:

```bash
curl -x pr.oxylabs.io:7777 \
  -U "customer-USERNAME:PASSWORD" \
  -H "X-Oxylabs-Geolocation: 49.9235:-97.0811;10" \
  https://ip.oxylabs.io/location
```

The radius cannot be lower than 10 miles. If no IP is found inside it, the response code is `502` — widen the radius to enlarge the search zone.

Read more in the [coordinates documentation](https://developers.oxylabs.io/products/proxies/mobile-proxies/location-settings/coordinates?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877).

#### 3. Multiple Country Selection

Rather than setting up a separate request for each market, you can list up to 20 countries in the `cc` parameter and let one rotating request set cover all of them:

```bash
curl -x pr.oxylabs.io:7777 \
  -U "customer-USERNAME-cc-DE,FR,GB,US,LT:PASSWORD" \
  https://ip.oxylabs.io/location
```

Country codes are ISO 3166-1 alpha-2 and case-insensitive. Exit nodes are distributed in proportion to the
pool size of each country, so a country with more available IPs serves a larger share of the requests. If one
of the listed countries has no IPs available, the remaining countries cover the request; if none are
available, the request returns a 502.

A country list replaces the other location parameters rather than combining with them — city, state,
continent, ASN and coordinates do not apply while `cc` carries more than one country.

Read more in the [location settings documentation](https://developers.oxylabs.io/products/proxies/mobile-proxies/location-settings?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877).

## How Mobile Proxies Work

Mobile Proxies use a backconnect gateway instead of a static IP list. Each request is routed through the Oxylabs gateway and matched to an available mobile peer based on the parameters you provide.

### Basic Setup Flow

1. **Purchase a proxy plan.** Access the global mobile IP pool directly from the dashboard.
2. **Create proxy credentials.** Generate a username and password in the [Oxylabs dashboard](https://dashboard.oxylabs.io/en/?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877).
3. **Send a test request.** Route traffic through the gateway and the rotating port:

```bash
curl -x http://pr.oxylabs.io:7777 -U customer-USERNAME:PASSWORD https://ip.oxylabs.io/location
```

The sample request above consists of:

- **Host:** `pr.oxylabs.io`
- **Port:** `7777` for rotating IPs on every request
- **Credentials:** `customer-USERNAME:PASSWORD` where the `customer-` prefix is mandatory
- **Request target:** `https://ip.oxylabs.io/location`

If the request is successful, the response will display a random mobile IP address from the global pool. Since Mobile Proxies rotate automatically, a new IP address will be assigned for every subsequent request. To keep the same IP across requests, add a `sessid` parameter to the username — see [Session control](https://developers.oxylabs.io/products/proxies/mobile-proxies/session-control?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877).

### Proxy List and Port Mapping

Mobile proxy connection details can be directly accessed in the Oxylabs dashboard. Since mobile proxies utilize a backconnect gateway rather than a static list of IPs, the connection parameters consist of:

| Column | Description |
|--------|-------------|
| Entry point | The backconnect gateway used to access the proxy pool, for example `pr.oxylabs.io` |
| Port | `7777` on the main gateway; country-specific entry nodes use their own rotating and sticky port ranges |
| Country | The geographic location targeted dynamically by appending parameters to the username |
| ASN | The mobile carrier targeted dynamically by appending parameters to the username |
| Assigned IP | A dynamic mobile IP assigned from the global pool upon a successful connection |

Alongside the main gateway, each supported market has a country-specific entry node — `de-pr.oxylabs.io:30000` returns a new German IP per request, while ports `30001-39999` on the same host hold one IP for up to 10 minutes. Country-specific ports do not support city-level targeting.

Users can also manage sub-users, track traffic usage, and generate proxy endpoints programmatically via the RESTful API. For more details, refer to the official [Mobile Proxies documentation](https://developers.oxylabs.io/products/proxies/mobile-proxies?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877).

### Available Protocols

Mobile Proxies support the following protocols:

| Protocol | Request example |
|----------|-----------------|
| HTTP | `curl -x http://pr.oxylabs.io:7777 -U customer-USERNAME:PASSWORD https://ip.oxylabs.io/location` |
| HTTPS | `curl -x https://pr.oxylabs.io:7777 -U customer-USERNAME:PASSWORD https://ip.oxylabs.io/location` |
| HTTP/3 (MASQUE)* | `masque.oxylabs.io:50000` [implementations](https://github.com/oxylabs/masque-http3-go-example) are required to run the requests, the MASQUE service runs over QUIC on a dedicated UDP Port|
| SOCKS5 (`TCP`) | `curl -x socks5h://pr.oxylabs.io:7777 -U customer-USERNAME:PASSWORD https://ip.oxylabs.io/location` |
| SOCKS5 (`UDP`) | `socks5h://socks.pr.oxylabs.io:7777` — a dedicated entry point for UDP traffic such as QUIC |

**Note:** Make sure that the libraries or third-party tools you use are compatible with `HTTPS` and `SOCKS5`. SOCKS5 proxy authentication is not supported by Google Chrome, and SOCKS5 connections do not support country-specific entry points — use username-based location parameters instead.

By default, target ports `80` (HTTP) and `443` (HTTPS) are open. Other ports require compliance verification — contact support.

*Google is a restricted target to use with UDP connection.*

### Authentication

Mobile Proxies support two primary authentication methods:

- **Username and password** — pass your credentials directly within your request headers or proxy URL string (e.g., `customer-username:password@pr.oxylabs.io:7777`).
- **IP whitelisting** — add your server's public IP address to your Oxylabs dashboard. Once whitelisted, any requests originating from that IP will be automatically authenticated without needing a username and password. Up to 10 IPv4 addresses can be whitelisted, each tied to one Mobile Proxies instance at a time. Whitelisting is not available over `SOCKS5`.

## Mobile Proxies vs Other Proxy Types

Understanding the difference between proxy types is crucial for optimizing your scraping pipeline's cost and success rate. Here is how the best mobile proxies compare to other solutions:

| Feature | Mobile Proxies | Residential Proxies | Datacenter Proxies | ISP Proxies |
|---------|----------------|---------------------|--------------------|-------------|
| Source | Real handheld devices on 3G/4G/LTE/5G carrier networks | Real user devices on home ISP connections | Cloud server data centers | ISP-assigned server IPs |
| IP seen by the target | A mobile carrier address, shared by many subscribers in turn | A home internet provider address | A data center address | A residential ISP address on a server |
| IP rotation | Automatic per request, or sticky sessions up to 24 hours | Per-request or sticky sessions | Static or limited rotation | Static or limited rotation |
| Trust score | Highest | Very high | Low to medium | High |
| Speed | Variable, depending on the cellular connection | Variable, depending on peer connection | Extremely fast | Very fast |
| Best use case | Mobile-specific targets, app testing and localized ad verification | Managing strict automated request systems and localized scraping | High-speed bulk scraping on unprotected sites | Long sessions and account management workflows |

## When to Use Mobile Proxies

Mobile Proxies are best suited for:

- **Ad verification and app testing:** Check that mobile ads are served on the right properties and reach their audience, and test mobile apps across different carriers, networks and locations.
- **Review and listing monitoring:** Collect public reviews and app-store listings as they appear to a visitor on a cellular network in a given market.
- **Mobile-first targets:** Reach public data on sites and APIs that serve a different experience — or only respond at all — to traffic arriving from a mobile carrier.
- **Localized market research:** Gather accurate, localized pricing, availability and content from the exact country, city or carrier you need.

## Fair Usage Policy

To maintain network quality for all users, the service operates under a Fair Usage Policy:

- **Bandwidth-based billing:** Strictly measured by the amount of data transferred (GB).
- **Unlimited concurrent sessions:** No limits on your concurrent connections.
- **Restricted targets:** Some targets — streaming, banking and financial, government, gaming, ticketing, mail and ad-tech sites among them — are restricted on the mobile network. A number of them can be opened after a short KYC procedure; confirm access with support before purchasing.
- **Ethical usage requirements:** All proxies must be used in accordance with Oxylabs Acceptable Use Policy. Illegal activities, credential stuffing, or DDoS attacks are strictly prohibited and will result in immediate termination.

## Practical use cases

| Use case | What the proxies do for it |
| --- | --- |
| Mobile ad verification | Traffic that reads as an ordinary cellular visitor in the market and on the carrier you choose |
| App and in-app content testing | Real 3G/4G/LTE/5G exit nodes, so an app behaves as it would on a subscriber's handset |
| Review and app-store monitoring | A new IP per request by default, so one address is never the bottleneck |
| Carrier-specific checks | ASN targeting, to pin a run to a single mobile operator |
| Price and catalogue monitoring | City- and coordinate-level targeting, where offers differ by location |
| Multi-step flows and logins | Sticky sessions through `sessid`, extended with `sesstime` when a flow runs long |
| Multi-profile browsers and account workflows | Lookalike sessions through `sessid_similar_ip`, so a lost exit node is replaced by a matching IP rather than a random one |
| Multi-market monitoring | Up to 20 countries listed in one username, so a single run covers every market instead of one run each |

## Why choose Oxylabs?

- **A large, real-device mobile pool:** 30M+ mobile IPs across 140+ countries, with continent, country, state, city, coordinate and ASN targeting at no extra cost.
- **Stability you can plan around:** an average 99.9% uptime, with 24/7 system maintenance by in-house engineers.
- **Protocols you already use:** HTTP, HTTPS, HTTP/3 (MASQUE) and SOCKS5 over TCP and UDP, authenticated with a username and password or by whitelisting your IP.
- **Ethically sourced:** the mobile pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Transparent pricing:** see [pricing](https://oxylabs.io/products/mobile-proxies/pricing?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877) for the current per-GB rates.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### How long does a sticky session last?

A session held with `sessid` lasts ten minutes by default and can be extended with `sesstime`, up to
1440 minutes (24 hours). Because the mobile pool is dynamic, the connection may end sooner — if it does,
start a session with a new session parameter. Without a `sessid` the IP changes with every request.

### Can I guarantee the same exit node for a whole session?

`sessid_oneip` binds a session strictly to one exit node; if that node drops, the request fails with
a 502 rather than quietly moving to another IP.

### What happens when the exit node goes offline mid-session?

With `sessid`, the session continues on whatever IP is free next. `sessid_similar_ip` instead moves it
to an IP that matches the previous one on city, ISP and device platform, keeping the same session ID
and expiry time. If no match is available, the request fails with a 502 rather than switching to an
unrelated address. Location parameters (`cc`, `st`, `city`) apply to the first IP of the session.

```bash
curl -x pr.oxylabs.io:7777 \
  -U "customer-USERNAME-cc-US-city-los_angeles-sessid_similar_ip-abc123-sesstime-30:PASSWORD" \
  https://ip.oxylabs.io/location
```

See the [session control documentation](https://developers.oxylabs.io/products/proxies/mobile-proxies/session-control?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877).

### How precisely can I target a location?

Continent (`cn`), country (`cc`), US state (`st`), city (`city`), coordinates with a radius, and carrier
by ASN. City targeting requires a country alongside it, and every city is accepted — though availability
in a given city at a given moment is not guaranteed, because the mobile pool is dynamic.

### Can one request cover several countries?

Yes. `cc` accepts up to 20 comma-separated ISO 3166-1 alpha-2 country codes, so a single rotating request
set can draw exit nodes from all of them instead of needing one request per country:

```bash
curl -x pr.oxylabs.io:7777 \
  -U "customer-USERNAME-cc-DE,FR,GB,US,LT:PASSWORD" \
  https://ip.oxylabs.io/location
```

IPs are spread across the listed countries in proportion to how many are available in each. The other
location parameters do not apply alongside a country list.

### Which protocols are supported?

HTTP, HTTPS, HTTP/3 (MASQUE) and SOCKS5, with SOCKS5 available over both TCP and UDP.

### What is the difference between a mobile proxy and a residential proxy?

A request sent through a mobile proxy reaches the target from a mobile carrier address on a cellular
network. A request sent through a residential proxy arrives from a home internet provider address.

### Where are these IPs from?

They are mobile carrier addresses attached to real handheld devices, sourced from informed, consenting
participants. Oxylabs is a founding member of the Ethical Web Data Collection Initiative.

### Are there targets I cannot reach?

Yes. Streaming, banking and financial, government, gaming, ticketing, mail, ad-tech and third-party
IP-checking sites are restricted on the mobile network. Some open after a short KYC procedure — confirm
with support at support@oxylabs.io before purchasing. See the
[restricted targets documentation](https://developers.oxylabs.io/products/proxies/mobile-proxies/restricted-targets?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877).

### I am connecting from China. Is there a closer entry node?

Yes — dedicated HTTPS entry nodes are available in the Hong Kong and Beijing regions, and all username
parameters work the same way on them. They can also be selected in the dashboard's Endpoint generator.

## Learn More

For detailed configuration, advanced usage, and multi-language code examples, check these official pages:

- [Get started with Mobile Proxies](https://oxylabs.io/products/mobile-proxies?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877)
- [Mobile Proxies documentation](https://developers.oxylabs.io/products/proxies/mobile-proxies?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877)
- [Making requests](https://developers.oxylabs.io/products/proxies/mobile-proxies/making-requests?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877)
- [Session control](https://developers.oxylabs.io/products/proxies/mobile-proxies/session-control?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877)
- [Response codes](https://developers.oxylabs.io/products/proxies/mobile-proxies/response-codes?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877)
- [Public API for sub-users and usage stats](https://developers.oxylabs.io/products/proxies/mobile-proxies/public-api?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877)
- [Third-party integration guide](https://developers.oxylabs.io/proxies/integration-guides/3rd-party-integrations?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877)

## Contact Us

If you have questions or need support, reach out to us at support@oxylabs.io, or through live chat, accessible via [Oxylabs Dashboard](https://dashboard.oxylabs.io/en/?utm_source=github&utm_medium=referral&utm_content=mobile-proxies&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). For enterprise-related inquiries, contact your dedicated account manager.
