# Forbes 30 Under 30 North America, 2012–2027

Every honoree on the Forbes 30 Under 30 North America lists: **10,592 honorees, 16 classes**. One row per honoree, each linked to its source. From [ScrapeTable](https://www.scrapetable.com/30u30).

**Latest: [v2026-12-08](https://github.com/scrapetable/forbes-30-under-30/releases/tag/v2026-12-08)** · [Explore on the web](https://www.scrapetable.com/30u30) · [Hugging Face](https://huggingface.co/datasets/scrapetable/forbes-30-under-30) · [Changelog](CHANGELOG.md) · [All ScrapeTable open data](https://github.com/scrapetable/open-data)

## Download

| File | Size |
|---|---:|
| [forbes-30-under-30.parquet](https://github.com/scrapetable/forbes-30-under-30/releases/latest/download/forbes-30-under-30.parquet) | 0.8 MB |
| [forbes-30-under-30.csv](https://github.com/scrapetable/forbes-30-under-30/releases/latest/download/forbes-30-under-30.csv) | 3.9 MB |
| [forbes-30-under-30.json](https://github.com/scrapetable/forbes-30-under-30/releases/latest/download/forbes-30-under-30.json) | 8.3 MB |
| [forbes-30-under-30-all-tables.zip](https://github.com/scrapetable/forbes-30-under-30/releases/latest/download/forbes-30-under-30-all-tables.zip) | 2.7 MB |

```sql
-- DuckDB, straight from GitHub
SELECT class_year, count(*) FROM 'https://github.com/scrapetable/forbes-30-under-30/releases/latest/download/forbes-30-under-30.parquet' GROUP BY 1 ORDER BY 1;
```

```python
import pandas as pd
df = pd.read_csv("https://github.com/scrapetable/forbes-30-under-30/releases/latest/download/forbes-30-under-30.csv")
```

First 25 rows: [samples/forbes-30-under-30.csv](samples/forbes-30-under-30.csv). Row counts and sha256: [manifest.json](manifest.json).


Every honoree on the Forbes 30 Under 30 North America lists, classes 2012 to 2027.
A "class" is named for the year after it is announced (the class of 2027 was announced in late 2026).
A list slot can be a founding team, so there are more honorees (people) than slots.

## Start here

**forbes-30-under-30.csv** (also .json and .parquet) (10592 rows): one row per honoree, everything joined. Open it in Excel or Google Sheets.

| column | what it is |
|---|---|
| id | ScrapeTable person id (joins to person_id in the other tables) |
| name | honoree name as Forbes printed it |
| class_year | Forbes class (list year) |
| category | Forbes category that year (names change over time) |
| company | organization Forbes listed |
| role | role Forbes listed |
| age_at_listing | age Forbes printed for the honoree |
| approx_birth_year | class_year - 1 - age_at_listing (can be off by one) |
| location | city as listed on the Forbes profile, when there is one |
| is_founder | role mentions founder or cofounder |
| team_listing, team_size, team_listing_name | true when the slot was a group (a founding team or a band) |
| schools | schools from cited profile sources, one name per institution, "; " separated |
| dropped_out | a source lists the honoree as a dropout |
| times_listed, years_listed | how many classes this person appears in (same Forbes profile, or same name when there is no profile) |
| website, linkedin, x, instagram, tiktok, youtube, facebook | public links from cited sources |
| forbes_profile_url | the honoree's Forbes profile page, when there is one |
| forbes_list_url | the Forbes list page the honoree appears on |
| overview | short sourced career note, for a few honorees |
| scrapetable_url | the honoree's page on ScrapeTable |

## The relational tables (in forbes-30-under-30-all-tables.zip)

| file | rows | one row per |
|---|---|---|
| people.csv | 10592 | honoree record (person in a class) |
| entries.csv | 8760 | Forbes list slot (can be a team) |
| classes.csv | 16 | class year, with counts and sources |
| memberships.csv | 10592 | person in a list slot |
| organizations.csv | 6500 | company or organization |
| education.csv | 7228 | school or degree, with its source |
| links.csv | 18339 | public link, with its source |
| timeline.csv | 11235 | dated career event, with its source |
| portraits.csv | 42 | openly licensed portrait, with credit and license |
| profile_overviews.csv | 57 | sourced overview paragraph |

Join people.id to person_id. Join memberships.entry_id to entries.id.

## Notes

- Ages, companies and roles are what Forbes printed at the time of listing.
- 2012–2014 allowed repeat honorees, so some people appear more than once.
- Early classes were checked against the original Forbes lists; a few counts differ from the announced class size.
- Schools and organizations keep the source spelling in education.csv; forbes-30-under-30.csv folds degree prefixes and sub-schools into one name.
## License and source

- **The list** (who was named, class, category, company, role, the age printed) is factual information compiled from Forbes' public 30 Under 30 pages. Every row links to the Forbes page it came from (`forbes_list_url`, `forbes_profile_url`).
- **ScrapeTable's own work** (joins, school folding, repeat-honoree matching, overview notes) is CC-BY-4.0: credit "ScrapeTable" with a link to https://www.scrapetable.com/30u30.
- Schools, links and timeline events each keep the URL of the source they came from. Portrait records point to openly licensed photos (Wikimedia Commons) with their credit and license; the photos themselves are not in these files.
- Not affiliated with or endorsed by Forbes. "Forbes" and "30 Under 30" are Forbes' trademarks, used here only to say what the data is about.
