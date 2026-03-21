# US Pro Sports Markets — Big Five Reference

An interactive HTML reference table mapping every franchise across the five major North American professional sports leagues to its media market, with size classification and 21st-century championship history.

---

## Files

| File | Description |
|------|-------------|
| `big5_markets.html` | Current version — all five leagues, champion column, full interactivity |
| `big4_markets.html` | Earlier version — Big Four only, teams listed individually (one row per franchise) |
| `big4_markets_v2.html` | Big Four, grouped by market (one row per city), median DMA split |
| `big4_markets_v3.html` | Big Four + champion column, grouped by market |

---

## Leagues covered

| League | Sport | Championship |
|--------|-------|-------------|
| NFL | American football | Super Bowl |
| MLB | Baseball | World Series |
| NBA | Basketball | NBA Finals |
| NHL | Ice hockey | Stanley Cup |
| MLS | Soccer | MLS Cup |

---

## Market size methodology

### Geographic unit
Markets are defined by **Nielsen Designated Market Areas (DMAs)** — the standard geographic unit used by all five leagues for broadcast territory and revenue-sharing purposes. Each US market corresponds to a single DMA rank (1 = largest).

### Large vs. small threshold
Rather than using an arbitrary cutoff (e.g., top 10 or top 15), the large/small threshold is set at the **median DMA rank** across all US markets that have at least one franchise from the five leagues covered.

- Total US markets represented: **49**
- Median DMA rank: **22.5**
- **Large market**: DMA rank #1–22
- **Small market**: DMA rank #23 and above

This produces a balanced split and avoids the bias of a hand-picked threshold.

### Canadian markets
Seven Canadian cities — Toronto, Montreal, Vancouver, Ottawa, Calgary, Edmonton, and Winnipeg — host franchises but fall outside the Nielsen DMA system. These are categorized separately as **Canadian** rather than forced into the large/small binary.

---

## Champion column

The "21st-century champions" column lists every championship won by a franchise in that market from **2000 through 2025**, inclusive. Each title is shown as a color-coded pill with the team name and year.

### Color coding by league
| League | Pill color |
|--------|-----------|
| NFL | Amber |
| MLB | Green |
| NBA | Purple |
| NHL | Blue |
| MLS | Pink |

A gold count badge next to the market name shows the total number of titles across all leagues for that market.

---

## Filters and interactivity

The table supports the following filters, all applied client-side with no server required:

- **All markets** — show everything (default)
- **Large only** — DMA #1–22 US markets
- **Small only** — DMA #23+ US markets
- **Canadian** — the seven Canadian markets
- **Has champion** — markets where at least one franchise has won a title since 2000
- **No champion** — markets with zero titles since 2000
- **Search box** — filters by market name, team name, or league abbreviation

Filters can be combined with the search box.

---

## Notable findings

**Most decorated market**: Boston, with 13 titles across all four traditional leagues — 6 NFL (Patriots), 4 MLB (Red Sox), 2 NBA (Celtics), 1 NHL (Bruins).

**Most MLS titles in a single market**: Los Angeles, with 7 MLS Cups — 6 by the LA Galaxy (2002, 2005, 2011, 2012, 2014, 2024) and 1 by LAFC (2022).

**Small market overachiever**: Columbus (DMA #33) has 3 MLS Cups, making it one of the most successful MLS markets despite having no Big Four presence beyond the Blue Jackets.

**Small market with NFL title**: Green Bay (DMA #70) is the smallest US market in the dataset and won Super Bowl XLV in 2010. It is uniquely community-owned and has no co-tenant leagues.

**Markets with zero titles since 2000**: Minneapolis, Sacramento, Orlando, Portland (Big Four), Charlotte, San Diego, Nashville, Salt Lake City (pre-Mammoth), Oklahoma City, Jacksonville, Memphis, Buffalo, and all Canadian markets except Toronto.

**Most leagues in one market**: New York, Los Angeles, Chicago, Philadelphia, Dallas, San Francisco, Boston, Washington DC, Miami, Minneapolis, Denver, and Seattle each have franchises in all five leagues.

---

## Data sources and caveats

- DMA rankings: Nielsen 2024–25 season
- Franchise rosters reflect the **2024–25 season**
- The Utah Mammoth (NHL) are listed under Salt Lake City, reflecting their inaugural season there in 2024–25 following relocation from Arizona (formerly the Coyotes)
- The Arizona Coyotes are not listed; they ceased operations in 2024
- The Oakland Athletics are listed under Sacramento, reflecting their temporary home while a permanent stadium is arranged
- MLS Cup winners include the 2025 title won by Inter Miami
- The North Carolina FC (Raleigh) MLS franchise is included as an expansion club; confirm activation status before relying on this entry
- San Diego FC joined MLS in 2025 as an expansion club

---

## Potential extensions

- Add NWSL (National Women's Soccer League)
- Add WNBA
- Add revenue or franchise valuation data by market
- Add year each franchise was founded or relocated to current market
- Separate territorial/protected market boundaries (especially relevant for MLB)
- Weight market size by actual TV households rather than rank alone
