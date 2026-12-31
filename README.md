<p align="center"><img src="assets/banner.svg" width="100%" alt="Transport projects: 18,710 API endpoints for AI agents. agentpopulation.com."></p>

# Transport projects API endpoints

**18,710 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 2,235 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Transport_projects_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 18,710.

Selection rule: rows whose title contains one of these words: `transportation, transport`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Transport_projects_API_Endpoints_AgentPopulation_part01.csv.gz` | 18,710 |
| `data/Transport_projects_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Transport_projects_API_Services_AgentPopulation.csv` | 2,235 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| data.ssb.no | data.ssb.no | 565 |
| ArcGIS organization 7RhKUl41LEYtc4NA | services5.arcgis.com | 381 |
| gis-web.bellevuewa.gov | gis-web.bellevuewa.gov | 353 |
| enterprise.firstmaptest.delaware.gov | enterprise.firstmaptest.delaware.gov | 337 |
| geospatial.nctcog.org | geospatial.nctcog.org | 291 |
| maps2.dcgis.dc.gov | maps2.dcgis.dc.gov | 271 |
| maps.buckinghamshire.gov.uk | maps.buckinghamshire.gov.uk | 263 |
| arcgis.metc.state.mn.us | arcgis.metc.state.mn.us | 242 |
| edinburghcouncilmaps.info | edinburghcouncilmaps.info | 222 |
| enterprise.firstmap.delaware.gov | enterprise.firstmap.delaware.gov | 174 |

## Examples

- [National Public Transport Gazetteer (NPTG)](https://naptan.api.dft.gov.uk/v1/nptg/localities) · naptan.api.dft.gov.uk · 2026-12-16
- [Specific Objective - Transport Indicative Road Route](https://services-eu1.arcgis.com/33tCl0taHHdVAN9O/arcgis/rest/services/AdoptedCDP_LUZ_Bettystown/FeatureServer/6/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Meath County Council (ArcGIS Online) · 2026-12-19
- [transportation/crash\_pa\_rhin / crash\_pa\_rhin](https://arcgis.dvrpc.org/portal/rest/services/transportation/crash_pa_rhin/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · arcgis.dvrpc.org · 2026-12-24
- [CityWide/Transportation / Road Sweeping](https://gis.orangeville.ca/arcgis/rest/services/CityWide/Transportation/MapServer/6/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis.orangeville.ca · 2026-12-24
- [Transportation/SRTS\_Map / County Boundaries](https://gis.njtpa.org/arcgis/rest/services/Transportation/SRTS_Map/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis.njtpa.org · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 17,750, xml 419, geojson 377, csv 163, gtfs 1.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
