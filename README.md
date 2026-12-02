# Yad Vashem Collections - Postman collection

Unofficial collection for the JSON endpoints behind [collections.yadvashem.org](https://collections.yadvashem.org): the Central Database of Shoah Victims' Names, deportation (transport) records and places. No key needed.

## Import
In Postman: **Import > Link** and paste
`https://raw.githubusercontent.com/mikeyeves/Yad-Vashem-Collections-Postman/main/Yad_Vashem_Collections.postman_collection.json`

## How searching works
Search is **two steps in one cookie session**:
1. `POST /api/Search/BuidSpesificResultsQuery?tabName=victim` with a list of conditions, e.g.
   `[{"fieldsNames":["last_name_search_en","maiden_name_search_en"],"valueToSearch":"Einig","searchType":"yvSynonym","useLang":false,"queryOperator":1}]`
   (returns 200, empty body; the query is stored server-side)
2. `POST /api/Search/GetDataResultsQuery?valueToSearch=null&pageNumber=1&pageSize=25&lang=en&cardType=namesCard&tabName=victim` with
   `{"queryOperator":0,"filters":{"filters":[]},"currentTab":{"id":"tab_type","value":"names"},"sorts":[]}`

Postman keeps the cookie, so run step 1, then step 2.

## Requests
| Folder | Request | Tested 2 Dec 2026 |
|---|---|---|
| Names search | Build query (surname; surname + first name); Get results page | yes |
| Name record | Cluster details, Single full details (per source), Summary | yes |
| Deportations | Transport full details, Sources, Resources | details and sources yes |
| Places | Full details, Resources | yes |
| Website | Search and record pages (HTML) | - |

`searchType`: `yvSynonym` (site default, spelling variants), `literal`, `exactly`, `dmSoundex`, `beginsWith`, `fuzzy`. `tabName`: `victim`, `submitter`, `other`.

## Notes
- Undocumented: worked out from the site's own front-end calls in December 2026. It may change without notice.
- `GetFiltersToField` (facets) returned 500 outside the website session; not included.
- Be polite: one request at a time.

Built for family-history research (Genealogy-Vault), December 2026.

## Licence
Collection: CC0. The data belongs to Yad Vashem; follow its terms of use.
