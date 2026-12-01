# Test examples

Each folder holds a small CSV (`input.csv`) and the exact report the skill should produce
(`expected_output.md`). Run every example after you edit `SKILL.md`. If the report does not match,
the edit changed behavior.

Examples 01 to 04 use the default CONFIG: catalog Platform, Analytics, Automation and Support Plus,
core product Platform, add-on rules Platform to Analytics and Platform to Automation, minimum of 2
products, separator `;`. The expected files cover the report only. They leave out the closing
sentences and the "What the full version does" section, since those are fixed text or free text.

| Folder | What it tests |
|---|---|
| `01_each_check` | Each check alone and together. An account at exactly 2 products passing C. An add-on without its base (D). A blank products cell shown as `Not checked` |
| `02_formats_and_edges` | Lowercase and padded product names. Repeated products and empty pieces counted once. `Analytic` and `Widgets` not matching. A blank account name. A whitespace-only cell. Two accounts with the same name, in row order. A quoted name with a comma |
| `03_hubspot_headers` | HubSpot preset: `Company name` and `Products Owned` columns |
| `04_salesforce_headers` | Salesforce preset: `Account Name` and `Products Owned` columns, a quoted name with a comma, an unrecognised `Analytic` |
| `05_custom` | Custom columns (`Org`, `Holdings`), separator `\|`, catalog Core, Pro and Mobile. No core products and no minimum, so A and C are skipped. A blank cell showing `B, D` as not checked. An unrecognised `Extra` |
| `sample_data_expected_output.md` | The expected report for `../sample_data.csv` with the default CONFIG |

To run example 05, set `columns` to `account: Org` and `products: Holdings`, set `separator` to `|`,
set `catalog` to Core, Pro and Mobile, leave `core_products` and `min_products` empty, and set the
add-on rules to Core to Pro and Core to Mobile.

To run example 03, set `platform` to `hubspot`. To run example 04, set `platform` to `salesforce`.
