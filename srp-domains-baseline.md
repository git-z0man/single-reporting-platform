---
source: ENISA — CRA Single Reporting Platform (SRP), production DNS zone
zone: cra-srp.enisa.europa.eu
edge: 185.8.236.33-185.8.236.77 (WEDOS Global, CZ — filtering anycast proxy, not the origin; see Infrastructure)
test_zone: test-cra-srp.enisa.europa.eu
state: srp-domains/ (manifest.json, status.md, reachability-log.csv, evidence/)
check: srp-domains/check.sh
expected_go_live: 2026-09-11
retrieved: 2026-09-06
purpose: Reachability baseline for the SRP production environment. The routine re-checks all 29 hosts, records the first successful HTTP response per host, detects new hosts appearing in the zone, and verifies the assumed country-to-CSIRT mapping once the platform answers.
note: Only an HTTP status code relayed from upstream counts as live. TCP and TLS are recorded but are forged by an intercepting egress proxy in the monitoring environment — see "Why a TLS handshake is not evidence" below.
last_check: 2026-12-10
last_architecture_check: 2026-12-04
last_change: 2026-12-04
---

# CRA SRP — Production domain reachability baseline

The reporting obligation under CRA Article 14 applies from **11 September
2026**. **The platform went live on that date** — all 29 production hosts
returned genuine, non-edge-decoy HTTP responses starting 11:24 UTC. This page
is the baseline that the reachability routine updates when that changes.

## Current state

| | |
|---|---|
| Hosts watched | **29** (portal, auth, 27 Member State instances) |
| Live | **29 / 29 — control run 2026-11-24 21:45 UTC** with the retrying `check.sh` (a host now counts as down only after three failed attempts). Earlier that day 28 / 29 at the close of the 06:14 UTC run (`be` reset; every host answered on direct retry — repeated single-run connection resets, not an outage; see Delta history). Before that: **29 / 29 — recovered 2026-10-10, first seen 08:39 UTC** (outage seen from 06:02 UTC; go-live confirmed 2026-09-11, first at 11:24:01 UTC (28 hosts), `es` followed at 11:36:58 UTC after a monitoring-side DNS blind spot; see Delta history) |
| Zone | `cra-srp.enisa.europa.eu` — independently delegated |
| Edge | 45-address WEDOS pool `185.8.236.33`–`185.8.236.77` (WEDOS Global, CZ) |
| State | **LIVE** again since the 2026-10-10 08:39 UTC run (launch confirmed 2026-09-11) |
| Expected go-live | **reached** — 11 September 2026, 11:24:01 UTC |
| Last check | 2026-12-10 |
| Last change | 2026-12-04 CSIRT list: Spain's links now point at INCIBE-CERT's CRA reporting page (coordinator unchanged); earlier: 2026-11-24 21:45 UTC control run after the retry fix: `be` PROVISIONED -> LIVE, 29/29; earlier: 2026-11-24 06:08–06:14 UTC five `check.sh` runs each lost 1–4 random hosts to a connection reset (12 hosts in all, only `bg` twice in a row); every host answered on direct retry (flapping, not an outage); earlier: 2026-11-19 07:09 UTC `hu` and `ie` failed one run with a connection reset and answered again at 07:10 UTC (transient, not an outage); earlier: 2026-11-12 `portal` now answers HTTP 401 with a WEDOS proof-of-work challenge page instead of the SRP origin (still counted LIVE by `check.sh`); earlier: 2026-10-18 CSIRT list: Spain contact links changed; earlier: 2026-10-10 08:39 UTC — **all 29 hosts PROVISIONED -> LIVE** (recovery); earlier: 2026-10-10 06:02 UTC all 29 LIVE -> PROVISIONED (timeouts); 2026-09-11 **go-live**: all 29 hosts LIVE, portal/auth/country instances all answering with real SRP application content; see Delta history |

Live per-host detail: [`srp-domains/status.md`](srp-domains/status.md).

## Naming scheme

Final scheme is `<function|country-code>.cra-srp.enisa.europa.eu`.

| Host | Role |
|---|---|
| `portal.cra-srp.enisa.europa.eu` | front door — portal/relay to the national CSIRT |
| `auth.cra-srp.enisa.europa.eu` | SSO / identity provider |
| `<cc>.cra-srp.enisa.europa.eu` | one instance per Member State (27) |

The earlier candidate name **`crasrp.eu` was discarded** — confirmed NXDOMAIN
on 2026-09-06, as is `cra-srp.eu`.

## Infrastructure

**Zone delegation.** `cra-srp.enisa.europa.eu` is delegated separately from
`enisa.europa.eu`, to Azure DNS: `ns1-02.azure-dns.com`, `ns2-02.azure-dns.net`,
`ns3-02.azure-dns.org`, `ns4-02.azure-dns.info`.

**Edge.** All 29 host labels resolve into a shared 45-address WEDOS pool,
`185.8.236.33`–`185.8.236.77` (within `185.8.236.0/24`, AS208414 WEDOS
Internet a.s.), confirmed both externally via bgp.tools on 2026-09-11 and,
the same day, from inside this monitoring environment: every live response's
`x-anycast-ip` header (e.g. `185.8.236.43`, `.65`, `.63`, `.72`, `.39`, `.36`
observed across portal/auth/country hosts at go-live) falls inside that same
range. The earlier `185.8.236.7`/`.8` two-address reading (seen in runs up to
2026-09-08) was a narrower sample of the same pool, not a different pool. The
`wedos.global` CNAME chain assumed at baseline creation was **not observed**
by bgp.tools — all three sampled hosts (portal/auth/de) returned direct A
records with no CNAME — so `cname_verified` stays `false`; the chain may not
apply to this zone, or may exist at a layer bgp.tools does not surface.

That pool is **an upstream proxy/CDN with active access filtering, not the
origin server** — confirmed by its own response headers
(`x-provider: WEDOS - WE DO Security`, `x-protected-by: WEDOS Global
Protection`) sitting alongside the origin's own `server: srp` header on every
live response.

**Backend separation — settled at go-live.** All 29 host labels serve the
**same shared frontend application**, not per-country backends. Every
sampled country's `/` and `/api/auth/signin` redirect carries an identical
internal Kubernetes callback target, `srp-ui-ddb75f59b-<pod>:8080` — the same
Deployment/ReplicaSet hash (`srp-ui-ddb75f59b`) load-balanced across at least
two pod replicas (`5p25v`, `cmlk7`) observed across at, bg, cz, de, ee, fr,
gr, it, lt, mt, nl, pt, ro, si, sk. Per-country differentiation happens one
layer up, at the identity broker: `auth.cra-srp.enisa.europa.eu` runs a
**single shared Keycloak realm** (`srp`), inside which every country has its
**own registered OAuth client** — `client_id=srp-ar-fe-<cc>`, verified
identical to the host's own ISO code for **all 27** Member State hosts, no
exceptions or cross-wiring found — and every one of the 27 requests
`kc_idp_hint=eu-login`. So: one shared Next.js frontend (`server: srp`), one
shared Keycloak identity broker, per-country separation expressed only as
per-country OAuth client registrations and Host-header routing — not as
separate backend deployments per Member State.

**2026-09-27** — spot-check on `de`/`fr` found the callback's ReplicaSet hash
now `srp-ui-6fd6bcbc49` (was `srp-ui-ddb75f59b`): an ordinary redeployment,
not an incident. Realm, `client_id=srp-ar-fe-<cc>`, and `kc_idp_hint=eu-login`
all unchanged.

> **Verification status.** The zone delegation (Azure DNS, four nameservers)
> and the edge pool were independently confirmed via bgp.tools on 2026-09-11
> (external, non-proxied resolver). This monitoring environment has no
> `dig`/`host` and the Python stdlib cannot query NS or CNAME records, so
> `check.sh` itself only ever confirms A records (informationally) and HTTP
> status. To cross-check independently:
>
> ```
> dig NS cra-srp.enisa.europa.eu +short
> dig CNAME de.cra-srp.enisa.europa.eu +short
> dig A de.cra-srp.enisa.europa.eu +short
> ```

## Member State instances

One host per Member State (EU-27). The CSIRT column is the **authoritative**
operator, taken from ENISA's published [List of CSIRTs Designated as
Coordinators](https://www.enisa.europa.eu/topics/product-security/single-reporting-platform-srp/list-of-csirts-designated-as-coordinators) (page's own "Last updated" stamp: 10/09/2026, re-checked same day; first retrieved 2026-09-07) — the full,
authoritative source, since the hosts themselves only confirm per-country
*routing* pre-login (see "Verification after go-live" below), not CSIRT
branding. `Status` is `verifiziert` where the
official list confirms the value assumed when this baseline was created, and
`korrigiert` where it does not; the superseded assumption is kept in a
footnote. Per-country evidence is in `srp-domains/evidence/<host>.txt`.

| Code | Land | CSIRT designated as coordinator | Host | Status | Belegt am |
|------|------|----------------------------------|------|--------|-----------|
| at | Österreich | CERT.at | `at.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| be | Belgien | CCB / CERT.be | `be.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| bg | Bulgarien | GovCERT.bg[^1] | `bg.cra-srp.enisa.europa.eu` | korrigiert | 2026-09-07 |
| cy | Zypern | CSIRT-CY | `cy.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| cz | Tschechien | NÚKIB (GovCERT.CZ) | `cz.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| de | Deutschland | CERT-Bund (BSI) | `de.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| dk | Dänemark | CFCS (Center for Cybersikkerhed)[^2] | `dk.cra-srp.enisa.europa.eu` | korrigiert | 2026-09-07 |
| ee | Estland | CERT-EE (RIA) | `ee.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| es | Spanien | INCIBE-CERT[^3] | `es.cra-srp.enisa.europa.eu` | korrigiert | 2026-09-07 |
| fi | Finnland | NCSC-FI (Traficom) | `fi.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| fr | Frankreich | CERT-FR (ANSSI) | `fr.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| gr | Griechenland | National Cybersecurity Authority (cyber.gov.gr)[^4] | `gr.cra-srp.enisa.europa.eu` | korrigiert | 2026-09-07 |
| hr | Kroatien | NCSC.HR[^5][^9] | `hr.cra-srp.enisa.europa.eu` | korrigiert | 2026-09-10 |
| hu | Ungarn | NCSC Hungary[^6] | `hu.cra-srp.enisa.europa.eu` | korrigiert | 2026-09-07 |
| ie | Irland | NCSC-IE | `ie.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| it | Italien | CSIRT Italia (ACN) | `it.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| lt | Litauen | NKSC[^7] | `lt.cra-srp.enisa.europa.eu` | korrigiert | 2026-09-07 |
| lu | Luxemburg | CIRCL[^8] | `lu.cra-srp.enisa.europa.eu` | korrigiert | 2026-09-07 |
| lv | Lettland | CERT.LV | `lv.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| mt | Malta | CSIRTMalta (MITA) | `mt.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| nl | Niederlande | NCSC-NL | `nl.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| pl | Polen | CERT.PL (NASK) | `pl.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| pt | Portugal | CERT.PT (CNCS) | `pt.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| ro | Rumänien | DNSC | `ro.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| se | Schweden | CERT-SE (MSB) | `se.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| si | Slowenien | SI-CERT | `si.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |
| sk | Slowakei | SK-CERT (NBÚ) | `sk.cra-srp.enisa.europa.eu` | verifiziert | 2026-09-07 |

The countries that had more than one candidate CSIRT are now resolved from the
official list: **ES** → INCIBE-CERT (CCN-CERT is not the coordinator), **HR** →
CERT.hr (not ZSIS), **LT** → NKSC, **LU** → CIRCL, **DK** → CFCS (not DKCERT).
**CZ** (NÚKIB/GovCERT.CZ) and **IE** (NCSC-IE) confirmed as assumed.

Footnotes — the value assumed on 2026-09-06 and superseded by the official list:

[^1]: was assumed to be *CERT Bulgaria (National CERT)*.
[^2]: was assumed to be *CFCS / DKCERT*.
[^3]: was assumed to be *INCIBE-CERT / CCN-CERT*.
[^4]: was assumed to be *National CSIRT Greece (NCSA)*.
[^5]: was assumed to be *CERT.hr (CARNET) / ZSIS*.
[^6]: was assumed to be *NKI (National Cyber Security Center Hungary)*.
[^7]: was assumed to be *NKSC / CERT-LT*.
[^8]: was assumed to be *CIRCL / GOVCERT.LU*.
[^9]: ENISA's list changed Croatia's coordinator contact link from `cert.hr`
    to `ncsc.hr` on 2026-09-10 (the page's own "Last updated" stamp moved the
    same day). Was `CERT.hr (CARNET)`, confirmed 2026-09-07. The organisation
    behind `ncsc.hr` is read off the domain only, not independently
    confirmed — general web access outside `enisa.europa.eu` is
    egress-blocked in this monitoring environment.

## Current reachability

Measured 2026-09-06 across all 29 hosts:

- **DNS resolves** for every host, all to `185.8.236.7` + `185.8.236.8`.
- **TCP 443 and 80 accept.**
- **The TLS handshake is dropped**, from a non-allowlisted source IP.

So the platform is **provisioned but not released**. No host has ever returned
an HTTP status code; `first_live` is `null` for all 29.

### Why a TLS handshake is not evidence of launch

The monitoring environment routes egress through an intercepting proxy, and
that proxy terminates TCP and TLS *itself*, before knowing whether the upstream
host works. Measured there on 2026-09-06:

- TCP connect succeeds even to `240.0.0.1`, a reserved unroutable address.
- The TLS handshake completes against **all 29 SRP hosts — while the platform
  is dark** — presenting a certificate issued by
  `Anthropic / Egress Gateway SDS Issuing CA (production)`. The same happens
  for `example.com` and `www.enisa.europa.eu`.

A check that treated a completed handshake as go-live would therefore report
all 29 hosts live on its first run and every run after. `check.sh` decides
liveness **only** on an HTTP status code relayed from upstream, and classifies
on curl's exit code:

| curl result | Recorded state | Meaning |
|---|---|---|
| HTTP status returned | `LIVE` | upstream answered — go-live |
| exit 35 / 28 / 7 / 52 | `PROVISIONED` | connected, upstream dropped the handshake |
| DNS: fast negative answer | `NXDOMAIN` | resolver confirmed no such name/record |
| DNS: resolver never answered | `DNS_TIMEOUT` | the check was blind; **not** a statement about the platform |
| exit 56 + `403` | `BLOCKED` | egress policy denied CONNECT — the check was blind; **not** a statement about the platform |

`BLOCKED` and `DNS_TIMEOUT` are deliberately distinct: both mean the monitor
could not see, which must never be recorded as "the SRP is down" or as a
go-live. See the 2026-09-08 delta history entry below for the incident that
made this distinction necessary.

## Test environment

| Host | Address | Notes |
|---|---|---|
| `de.test-cra-srp.enisa.europa.eu` | `195.251.97.115` | German test instance |
| `test-cra-srp.enisa.europa.eu` | `195.251.97.116` | zone apex — **found 2026-09-06**, not previously recorded |

Hosted at GRNET / Greece (ENISA hosting), delegated separately
(`ns*-04.azure-dns.*`), access by IP filter. Not part of the 29 watched
production hosts; recorded so a change here is not mistaken for production.

## Names that do not exist

Verified NXDOMAIN/NODATA on 2026-09-06. Kept as a negative baseline so that one
of them *starting* to resolve is itself a detectable change.

`cra-srp.enisa.europa.eu` (the apex itself) · `srp.enisa.europa.eu` ·
`cra.enisa.europa.eu` · `crasrp.enisa.europa.eu` · `crasrp.eu` · `cra-srp.eu` ·
and under `cra-srp.enisa.europa.eu`: `www.` `app.` `home.` `gateway.` `relay.`
`login.` `report.`

## Verification after go-live

Run 2026-09-11 against the live platform, using **only publicly visible
signals — no login attempts, no form input, no authentication**:

1. **Portal** — `portal.cra-srp.enisa.europa.eu` (HTTP 200, `server: srp`,
   genuine Next.js content, title "SRP Portal - User Selection") is the entry
   point, but it is a **user-type** selector ("I am an Assigned
   Representative" / "I am a CSIRT Representative"), **not** a country/CSIRT
   selector — no country → endpoint mapping is exposed there to cross-check.
   Country selection happens by host label (`<cc>.cra-srp.enisa.europa.eu`)
   directly, matching the naming scheme this baseline already recorded; the
   cross-check against the verified table is therefore done per country host
   (point 3), not from the portal.
2. **SSO** — `auth.cra-srp.enisa.europa.eu` is **Keycloak** (standard
   `/realms/<realm>/.well-known/openid-configuration`,
   `/admin/master/console/` admin path), realm `srp`. It brokers to
   **EU Login**: every country's sign-in redirect carries
   `kc_idp_hint=eu-login`. This confirms the FAQ's stated "EU Login with
   MFA required" at the identity-provider level; MFA itself is not
   independently checkable without authenticating.
3. **Per country** — full CSIRT branding (page title/imprint of the
   post-login dashboard) is not reachable pre-authentication, so this could
   not be cross-checked directly. What is checkable pre-login: each of the
   **27** country hosts' sign-in redirect carries its own OAuth
   `client_id=srp-ar-fe-<cc>`, exactly matching that host's own ISO code with
   no exceptions — i.e. no host is wired to another country's client. No
   divergence from the verified table found at this structural level.
4. **Backend separation** — **settled**, see Infrastructure above: one
   shared frontend deployment (`srp-ui-ddb75f59b`, same K8s Deployment hash
   across every country sampled) and one shared Keycloak realm, with
   per-country identity expressed only as per-country OAuth client
   registrations — not separate backends per Member State.
5. **Go-live scope** (FAQ: only Art. 14/24(x) mandatory reporting at launch,
   not Art. 15 voluntary) — **not independently verifiable** from public,
   pre-authentication signals; the actual reporting forms sit behind login.
6. **Evidence** — the deciding signal per host is stored in
   `srp-domains/evidence/<host>.txt` so every mapping stays checkable.

## Delta history

### 2026-12-04 06:10 UTC (vs. 2026-12-03) — CSIRT list: Spain now links INCIBE-CERT's CRA reporting page

ENISA's list (stamp still "Last updated: 10 September 2026") replaces Spain's two CVE-assignment links with INCIBE-CERT's page for reporting vulnerabilities and incidents under the CRA. Coordinator unchanged: INCIBE-CERT.

**Changed** — `es`: removed `https://www.incibe.es/en/incibe-cert/early-warning/vulnerabilities/cve-assignment-publication` and `.../alerta-temprana/vulnerabilidades/asignacion-publicacion-cve`; added `https://www.incibe.es/en/incibe-cert/about-us/reporting-vulnerabilities-incidents-CRA` and `https://www.incibe.es/incibe-cert/sobre-incibe-cert/notificaciones-vulnerabilidades-incidentes-CRA`. Manifest `csirt_url` / `csirt_verified_on` and the `es` evidence file updated; country table unchanged. `tools/check_csirt_list.py` against the ENISA pages baseline reports the same single delta.
**Unchanged** — 29/29 LIVE (`portal` 401 behind the WEDOS challenge, `auth` 302, 27 countries 307, `server: srp`); the other 26 CSIRT entries match. Architecture check (due on the event): all 27 countries reach realm `srp` at `auth` with `client_id=srp-ar-fe-<cc>` matching their ISO code and land on its `eu-login` broker (the `kc_idp_hint` in effect); `auth` OpenID configuration 200. ReplicaSet hash not visible (as since 2026-11-12). Edge pool and launch scope not re-derived.

### 2026-11-24 21:45 UTC (vs. 2026-11-24 06:14 UTC) — retrying check, 29/29 live

`check.sh` now retries a failed probe twice after a short pause and records a host as down only when all three attempts fail. Its control run found all 29 hosts live, so the record no longer starts the next run in the morning's 28/29 state.

**Fixed** — `be`: PROVISIONED -> LIVE (HTTP 307). No host needed a retry in this run. The reasoning for the retry is in the header of `check.sh` (2026-11-24).
**Unchanged** — 29 hosts in the zone, `portal` 401 behind the WEDOS challenge, `auth` 302, all 27 countries 307.

### 2026-11-24 06:14 UTC (vs. 2026-11-23) — connection resets on random hosts in every run, no host down

Five `check.sh` runs between 06:08 and 06:14 UTC each lost one to four hosts to a connection reset, a different set every run; every one of them answered normally on a direct fetch moments later. The same flapping as on 2026-11-19, now in every run rather than one: no host is down, but the monitor's burst no longer gets a clean 29/29. The run closed at 28/29.

**Changed** — `curl exit 35: Recv failure: Connection reset by peer`, per run: 06:08 `portal`, `bg`, `cz`, `it` (25/29); 06:09 `bg`, `lv` (27/29); 06:11 `at`, `dk`, `fi`, `mt` (25/29); 06:11:42 `portal`, `hu`, `pl` (26/29); 06:14 `be` (28/29). Only `bg` failed twice in a row (06:08 and 06:09); `portal` failed twice, not in a row. All five runs are in `reachability-log.csv`.
**Watch** — the resets also hit the architecture check below, which needed up to five tries per request. `www.enisa.europa.eu` and `example.com` answered 200 throughout. Whether the WEDOS edge is rate-limiting the monitor's egress or the egress proxy drops connections cannot be told from here. If it persists, `check.sh` will need a per-host retry before declaring a state — a script change for review, not for this Routine. The 28/29 on `main` puts the next run in outage mode (section 3b-bis).
**Unchanged** — architecture check (due on the event): all 27 countries request `client_id=srp-ar-fe-<cc>` matching their ISO code, `kc_idp_hint=eu-login`, realm `srp` at `auth`, `server: srp`; `auth` OpenID configuration 200; `portal` still 401 behind the WEDOS challenge. ReplicaSet hash not visible (as since 2026-11-12). ENISA's CSIRT list unchanged, 27 countries (`tools/check_csirt_list.py` exit 0). Edge pool and launch scope not re-derived.

### 2026-11-19 07:10 UTC (vs. 2026-11-18) — `hu` and `ie` dropped out for one run, back a minute later

At 07:09 UTC two country hosts, `hu` and `ie`, failed with a connection reset; three manual fetches in the following minute and a second `check.sh` run at 07:10 UTC found both answering normally. A single-run flap, not an outage: 29/29 LIVE at the close of the run.

**Changed** — 07:09:07 UTC: `hu`, `ie` LIVE -> PROVISIONED (`curl exit 35: Recv failure: Connection reset by peer`); 07:10:00 UTC: both PROVISIONED -> LIVE (HTTP 307, `server: srp`). Both runs are in `reachability-log.csv`.
**Watch** — the same reset hit `at`, `si` and `auth`'s OpenID configuration once each during the architecture check below, and each answered on retry. Whether the resets come from the WEDOS edge (rate limiting a burst of requests) or from this environment's egress proxy cannot be told from here; they did not stick to any host.
**Unchanged** — architecture check (due on the event): all 27 countries request `client_id=srp-ar-fe-<cc>` matching their ISO code, `kc_idp_hint=eu-login`, realm `srp` at `auth`, `server: srp`; edge addresses within `185.8.236.33`–`.77`; `portal` still 401 behind the WEDOS challenge, `auth` 302. ReplicaSet hash not visible in the redirect (as since 2026-11-12). ENISA's CSIRT list unchanged, 27 countries. Launch scope not re-checked.

### 2026-11-12 07:09 UTC (vs. 2026-11-11) — portal now behind a WEDOS bot challenge

`portal` answers HTTP 401 with a WEDOS proof-of-work challenge page (ALTCHA, "Loading…") instead of the SRP application it served with HTTP 200 on every LIVE run so far. A browser presumably solves it unattended; automated clients no longer reach the origin. `check.sh` still counts the host LIVE.

**Changed** — `portal`: 200 -> 401, 5770-byte page with `<script src="/_cap/wedos-pow.min.js">` and challenge URL `/_cap/verify`, headers `x-protected-by: WEDOS Global Protection`, no `server: srp`. Two fetches, same result.
**Watch** — `check.sh` recognises WEDOS's branded *error* page as `EDGE_BLOCKED`, not this challenge page (no `WEDOS.protection` in the body), so today's 29/29 includes one host whose origin was not seen. Fixing the classifier is a script change for review, not for this Routine.
**Watch** — the sign-in redirect now carries the public `redirect_uri` (`https://<cc>.cra-srp.enisa.europa.eu/api/auth/callback/keycloak-srp-ar-fe-<cc>`); the internal `srp-ui-<hash>` callback target is not visible in it, so the ReplicaSet hash could not be checked today. Since when this holds is not recorded.
**Unchanged** — 28 other hosts as before (`auth` 302, 27 countries 307, `server: srp`); all 27 request `client_id=srp-ar-fe-<cc>` matching their ISO code, `kc_idp_hint=eu-login`, realm `srp` at `auth`; edge addresses within `185.8.236.33`–`.77`; ENISA's CSIRT list (now served from a new address under `vulnerability-services/…`, old one 301) unchanged, 27 countries. Launch scope not re-checked.

### 2026-10-18 06:09 UTC (vs. 2026-10-17) — CSIRT list: Spain's incident links removed

ENISA's list ("Last updated 10 September 2026", unchanged stamp) no longer carries Spain's two incident-handling links; only the vulnerability-coordination pages remain.

**Changed** — `es`: `https://www.incibe.es/en/incibe-cert/incidents/incident-handling` and `.../incidentes/respuesta-incidentes` gone; `.../early-warning/vulnerabilities/cve-assignment-publication` (and the Spanish twin) remain. Coordinator stays INCIBE-CERT; manifest `csirt_url` and the `es` evidence file now point at the remaining link. Country table unchanged.
**Unchanged** — 29/29 LIVE (portal 200, auth 302, countries 307); the other 26 entries match; `mt`/`sk` remain `https://`.

### 2026-10-10 08:39 UTC (vs. 2026-10-10 06:02 UTC) — RECOVERY, ALL 29 HOSTS LIVE AGAIN

All 29 hosts answer with HTTP again (`portal` 200, `auth` 302, country hosts 307 to Keycloak), `server: srp`, no WEDOS error page. Outage: last LIVE run 2026-10-09 06:02 UTC, first failing run 2026-10-10 06:02 UTC (first seen 06:12), first LIVE run 08:39 UTC, so about 2.5 h from the first failure seen.

**Changed** — 0/29 -> 29/29 LIVE at 08:39:19 UTC; `blocked=0`, `edge_blocked=0`.
**Changed** — the callback target moved from ReplicaSet `srp-ui-ddb75f59b` to `srp-ui-6fd6bcbc49`: a redeployment, not an incident. Recorded, nothing else of the architecture drifted (`client_id=srp-ar-fe-de`, `kc_idp_hint=eu-login`, shared Keycloak at `auth`; edge pool and AS not re-derived in this run).
**Watch** — ENISA's CSIRT list (still "Last updated 10 September 2026") is unchanged in content; the links for `mt` and `sk` are now `https://` instead of `http://`, same hosts. Country table left as is.
**Unchanged** — scope statement not re-checked in this run; cause of the outage still not published.

### 2026-10-10 06:12 UTC (vs. 2026-10-09) — ALL 29 HOSTS UNREACHABLE

All 29 hosts went from LIVE to PROVISIONED: every request timed out (curl exit 28, 20 s, 0 bytes). Controls from the same environment (`www.enisa.europa.eu`, `example.com`) returned HTTP 200, and a second attempt on `portal` and `de` also timed out.

**Changed** — 29/29 LIVE -> 0/29 LIVE; `blocked=0`, `edge_blocked=0`, DNS resolved 29/29. Platform-wide, not one Member State.
**Watch** — a timeout is not an HTTP answer: cause (origin outage, edge/WEDOS filtering of the monitor's egress, or maintenance) was not established by the run.
**Watch** — *Nachtrag 2026-10-10 07:16 UTC, from a user's browser (screenshot):* `portal` answered with a WEDOS error page, "HTTP 502 — origin server returned invalid response", WEDOS.protection marked OK and the origin marked as failed (node `ac119-Luxembourg`, server `BE-ALB-AL7-GEN / S-ALB-to-AL7-GEN-NP`, Req-ID `c8323f5f-c67c-4897-a408-8303c82c115d`). That points to a failing origin or its upstream, not to edge filtering of the monitor. Only `portal` was seen; whether the other 28 hosts return the same 502 is not known. `check.sh` would class such a page `EDGE_BLOCKED`, which never counts as live. Section 4 drift check and CSIRT list check not run in this entry.

### 2026-09-11 11:36 UTC (vs. 2026-09-11 10:35 UTC) — GO-LIVE

The platform went live. 28 of 29 hosts returned genuine, non-edge-decoy HTTP
responses at 11:24:01 UTC; `es` followed at 11:36:58 UTC once a monitoring-side
DNS blind spot cleared. Unlike the two false alarms earlier today, this held
across a full second independent run and detailed inspection.

**New** — **29/29 LIVE.** `portal` (HTTP 200, `server: srp`, genuine Next.js
"SRP Portal - User Selection" page) and `auth` (HTTP 302, Keycloak realm
`srp`) both answer with real application content, not a WEDOS decoy — no
`x-protected-by`/`WEDOS.protection` branding in any body. All 27 country
hosts answer `HTTP 307` to `/api/auth/signin`.
**New** — **SSO confirmed**: Keycloak brokering to **EU Login**
(`kc_idp_hint=eu-login` on every one of the 27 country redirects), matching
the FAQ's stated requirement. MFA itself not checkable pre-login.
**New** — **Backend separation settled**: one shared frontend deployment
(`srp-ui-ddb75f59b`, identical K8s hash across every country sampled) behind
one shared Keycloak realm; per-country identity is expressed only as
per-country OAuth `client_id=srp-ar-fe-<cc>` registrations, verified correct
for all 27 with no cross-wiring. See Infrastructure above.
**Watch** — the portal exposes a user-type selector, not a country/CSIRT
selector as originally anticipated; full per-country CSIRT branding sits
behind login and could not be cross-checked directly (structural client_id
match only). The FAQ's stated launch-scope restriction (Art. 14/24(x) only,
no Art. 15) is likewise not verifiable without authenticating.
**Editorial** — CSIRT coordinator list re-checked (200 OK), unchanged from
the table above (Malta/Slovakia's earlier http→https link upgrade is the only
prior difference, not a coordinator change). Edge pool re-confirmed as the
45-address WEDOS range from inside this environment too (`x-anycast-ip`
headers on every live response), matching 2026-09-11's external bgp.tools
finding.

### 2026-09-11 10:35 UTC (vs. 2026-09-11 09:41 UTC)

For the first time, two hosts returned a genuine, non-WEDOS-branded HTTP
response — but it did not hold, and 16 others went dark to DNS mid-run.

**New** — `dk` and `fi` answered `HTTP 307` with no `WEDOS.protection`
branding at 10:35:24 UTC; `check.sh` set `first_live` for both, since this is
exactly the response shape the monitor exists to catch. Eleven follow-up
requests to `dk`, `fi`, `portal` and `auth` over the following ~20 minutes
found no repeat: all four reverted to a plain connection timeout
(`PROVISIONED`), with `portal` briefly answering `502` (WEDOS-branded, see
next) in between. A launch that flaps this way within minutes, with no stable
content ever served, does not meet the bar this baseline applied to the
2026-09-11 09:41 finding either — **not treated as a confirmed public
launch**, though `first_live` is left exactly as the script recorded it. This
needs the next run's close attention: today is ENISA's stated go-live date.
**Watch** — `portal`'s WEDOS edge page changed shape: alongside the familiar
`456`/`ip_denied` decoy it also answered `502 "Origin server error"` (still
`WEDOS.protection`-branded, still `EDGE_BLOCKED`) — the diagnostic block this
time names an actual, failing origin rather than an empty one. `ee`, `es`,
`fr` also got a different WEDOS code (`401`) than the rest (`456`). Possible
signs of a rollout in progress behind the edge, not a confirmed one.
**Editorial** — 16 of 29 hosts (`gr` through `sk`) came back `DNS_TIMEOUT`
this run; check was blind for them, prior states left untouched. CSIRT
coordinator list re-checked (200 OK, "Last updated: 10 September 2026",
unmoved) — matches the table above exactly, no changes.
**Unchanged** — Section-4 verification (portal role, SSO identity,
per-country cross-check, backend separation) could not be attempted: none of
the entry points held still long enough for a second look.

### 2026-09-11 09:41 UTC (vs. 2026-09-10 10:23 UTC)

An early run this morning (09:22 UTC) got a real, unforged HTTP response —
genuine Sectigo certificate, no proxy artifact — from 28 of 29 hosts,
momentarily reading as the go-live this monitor exists to catch. It was not.

**Watch** — every one of those 28 responses (HTTP 456) was WEDOS's own
templated error page ("WEDOS.protection – 404 Not Found"), generated entirely
at the edge: its diagnostic block read `Server: - / ip_denied`, an empty
origin field, meaning the request never reached the SRP application. A second
run eight minutes later, and several manual checks in between, mostly got the
old TLS-drop (`PROVISIONED`) for the same hosts, with only `portal`
answering this way consistently — a genuine public launch does not flap
between 28/29 "live" and 0/29 within minutes with no origin content ever
served. Treat this as the edge occasionally answering access-denied requests
with a decoy 404 instead of dropping the connection, not as any change to the
platform's own availability.
**Fixed** — `check.sh` now inspects the headers and body of any HTTP response
before trusting it: WEDOS's own branding (`x-protected-by` header,
`WEDOS.protection` in the body) is classified `EDGE_BLOCKED`, not `LIVE`. It
never sets `first_live` and never counts toward the live tally, but — unlike
`BLOCKED`/`DNS_TIMEOUT` — it is real information, so it does update `state`
and is visible in `status.md`. See `srp-domains/check.sh`'s header and
`srp-domains/README.md` for the full account.
**Unchanged** — reachability under the corrected classification: 0/29 live,
1 `EDGE_BLOCKED` (`portal`), the rest `PROVISIONED`/`DNS_TIMEOUT`. CSIRT
coordinator list re-checked against ENISA's page (200 OK, "Last updated: 10
September 2026" — unmoved since the last check) — matches the table above
exactly, no changes.

### 2026-09-10 10:23 UTC (vs. 2026-09-09 02:04 UTC)

The CSIRT coordinator list check (section 2 of the routine) found a real
change for the first time since 2026-09-07; reachability itself is unchanged.

**Changed** — ENISA's "List of CSIRTs Designated as Coordinators" moved
Croatia's contact link from `cert.hr` to `ncsc.hr` on 2026-09-10 (its own
"Last updated" stamp moved the same day, from 04/09/2026). Recorded in the
table above as `NCSC.HR`, read off the new domain; the organisation itself is
not independently confirmed since this environment can reach
`enisa.europa.eu` but not third-party domains. See footnote 9 and
`srp-domains/evidence/hr.cra-srp.enisa.europa.eu.txt`.
**Editorial** — Malta and Slovakia's listed contact links upgraded scheme
from `http://` to `https://` on the same domain and path; not treated as a
coordinator change.
**Unchanged** — reachability: still 0/29 live, all `PROVISIONED`, this run's
`last_checked` timestamps refreshed. All other 26 Member State entries match
the table above exactly.

### 2026-09-09 02:04 UTC (vs. the DNS_TIMEOUT reading, 2026-09-09 00:22 UTC)

Follow-up to yesterday's `DNS_TIMEOUT` fix: bounding the local resolver calls
stopped the false NXDOMAIN, but `getent`/`socket.getaddrinfo` (the fallback
used since `dig` is absent from this image) kept hanging on every one of the
29 hosts regardless, so two consecutive runs recorded `DNS_TIMEOUT` across the
board and the monitor stayed blind. `curl`, run directly against the same
hosts in the same sessions, resolved and connected to all 29 in about a
second every time.

**Fixed** — `check.sh` no longer lets a hung local lookup skip the probe: it
always attempts the `curl` HTTP fetch that already decides `LIVE`/
`PROVISIONED`/`BLOCKED`, and now also decides `NXDOMAIN` (curl exit 6) from
that same attempt. `DNS_TIMEOUT` still exists as a fallback, but only fires
when curl's own attempt times out too (exit 28) — it is no longer the default
outcome whenever the local resolver hangs. `resolve()`/`getent`/`python3` are
kept only to populate the informational "Resolves to" column.
**Unchanged** — reachability itself: still 0/29 live, all `PROVISIONED`, with
this run's `last_checked` timestamps now genuinely current rather than stale
behind two days of `DNS_TIMEOUT`. CSIRT coordinator list re-checked against
ENISA's page (200 OK, 27 rows) — matches the table above exactly, no changes.

### 2026-09-08 23:54 UTC (vs. the last confirmed reading, 2026-09-08 00:30 UTC)

`check.sh`'s DNS resolver calls had no timeout. When this run's monitoring
environment stopped getting an answer for the zone's real records, that
silently read as NXDOMAIN for all 29 hosts, and the run looked like the
entire production zone had vanished. It had not.

**Fixed** — `resolve()` now bounds every DNS lookup with `timeout` and
reports `DNS_TIMEOUT` distinctly from a genuine negative answer;
`manifest.json` now excludes `BLOCKED`/`DNS_TIMEOUT` from ever overwriting a
host's last confirmed state or counting as a platform change.
**Watch** — with the fix applied, all 29 hosts still read `DNS_TIMEOUT` this
run. A confirmed nonexistent name under the same zone
(`www.cra-srp.enisa.europa.eu`) answers in under a second; the 29 monitored
hosts, which had resolved fine 23 hours earlier, do not answer at all. This
looks like a resolution problem specific to this monitoring environment's
path to the zone's real records, not a platform withdrawal — but it has now
held across two consecutive runs and needs watching.
**Unchanged** — reachability per host: still 0/29 live, all `PROVISIONED`,
same as 2026-09-06. Country → CSIRT mapping: re-checked against ENISA's list
(still dated 04/09/2026), no discrepancies.

### 2026-09-07 — country → CSIRT mapping verified against ENISA's official list

ENISA published a **List of CSIRTs Designated as Coordinators** (page dated
04/09/2026), found by the ENISA SRP FAQ monitor in the same pass that took the
FAQ from 23 to 27 questions. It is the authoritative country → CSIRT mapping
and it settles the table above **without waiting for go-live**, which is what
the original plan had assumed would be necessary.

Of the 27 assumptions recorded on 2026-09-06: **19 confirmed, 8 corrected.**

| Code | Assumed | Actual |
|---|---|---|
| bg | CERT Bulgaria (National CERT) | **GovCERT.bg** |
| dk | CFCS / DKCERT | **CFCS (Center for Cybersikkerhed)** |
| es | INCIBE-CERT / CCN-CERT | **INCIBE-CERT** |
| gr | National CSIRT Greece (NCSA) | **National Cybersecurity Authority (cyber.gov.gr)** |
| hr | CERT.hr (CARNET) / ZSIS | **CERT.hr (CARNET)** |
| hu | NKI (National Cyber Security Center Hungary) | **NCSC Hungary** |
| lt | NKSC / CERT-LT | **NKSC** |
| lu | CIRCL / GOVCERT.LU | **CIRCL** |

Most corrections drop a second candidate that turned out not to be the
coordinator (DK, ES, HR, LT, LU); BG, GR and HU name a different body
altogether. Evidence per country is stored under `srp-domains/evidence/`.

The reachability state is unchanged: still **0/29 live**, all `PROVISIONED`.
The remaining go-live verification steps — portal role, SSO provider, and
whether each country host has its own backend behind the shared anycast edge —
are untouched by this and still need the platform to answer.

### 2026-09-06 — baseline created

All 29 production hosts resolve to the WEDOS edge; none answers HTTP. Zone
delegation, edge chain and the country table recorded from operator input, with
the DNS state verified host by host. Two findings beyond the supplied data:
`test-cra-srp.enisa.europa.eu` (test zone apex) resolves to `195.251.97.116`
and was not previously recorded; and a TLS handshake cannot be used as the
go-live signal in the monitoring environment, so liveness is decided on HTTP.
