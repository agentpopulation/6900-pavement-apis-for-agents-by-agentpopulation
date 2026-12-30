<p align="center"><img src="assets/banner.svg" width="100%" alt="Pavement: 6,983 API endpoints for AI agents. agentpopulation.com."></p>

# Pavement API endpoints

**6,983 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1,334 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Pavement_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 6,983.

Selection rule: rows whose title contains one of these words: `pavement, paving`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Pavement_API_Endpoints_AgentPopulation_part01.csv.gz` | 6,983 |
| `data/Pavement_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Pavement_API_Services_AgentPopulation.csv` | 1,334 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| slco.org | slco.org | 397 |
| gis.slco.org | gis.slco.org | 397 |
| gis10.slco.org | gis10.slco.org | 397 |
| apps.saltlakecounty.gov | apps.saltlakecounty.gov | 301 |
| gis.horrocks.com | gis.horrocks.com | 247 |
| ArcGIS organization JWrCRn2sKoxC0XsM | services5.arcgis.com | 148 |
| a2maps.a2gov.org | a2maps.a2gov.org | 77 |
| ArcGIS organization ImYoiBnIj5kSaAsi | services3.arcgis.com | 70 |
| cimsapps.horrocks.com | cimsapps.horrocks.com | 57 |
| ArcGIS organization PTh9WC0Sf2WS7AAq | services1.arcgis.com | 50 |

## Examples

- [Other\_Paving\_Projects,\_7-11-15](https://data.providenceri.gov/resource/9z7c-supa.json?$limit=5) · data.providenceri.gov · 2026-12-16
- [30760 - Paving Curb and Fence](https://services5.arcgis.com/JWrCRn2sKoxC0XsM/arcgis/rest/services/30760_Update/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization JWrCRn2sKoxC0XsM · 2026-12-19
- [Decorative Pavement](https://services1.arcgis.com/QjiQKkFtXufcXWpu/arcgis/rest/services/Polygons/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization QjiQKkFtXufcXWpu · 2026-12-20
- [Hosted/SWAAI\_2020 / Pavement Striping - Quantities](https://gisp.itd.idaho.gov/hosting/rest/services/Hosted/SWAAI_2020/FeatureServer/25/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gisp.itd.idaho.gov · 2026-12-24
- [Roads/RoadInventoryLRS / Project\_Pavement](https://gisstg.massdot.state.ma.us/arcgis/rest/services/Roads/RoadInventoryLRS/MapServer/36/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gisstg.massdot.state.ma.us · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 6,912, xml 28, geojson 26, csv 17.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
