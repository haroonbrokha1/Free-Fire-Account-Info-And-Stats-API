# HL Gaming Official - Free Fire API v2

<div align="center">

<img src="assets/banner.svg" alt="HL Gaming Official Free Fire API v2" width="100%">

### Build Free Fire bots, stats sites and top-up stores without running your own data pipeline

![API](https://img.shields.io/badge/API-v2-2563EB?style=for-the-badge)
![Regions](https://img.shields.io/badge/Regions-15-16A34A?style=for-the-badge)
![Free plan](https://img.shields.io/badge/Free_plan-Available-F97316?style=for-the-badge)
![Updated](https://img.shields.io/badge/Updated-Dec_24_2026-6B7280?style=for-the-badge)

[![Get your API key](https://img.shields.io/badge/GET_YOUR_API_KEY-F97316?style=for-the-badge)](https://www.hlgamingofficial.com/page/api)
[![Try it live](https://img.shields.io/badge/TRY_IT_LIVE-2563EB?style=for-the-badge)](https://www.hlgamingofficial.com/page/sandbox-api-playground)
[![See plans](https://img.shields.io/badge/SEE_PLANS-111827?style=for-the-badge)](https://www.hlgamingofficial.com/page/api-pricing)

[Quick start](#quick-start) &nbsp;|&nbsp; [APIs](#api-catalog) &nbsp;|&nbsp; [Schemas](#api-reference-and-schemas) &nbsp;|&nbsp; [Bot example](#build-a-discord-command) &nbsp;|&nbsp; [Support](#support-and-license)

</div>

---

## Why developers choose it

<table>
<tr>
<td width="333" valign="top"><h3>One key</h3>Six APIs with the same authentication and predictable JSON. No game login and no sessions to maintain.</td>
<td width="333" valign="top"><h3>Clear errors</h3>Stable error codes and a <code>retryable</code> flag, so your app knows what to do next.</td>
<td width="333" valign="top"><h3>Start free</h3>Account info, cosmetics icons, validation and ban checks work on the Free plan for hobby projects.</td>
</tr>
</table>

Serving developers in production since January 2025.

## What you can build

You probably already have an idea in mind. Follow the path that matches it, and you will know which APIs to call.

```mermaid
flowchart TD
    Q{"What are you building?"} --> A["Player bot"]
    Q --> B["Top-up store"]
    Q --> C["Tournament"]
    Q --> D["Stats site"]
    A --> A1["Account Info + Cosmetics"]
    B --> B1["Validation + Cosmetics"]
    C --> C1["Validation + Ban Check"]
    D --> D1["Player Stats + Account Info"]
```

<table width="100%">
<thead>
<tr>
<th width="526" align="left">Your idea</th>
<th width="368" align="left">APIs to combine</th>
<th width="105" align="left">Start on</th>
</tr>
</thead>
<tbody>
<tr><td>Discord or Telegram player bot</td><td>Account Info + Cosmetics</td><td>Free</td></tr>
<tr><td>Top-up checkout that confirms the player</td><td>Validation + Cosmetics</td><td>Free</td></tr>
<tr><td>Tournament registration screening</td><td>Validation + Ban Check</td><td>Free</td></tr>
<tr><td>Stats dashboard or leaderboard</td><td>Player Stats + Account Info</td><td>Student</td></tr>
<tr><td>Community rewards panel</td><td>Validation + Likes Generator</td><td>Student</td></tr>
</tbody>
</table>

---

## Contents

- [API catalog](#api-catalog)
- [Quick start](#quick-start)
- [Discord command example](#build-a-discord-command)
- [Authentication](#authentication)
- [Supported regions](#supported-regions)
- [API reference and schemas](#api-reference-and-schemas)
- [Usage and errors](#usage-and-errors)
- [Migrating from the previous API](#migrating-from-the-previous-api)
- [Best practices](#best-practices)
- [Support and license](#support-and-license)

---

## API catalog

<table width="100%">
<thead>
<tr>
<th width="158" align="left">API</th>
<th width="375" align="left">What you get</th>
<th width="75" align="left">Methods</th>
<th width="242" align="left">Minimum plan</th>
<th width="150" align="left">Full documentation</th>
</tr>
</thead>
<tbody>
<tr><td>Account Information</td><td>Public profile, clan, pet, optional stats and heroic seasons</td><td>GET, POST</td><td>Free (<code>stats=true</code>: Student)</td><td><a href="https://www.hlgamingofficial.com/page/free-fire-api-data-documentation">Open docs</a></td></tr>
<tr><td>Player Stats</td><td>BR and CS, ranked and career statistics</td><td>GET, POST</td><td>Student</td><td><a href="https://www.hlgamingofficial.com/page/free-fire-player-stats-api">Open docs</a></td></tr>
<tr><td>Account Cosmetics</td><td>Ready-to-display image URLs, banner and outfit card</td><td>POST</td><td>Free (full showcase: Student)</td><td><a href="https://www.hlgamingofficial.com/page/hl-gaming-official-free-fire-outfits">Open docs</a></td></tr>
<tr><td>Account Validation</td><td>Whether a UID exists, with basic details</td><td>GET, POST</td><td>Free</td><td><a href="https://www.hlgamingofficial.com/page/free-fire-account-uid-validation-api">Open docs</a></td></tr>
<tr><td>Ban Check</td><td>Live full lockdown ban status</td><td>GET, POST</td><td>Free</td><td><a href="https://www.hlgamingofficial.com/page/free-fire-account-ban-check-api">Open docs</a></td></tr>
<tr><td>Likes Generator</td><td>Like delivery with a countable result</td><td>GET, POST</td><td>Student</td><td><a href="https://www.hlgamingofficial.com/page/free-fire-likes-generator-api">Open docs</a></td></tr>
</tbody>
</table>

The Free plan is intended for hobby and non-production use.

```mermaid
flowchart LR
    A[Your app or bot] --> B[Your backend]
    B -->|X-API-KEY| C[apis.hlgamingofficial.com]
    C --> D[Account Info]
    C --> E[Player Stats]
    C --> F[Cosmetics]
    C --> G[Validation]
    C --> H[Ban Check]
    C --> I[Likes]
```

---

## Quick start

Give it about two minutes. You will create a key, send one request and see a real player come back.

1. Create an account in the [developer console](https://www.hlgamingofficial.com/page/api).
2. Click **Register as a dev**, then **Generate API key**. The key is shown only once.
3. Send your first request.

Here is what happens behind that single call:

```mermaid
sequenceDiagram
    participant U as Your user
    participant S as Your backend
    participant H as HL Gaming API
    U->>S: Enters UID and region
    S->>H: Request with X-API-KEY
    H->>H: Check key, plan and quota
    H->>H: Validate and look up
    H-->>S: JSON data, usage, request_id
    S-->>U: Player card
```

```bash
curl "https://apis.hlgamingofficial.com/apis/games/modules/freefire/accounts/information/accountInfo?uid=9351564274&region=PK" \
  -H "X-API-KEY: YOUR_API_KEY"
```

**Node.js**

```javascript
const url = new URL('https://apis.hlgamingofficial.com/apis/games/modules/freefire/accounts/information/accountInfo')
url.searchParams.set('uid', '9351564274')
url.searchParams.set('region', 'PK')

const response = await fetch(url, {
  headers: { 'X-API-KEY': process.env.HL_API_KEY }
})
const result = await response.json()

if (!response.ok) throw new Error(result.error.code)
console.log(result.data.basicInfo.nickname)
```

**Python**

```python
import os
import requests

response = requests.get(
    "https://apis.hlgamingofficial.com/apis/games/modules/freefire/accounts/information/accountInfo",
    params={"uid": "9351564274", "region": "PK"},
    headers={"X-API-KEY": os.environ["HL_API_KEY"]},
    timeout=15,
)
result = response.json()
response.raise_for_status()
print(result["data"]["basicInfo"]["nickname"])
```

---

## Build a Discord command

A player lookup for `discord.js`. Register a `player` command with `uid` and `region` string options, then handle it:

```javascript
const BASE = 'https://apis.hlgamingofficial.com/apis/games/modules/freefire/accounts'

client.on('interactionCreate', async (i) => {
  if (!i.isChatInputCommand() || i.commandName !== 'player') return
  await i.deferReply()

  try {
    const res = await fetch(`${BASE}/information/accountInfo`, {
      method: 'POST',
      headers: { 'X-API-KEY': process.env.HL_API_KEY, 'Content-Type': 'application/json' },
      body: JSON.stringify({ uid: i.options.getString('uid'), region: i.options.getString('region') })
    })
    const body = await res.json()
    if (!res.ok) return await i.editReply(`Lookup failed: ${body.error?.code}`)

    const p = body.data.basicInfo
    await i.editReply(`**${p.nickname}** | Level ${p.level} | ${p.liked} likes | ${p.region}`)
  } catch {
    await i.editReply('The service could not be reached. Please try again.')
  }
})
```

---

## Authentication

Send your key in the `X-API-KEY` header. It works for every API above.

```http
X-API-KEY: YOUR_API_KEY
```

> [!IMPORTANT]
> **Keep the key on your server.** Never place it in browser code, mobile apps or public repositories.

- Restrict a key by IP address or User-Agent (up to 20 entries).
- Pause, resume or regenerate it from the [dashboard](https://www.hlgamingofficial.com/page/api).
- Regenerating revokes the old key immediately.

---

## Supported regions

<table width="100%">
<thead>
<tr>
<th width="138" align="left">Code</th>
<th width="190" align="left">Region</th>
<th width="138" align="left">Code</th>
<th width="172" align="left">Region</th>
<th width="138" align="left">Code</th>
<th width="224" align="left">Region</th>
</tr>
</thead>
<tbody>
<tr><td><code>ME</code></td><td>Middle East</td><td><code>BD</code></td><td>Bangladesh</td><td><code>NA</code></td><td>North America</td></tr>
<tr><td><code>IND</code></td><td>India</td><td><code>PK</code></td><td>Pakistan</td><td><code>SAC</code></td><td>South America</td></tr>
<tr><td><code>ID</code></td><td>Indonesia</td><td><code>TW</code></td><td>Taiwan</td><td><code>BR</code></td><td>Brazil</td></tr>
<tr><td><code>VN</code></td><td>Vietnam</td><td><code>EUROPE</code></td><td>Europe</td><td><code>SG</code></td><td>Singapore</td></tr>
<tr><td><code>TH</code></td><td>Thailand</td><td><code>CIS</code></td><td>CIS</td><td><code>US</code></td><td>United States</td></tr>
</tbody>
</table>

---

## API reference and schemas

All paths are relative to:

```
https://apis.hlgamingofficial.com/apis/games/modules/freefire
```

`GET` reads the query string. `POST` reads a JSON body (`Content-Type: application/json`). Send `uid` as a string. The examples below are shortened; each documentation link has the complete schema.

### 1. Account Information

Start here if you want to show who a player is. One call gives you their name, level, ranks, outfit, pet and clan, and you can ask for lifetime stats when you need them.

`GET | POST` `/accounts/information/accountInfo`

<table width="100%">
<thead>
<tr>
<th width="198" align="left">Parameter</th>
<th width="93" align="left">Required</th>
<th width="186" align="left">Default</th>
<th width="523" align="left">Description</th>
</tr>
</thead>
<tbody>
<tr><td><code>uid</code></td><td>Yes</td><td>-</td><td>1 to 32 digits</td></tr>
<tr><td><code>region</code></td><td>Yes</td><td>-</td><td>Region code</td></tr>
<tr><td><code>stats</code></td><td>No</td><td><code>false</code></td><td>Adds solo, duo and squad statistics (Student or higher)</td></tr>
<tr><td><code>heroicInfo</code></td><td>No</td><td><code>false</code></td><td>Adds heroic season history</td></tr>
<tr><td><code>matchmode</code></td><td>No</td><td><code>0</code></td><td>Match mode</td></tr>
<tr><td><code>cache</code> / <code>force</code></td><td>No</td><td><code>true</code> / <code>false</code></td><td>Freshness control</td></tr>
</tbody>
</table>

<details>
<summary><strong>Response schema</strong></summary>

```json
{
  "call_id": "call_example",
  "data": {
    "basicInfo": {
      "accountId": "9351564274",
      "nickname": "Player",
      "level": 55,
      "exp": 512805,
      "liked": 20064,
      "region": "PK",
      "rank": 301,
      "csRank": 301,
      "createAt": "1715887148",
      "lastLoginAt": "1790498322",
      "releaseVersion": "OB55"
    },
    "profileInfo": { "clothes": [204045008], "equipedSkills": [16, 5606] },
    "socialInfo": { "language": "Language_EN", "signature": "..." },
    "petInfo": { "id": 1300000101, "level": 4 },
    "clanBasicInfo": {},
    "captainBasicInfo": {},
    "creditScoreInfo": { "creditScore": 100 },
    "diamondCostRes": { "diamondCost": 390 },
    "playerStats": "only with stats=true",
    "heroicInfo": "only with heroicInfo=true"
  },
  "meta": { "uid": "9351564274", "region": "PK", "cached": false },
  "request_id": "req_example",
  "usage": { "usedToday": 3, "dailyLimit": 166, "remainingToday": 163 }
}
```

</details>

**[Full Account Information documentation](https://www.hlgamingofficial.com/page/free-fire-api-data-documentation)**

### 2. Player Stats

A profile tells you who someone is. These numbers tell you how they actually play, with averages and rates already worked out for you.

```mermaid
flowchart LR
    P["playerStats"] --> BR["mode: br"]
    P --> CS["mode: cs"]
    BR --> B1["br-ranked"]
    BR --> B2["br-career"]
    BR --> B3["battle-royal"]
    CS --> C1["cs-ranked"]
    CS --> C2["cs-career"]
    CS --> C3["clash-squad"]
```

`GET | POST` `/accounts/stats/playerStats`

<table width="100%">
<thead>
<tr>
<th width="181" align="left">Parameter</th>
<th width="277" align="left">Required</th>
<th width="542" align="left">Description</th>
</tr>
</thead>
<tbody>
<tr><td><code>uid</code>, <code>region</code></td><td>Yes</td><td>Target account</td></tr>
<tr><td><code>mode</code></td><td>Yes, unless <code>megaStats</code></td><td><code>br</code> or <code>cs</code></td></tr>
<tr><td><code>include</code></td><td>No</td><td>BR: <code>br-ranked</code>, <code>br-career</code>, <code>battle-royal</code>. CS: <code>cs-ranked</code>, <code>cs-career</code>, <code>clash-squad</code></td></tr>
<tr><td><code>megaStats</code></td><td>No</td><td>All six categories in one response</td></tr>
<tr><td><code>force</code></td><td>No</td><td>Bypass cached results</td></tr>
</tbody>
</table>

```bash
curl "https://apis.hlgamingofficial.com/apis/games/modules/freefire/accounts/stats/playerStats?uid=393866425&region=PK&mode=cs&include=cs-career" \
  -H "X-API-KEY: YOUR_API_KEY"
```

<details>
<summary><strong>Response schema</strong></summary>

```json
{
  "data": {
    "uid": "393866425",
    "region": "PK",
    "mode": "cs",
    "includes": ["cs-career"],
    "status": "success",
    "stats": {
      "cs-career": {
        "accountId": "393866425",
        "gamesPlayed": 10384,
        "kills": 52570,
        "wins": 6028,
        "breakdown": { "damage": 26406443, "deaths": 38153, "headShotKills": 20950 },
        "summary": { "killDeathRatio": 1.38, "winRate": 58.05, "headshotRate": 39.85 }
      }
    }
  }
}
```

Battle Royale categories are split into `solo`, `duo` and `squad` blocks. Rates are already percentages.

</details>

**[Full Player Stats documentation](https://www.hlgamingofficial.com/page/free-fire-player-stats-api)**

### 3. Account Cosmetics

Item IDs are not much to look at. This API turns them into pictures you can drop straight into a web page or a Discord embed.

`POST` `/accounts/information/accountMedia`

<table width="100%">
<thead>
<tr>
<th width="197" align="left">Parameter</th>
<th width="105" align="left">Required</th>
<th width="105" align="left">Default</th>
<th width="592" align="left">Description</th>
</tr>
</thead>
<tbody>
<tr><td><code>uid</code>, <code>region</code></td><td>Yes</td><td>-</td><td>Target account</td></tr>
<tr><td><code>fullShowcase</code></td><td>No</td><td><code>true</code></td><td>Adds full banner and outfit card (Student or higher)</td></tr>
<tr><td><code>mediaSections</code></td><td>No</td><td>All</td><td>Return only selected images</td></tr>
</tbody>
</table>

> [!TIP]
> **Free plan:** always send `"fullShowcase": false`.

```bash
curl -X POST "https://apis.hlgamingofficial.com/apis/games/modules/freefire/accounts/information/accountMedia" \
  -H "X-API-KEY: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"uid":"9351564274","region":"PK","fullShowcase":false}'
```

<details>
<summary><strong>Response schema</strong></summary>

```json
{
  "data": {
    "basicInfo": { "nickname": "Player", "level": 69 },
    "media": {
      "basicInfo": {
        "avatarId": { "id": 902000154, "type": "item", "url": "https://..." },
        "pinId": null,
        "weaponSkinShows": [{ "id": 907103421, "index": 0, "url": "https://..." }]
      },
      "profileInfo": { "clothes": [{ "id": 203033057, "index": 0, "url": "https://..." }] },
      "petInfo": { "id": { "id": 1300000071, "url": "https://..." } },
      "captainBasicInfo": {},
      "fullBanner": { "type": "banner", "url": "https://...", "expiresInSeconds": 300 },
      "fullOutfits": { "type": "outfits", "url": "https://...", "expiresInSeconds": 300 }
    }
  }
}
```

Image links need no API key and use no quota. Banner and outfit card links expire, so use or download them promptly.

</details>

**[Full Account Cosmetics documentation](https://www.hlgamingofficial.com/page/hl-gaming-official-free-fire-outfits)**

### 4. Account Validation

A single wrong digit can send a top-up to a stranger. Show your customer the nickname first and let them say, yes, that is me.

```mermaid
flowchart TD
    A["Customer enters UID and region"] --> B["Your server validates"]
    B --> C{"Result"}
    C -->|"exists: true"| D["Show nickname and level"]
    C -->|"exists: false"| E["Ask to check UID and region"]
    C -->|"error"| F["Ask to try again shortly"]
    D --> G["Customer confirms, then pays"]
```

`GET | POST` `/accounts/validation/accountValidation`

Parameters: `uid` (4 to 15 digits), `region`, and optional `force`.

```bash
curl "https://apis.hlgamingofficial.com/apis/games/modules/freefire/accounts/validation/accountValidation?uid=9351564274&region=PK" \
  -H "X-API-KEY: YOUR_API_KEY"
```

<details>
<summary><strong>Response schema</strong></summary>

```json
{
  "data": {
    "exists": true,
    "cached": false,
    "status": "success",
    "uid": "9351564274",
    "region": "PK",
    "metadata": { "nickname": "Player", "level": 55, "likes": 20085 }
  }
}
```

A missing account returns HTTP 200 with `exists: false` and `metadata: null`. An `error` object means the check did not run.

</details>

**[Full Account Validation documentation](https://www.hlgamingofficial.com/page/free-fire-account-uid-validation-api)**

### 5. Ban Check

Run this before you let someone into a bracket or a clan. Remember that a failed check is not a clean result, so hold the decision and try again.

`GET | POST` `/accounts/moderation/bannedAccountCheck`

Parameters: `uid`, `region`, and optional `playerInfo` (default `true`), `cache`, `force`.

```bash
curl "https://apis.hlgamingofficial.com/apis/games/modules/freefire/accounts/moderation/bannedAccountCheck?uid=9351564274&region=PK" \
  -H "X-API-KEY: YOUR_API_KEY"
```

<details>
<summary><strong>Response schema</strong></summary>

```json
{
  "data": {
    "isBanned": false,
    "banType": "none",
    "banPeriod": 0,
    "msg": "This player is currently not banned.",
    "status": "success",
    "verified": true,
    "source": "HL Gaming Official",
    "playerInfo": { "uid": "12345678", "nickname": "ExamplePlayer", "level": 69 }
  }
}
```

</details>

> Reports full lockdown bans only. Temporary bans and blacklist status are not covered.

**[Full Ban Check documentation](https://www.hlgamingofficial.com/page/free-fire-account-ban-check-api)**

### 6. Likes Generator

Send likes and get a receipt back: what was delivered, the old total and the new one. Read the counters before you tell your user it worked.

```mermaid
flowchart TD
    A["HTTP 200 response"] --> B{"earned_total_likes above 0?"}
    B -->|Yes| C["Show old and new totals"]
    B -->|No| D{"already_claimed above 0?"}
    D -->|Yes| E["Come back after 24 hours"]
    D -->|No| F["Check limit_hit and failed"]
```

`GET | POST` `/engagement/likes/likesGenerator`

<table width="100%">
<thead>
<tr>
<th width="234" align="left">Parameter</th>
<th width="125" align="left">Required</th>
<th width="125" align="left">Default</th>
<th width="516" align="left">Description</th>
</tr>
</thead>
<tbody>
<tr><td><code>uid</code>, <code>region</code></td><td>Yes</td><td>-</td><td>One target account per request</td></tr>
<tr><td><code>count</code></td><td>No</td><td><code>10</code></td><td>1 to 100</td></tr>
<tr><td><code>cursor</code></td><td>No</td><td>-</td><td>Continuation for counts 21 to 100</td></tr>
</tbody>
</table>

<table width="100%">
<thead>
<tr>
<th width="429" align="left">Count</th>
<th width="571" align="left">Minimum plan</th>
</tr>
</thead>
<tbody>
<tr><td>1 to 10</td><td>Student</td></tr>
<tr><td>11 to 20</td><td>Essential</td></tr>
<tr><td>21 to 50</td><td>Basic</td></tr>
<tr><td>51 to 100</td><td>Growth</td></tr>
</tbody>
</table>

> [!WARNING]
> **Current limit:** a maximum of 20 likes is served per request because of game limitations. An account can receive likes once every 24 hours.

```bash
curl "https://apis.hlgamingofficial.com/apis/games/modules/freefire/engagement/likes/likesGenerator?uid=464598307&region=PK&count=10" \
  -H "X-API-KEY: YOUR_API_KEY"
```

<details>
<summary><strong>Response schema</strong></summary>

```json
{
  "call_id": "call_example",
  "data": {
    "status": "completed",
    "requested": 10,
    "attempted": 10,
    "success": 10,
    "failed": 0,
    "limit_hit": 0,
    "already_claimed": 0,
    "earned_total_likes": 10,
    "target": { "uid": "464598307", "old_likes": 120, "new_likes": 130 },
    "request_id": "req_example",
    "usage": { "usedToday": 4, "dailyLimit": 166 }
  }
}
```

HTTP 200 means the request was processed. Check `earned_total_likes` to confirm delivery.

</details>

**[Full Likes Generator documentation](https://www.hlgamingofficial.com/page/free-fire-likes-generator-api)**

---

## Usage and errors

Things go wrong sometimes. When they do, this is the whole decision your code has to make.

```mermaid
flowchart LR
    A["Response"] --> B{"Success?"}
    B -->|Yes| C["Use data"]
    B -->|No| D{"error.retryable?"}
    D -->|Yes| E["Wait, then retry with a limit"]
    D -->|No| F["Fix request, key or plan"]
```

Responses report daily and monthly quota in `usage`. For Likes, `usage` and `request_id` are inside `data` on success.

```json
{
  "success": false,
  "error": {
    "code": "ERR_GLOBAL_API_027",
    "title": "Operation not available on your plan",
    "status": 403,
    "retryable": false
  },
  "request_id": "req_example",
  "timestamp": "2026-12-09T04:10:12.481Z"
}
```

<table width="100%">
<thead>
<tr>
<th width="148" align="left">Status</th>
<th width="386" align="left">Meaning</th>
<th width="466" align="left">Action</th>
</tr>
</thead>
<tbody>
<tr><td>400</td><td>Invalid request values</td><td>Fix the request</td></tr>
<tr><td>401</td><td>Key missing or not verified</td><td>Check your key</td></tr>
<tr><td>403</td><td>Plan or key not allowed</td><td>Check plan and key status</td></tr>
<tr><td>404</td><td>Unknown route or account not found</td><td>Check path, UID and region</td></tr>
<tr><td>429</td><td>Quota reached</td><td>Wait for reset or upgrade</td></tr>
<tr><td>500, 502, 503</td><td>Server or service problem</td><td>Retry only if <code>error.retryable</code> is <code>true</code></td></tr>
</tbody>
</table>

Each API has its own endpoint error codes, listed in its documentation.

---

## Migrating from the previous API

Already using the old endpoint? Most of the work is renaming. This map shows where everything moved.

<table width="100%">
<thead>
<tr>
<th width="195" align="left">Item</th>
<th width="416" align="left">Previous</th>
<th width="390" align="left">v2</th>
</tr>
</thead>
<tbody>
<tr><td>Host</td><td><code>proapis.hlgamingofficial.com</code></td><td><code>apis.hlgamingofficial.com</code></td></tr>
<tr><td>Authentication</td><td><code>useruid</code> and <code>api</code> in the query</td><td><code>X-API-KEY</code> header</td></tr>
<tr><td>Parameters</td><td><code>PlayerUid</code>, <code>sectionName</code></td><td><code>uid</code>; one path per API</td></tr>
<tr><td>Profile</td><td><code>result.AccountInfo</code></td><td><code>data.basicInfo</code></td></tr>
<tr><td>Name, likes</td><td><code>AccountName</code>, <code>AccountLikes</code></td><td><code>nickname</code>, <code>liked</code></td></tr>
<tr><td>Guild</td><td><code>GuildInfo</code></td><td><code>clanBasicInfo</code></td></tr>
<tr><td>Outfit</td><td><code>EquippedOutfit</code></td><td><code>profileInfo.clothes</code></td></tr>
<tr><td>Stats keys</td><td><code>detailedstats</code>, <code>gamesplayed</code></td><td><code>detailedStats</code>, <code>gamesPlayed</code></td></tr>
<tr><td>Validation</td><td><code>result.valid</code></td><td><code>data.exists</code></td></tr>
<tr><td>Likes delivered</td><td><code>LikesGivenByAPI</code></td><td><code>data.earned_total_likes</code></td></tr>
</tbody>
</table>

---

## Best practices

- Call the API from your backend and store the key in an environment variable.
- Validate `uid` and `region` before spending a request.
- Handle empty objects, empty strings and `null` values.
- Retry only when `error.retryable` is `true`, with backoff and a retry cap.
- Log `request_id` and `call_id` for support.
- Use UTF-8 for nicknames and signatures.

---

## Support and license

<table width="100%">
<thead>
<tr>
<th width="429" align="left">Channel</th>
<th width="571" align="left">Link</th>
</tr>
</thead>
<tbody>
<tr><td>Contact page (preferred)</td><td><a href="https://www.hlgamingofficial.com/page/contact-us">Open a ticket</a></td></tr>
<tr><td>Developer help</td><td><a href="mailto:developers@hlgamingofficial.com">developers@hlgamingofficial.com</a></td></tr>
<tr><td>General support</td><td><a href="mailto:support@hlgamingofficial.com">support@hlgamingofficial.com</a></td></tr>
<tr><td>Bug bounty</td><td><a href="https://www.hlgamingofficial.com/page/bug-bounty-center">Bug bounty center</a></td></tr>
</tbody>
</table>

Never include your API key in a support message.

**License:** This API and its related assets are developed and maintained by HL Gaming Official. All rights are reserved under the HL Gaming Official License Agreement. Unauthorized use, modification, resale or redistribution of the API or its source code is prohibited. Developers may use this API for personal, non-commercial or approved commercial projects after obtaining written authorization. For licensing, contact [support@hlgamingofficial.com](mailto:support@hlgamingofficial.com).

---

## Technology

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-269539?style=flat-square&logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

<div align="center">

## Ready to build?

[![Get your API key](https://img.shields.io/badge/GET_YOUR_API_KEY-F97316?style=for-the-badge)](https://www.hlgamingofficial.com/page/api)

**Developed and maintained by HL Gaming Official**

</div>
