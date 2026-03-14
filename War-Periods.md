# War Periods

AVSOPS categorizes every veteran service organization by the **war era in which it was founded**. This is stored in the `war_period` column of every CSV.

## The 11 War Periods

<table>
<tr>
<td align="center" width="120"><img src="https://avsops.com/images/wars/icons_wars/AVSOPS-american-revolution-icon_512x512.png" width="80"><br><strong>American Revolution</strong><br><code>american-revolution</code><br>1775-1783</td>
<td align="center" width="120"><img src="https://avsops.com/images/wars/icons_wars/AVSOPS-war-of-1812-icon_512x512.png" width="80"><br><strong>War of 1812</strong><br><code>war-of-1812</code><br>1812-1815</td>
<td align="center" width="120"><img src="https://avsops.com/images/wars/icons_wars/AVSOPS-mexican-american-war-icon_512x512.png" width="80"><br><strong>Mexican-American War</strong><br><code>mexican-american-war</code><br>1846-1848</td>
<td align="center" width="120"><img src="https://avsops.com/images/wars/icons_wars/AVSOPS-civil-war-icon_512x512.png" width="80"><br><strong>Civil War</strong><br><code>civil-war</code><br>1861-1865</td>
</tr>
<tr>
<td align="center"><img src="https://avsops.com/images/wars/icons_wars/AVSOPS-spanish-american-war-icon_512x512.png" width="80"><br><strong>Spanish-American War</strong><br><code>spanish-american-war</code><br>1898</td>
<td align="center"><img src="https://avsops.com/images/wars/icons_wars/AVSOPS-world-war-1-icon_512x512.png" width="80"><br><strong>World War I</strong><br><code>world-war-1</code><br>1914-1918</td>
<td align="center"><img src="https://avsops.com/images/wars/icons_wars/AVSOPS-world-war-2-icon_512x512.png" width="80"><br><strong>World War II</strong><br><code>world-war-2</code><br>1939-1945</td>
<td align="center"><img src="https://avsops.com/images/wars/icons_wars/AVSOPS-korean-war-icon_512x512.png" width="80"><br><strong>Korean War</strong><br><code>korean-war</code><br>1950-1953</td>
</tr>
<tr>
<td align="center"><img src="https://avsops.com/images/wars/icons_wars/AVSOPS-vietnam-war-icon_512x512.png" width="80"><br><strong>Vietnam War</strong><br><code>vietnam-war</code><br>1955-1975</td>
<td align="center"><img src="https://avsops.com/images/wars/icons_wars/AVSOPS-gulf-war-icon_512x512.png" width="80"><br><strong>Gulf War</strong><br><code>gulf-war</code><br>1990-1991</td>
<td align="center"><img src="https://avsops.com/images/wars/icons_wars/AVSOPS-war-on-terror-icon_512x512.png" width="80"><br><strong>War on Terror</strong><br><code>war-on-terror</code><br>2001-Present</td>
<td></td>
</tr>
</table>

## Notable Organizations by War Period

| | War Period | Organizations Founded |
|---|-----------|----------------------|
| <img src="https://avsops.com/images/wars/icons_wars/AVSOPS-american-revolution-icon_512x512.png" width="32"> | American Revolution | DAR (Daughters of the American Revolution), SAR (Sons of the American Revolution) |
| <img src="https://avsops.com/images/wars/icons_wars/AVSOPS-war-of-1812-icon_512x512.png" width="32"> | War of 1812 | General Society of the War of 1812 |
| <img src="https://avsops.com/images/wars/icons_wars/AVSOPS-mexican-american-war-icon_512x512.png" width="32"> | Mexican-American War | Aztec Club of 1847 |
| <img src="https://avsops.com/images/wars/icons_wars/AVSOPS-civil-war-icon_512x512.png" width="32"> | Civil War | SUV (Sons of Union Veterans), MOLLUS, UDC |
| <img src="https://avsops.com/images/wars/icons_wars/AVSOPS-spanish-american-war-icon_512x512.png" width="32"> | Spanish-American War | VFW (Veterans of Foreign Wars) |
| <img src="https://avsops.com/images/wars/icons_wars/AVSOPS-world-war-1-icon_512x512.png" width="32"> | World War I | American Legion, DAV, FRA |
| <img src="https://avsops.com/images/wars/icons_wars/AVSOPS-world-war-2-icon_512x512.png" width="32"> | World War II | AMVETS, JWV (Jewish War Veterans) |
| <img src="https://avsops.com/images/wars/icons_wars/AVSOPS-korean-war-icon_512x512.png" width="32"> | Korean War | KWVA (Korean War Veterans Association) |
| <img src="https://avsops.com/images/wars/icons_wars/AVSOPS-vietnam-war-icon_512x512.png" width="32"> | Vietnam War | VVA (Vietnam Veterans of America) |
| <img src="https://avsops.com/images/wars/icons_wars/AVSOPS-gulf-war-icon_512x512.png" width="32"> | Gulf War | — |
| <img src="https://avsops.com/images/wars/icons_wars/AVSOPS-war-on-terror-icon_512x512.png" width="32"> | War on Terror | IAVA, WWP (Wounded Warrior Project) |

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
