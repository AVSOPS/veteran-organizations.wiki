# Data Schema

Every CSV in this repository shares a set of **common columns** (27 fields). Some organization types have additional columns specific to their programs and services.

## Common Columns (All CSVs)

These columns appear in every organization CSV:

| Column | Type | Description |
|--------|------|-------------|
| `title` | text | Full organization name (e.g., "VFW Post 1234 - City Name") |
| `slug` | text | URL-safe identifier (e.g., `vfw-post-1234-fl`) |
| `chapter_type` | text | `hq` (headquarters), `state` (state department), or `local` (post/chapter/branch) |
| `abbreviation` | text | Short org code (e.g., `VFW`, `AL`, `DAV`) |
| `parent_organization` | text | Parent org slug (e.g., `vfw`, `legion`) |
| `organization_family` | text | Top-level org family |
| `war_period` | text | War era slug (see [War Periods](War-Periods)) |
| `war_period_name` | text | Human-readable war era name (e.g., "World War I") |
| `state` | text | 2-letter state code (e.g., `FL`, `CA`, `IN`) |
| `state_slug` | text | State name slug (e.g., `florida`, `california`) |
| `county` | text | County name |
| `county_slug` | text | County name slug |
| `geo_tag` | text | FIPS-based geo tag: `{state}_{fips}` (e.g., `fl_12086`, `in_18097`) |
| `address_line1` | text | Street address |
| `city` | text | City name |
| `postal_code` | text | ZIP code |
| `latitude` | number | GPS latitude (decimal degrees) |
| `longitude` | number | GPS longitude (decimal degrees) |
| `has_location` | boolean | Whether coordinates are verified |
| `phone` | text | Phone number |
| `email` | text | Email address |
| `website` | text | Website URL |
| `facebook` | text | Facebook page URL |
| `instagram` | text | Instagram profile URL |
| `twitter` | text | Twitter/X profile URL |
| `youtube` | text | YouTube channel URL |
| `linkedin` | text | LinkedIn page URL |

## Headquarters (`headquarters.csv`)

Additional columns for national headquarters:

| Column | Type | Description |
|--------|------|-------------|
| `founding_year` | number | Year the organization was founded |
| `mission` | text | Organization mission statement |
| `tagline` | text | Short tagline or motto |
| `donation_url` | text | URL for donations |

## VFW Posts (`vfw/local-posts.csv`)

Additional columns for VFW local posts:

| Column | Type | Description |
|--------|------|-------------|
| `post_number` | number | VFW post number |
| `hall_rental` | boolean | Post hall available for rental |
| `club_room` | boolean | Has a club room / canteen |
| `voice_of_democracy` | boolean | Participates in Voice of Democracy program |
| `boy_scouts` | boolean | Sponsors Boy Scout troop |
| `funeral_honors` | boolean | Provides military funeral honors |
| `patriots_pen` | boolean | Participates in Patriot's Pen essay contest |
| `vfw_riders_group` | boolean | Has a VFW Riders group |

## American Legion Posts (`legion/local-posts.csv`)

Additional columns for American Legion local posts:

| Column | Type | Description |
|--------|------|-------------|
| `post_number` | number | Legion post number |
| `hall_rental` | boolean | Post hall available for rental |
| `legion_riders` | boolean | Has a Legion Riders chapter |
| `sons_of_american_legion` | boolean | Has a Sons of the American Legion squadron |
| `auxiliary` | boolean | Has an American Legion Auxiliary unit |
| `boys_state` | boolean | Participates in Boys State program |
| `baseball` | boolean | Sponsors American Legion Baseball |
| `oratorical_contest` | boolean | Participates in Oratorical Contest |
| `commander` | text | Current post commander name |
| `dues` | text | Annual dues amount |
| `meeting_info` | text | Meeting schedule details |
| `mylegion_url` | text | MyLegion.org profile URL |

## DAV Chapters (`dav/local-chapters.csv`)

Additional columns for DAV chapters:

| Column | Type | Description |
|--------|------|-------------|
| `post_number` | number | DAV chapter number |
| `meeting_time` | text | Regular meeting time |
| `meeting_place` | text | Meeting location |

## FRA Branches (`fra/local-branches.csv`)

Additional columns for FRA branches:

| Column | Type | Description |
|--------|------|-------------|
| `post_number` | number | FRA branch number |
| `meeting_time` | text | Regular meeting time |
| `meeting_place` | text | Meeting location |
| `source_url` | text | Source URL for the data |

## War Periods (`war-periods.csv`)

Reference table for war era categories:

| Column | Type | Description |
|--------|------|-------------|
| `title` | text | War period name |
| `slug` | text | URL-safe identifier |
| `description` | text | Brief description of the war period |
| `dates` | text | Date range |
| `war_icon` | text | Icon identifier |
| `weight` | number | Sort order |
| `organization_count` | number | Number of organizations in this category |

## Data Conventions

- **Empty values**: Empty string `""` for missing text fields
- **Boolean fields**: `true`, `false`, or empty
- **State codes**: 2-letter abbreviations (e.g., `IN`, `CA`, `TX`)
- **geo_tag format**: `{state}_{fips}` (e.g., `in_18097`, `ca_06067`)
- **URLs**: Include protocol (`https://` or `http://`)
- **Sort order**: Rows sorted by state, then post number
