# War Periods

AVSOPS categorizes every veteran service organization by the **war era in which it was founded**. This is stored in the `war_period` column of every CSV.

## The 11 War Periods

| Slug | Name | Dates | Notable Organizations |
|------|------|-------|----------------------|
| `american-revolution` | American Revolution | 1775-1783 | DAR (Daughters of the American Revolution), SAR (Sons of the American Revolution) |
| `war-of-1812` | War of 1812 | 1812-1815 | General Society of the War of 1812 |
| `mexican-american-war` | Mexican-American War | 1846-1848 | Aztec Club of 1847 |
| `civil-war` | Civil War | 1861-1865 | SUV (Sons of Union Veterans), MOLLUS, UDC |
| `spanish-american-war` | Spanish-American War | 1898 | VFW (Veterans of Foreign Wars) |
| `world-war-1` | World War I | 1914-1918 | American Legion, DAV, FRA |
| `world-war-2` | World War II | 1939-1945 | AMVETS, JWV (Jewish War Veterans) |
| `korean-war` | Korean War | 1950-1953 | KWVA (Korean War Veterans Association) |
| `vietnam-war` | Vietnam War | 1955-1975 | VVA (Vietnam Veterans of America) |
| `gulf-war` | Gulf War | 1990-1991 | — |
| `war-on-terror` | War on Terror | 2001-Present | IAVA, WWP (Wounded Warrior Project) |

## How It Works

The `war_period` field appears in every organization record. It tells you when the organization was founded and what conflict it was originally created to serve.

For example:
- The **VFW** was founded after the Spanish-American War (1898), so all VFW posts have `war_period: spanish-american-war`
- The **American Legion** was founded after World War I (1919), so all Legion posts have `war_period: world-war-1`
- **DAR** was founded to honor Revolutionary War patriots, so `war_period: american-revolution`

## Reference Data

The `war-periods.csv` file in the repository root contains the full reference table with descriptions, date ranges, and organization counts for each war period.

## On the AVSOPS Website

On [avsops.com](https://avsops.com), organizations are browsable by war period through the directory. Each war period has its own page showing all organizations founded in that era.
