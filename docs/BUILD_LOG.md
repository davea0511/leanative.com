# leanative.com Build Log

## 2026-12-31 (MT)

Today's work improved how leanative.com's product research is tracked and ran a new analysis of its market. All times are Mountain Time.

- **2:32 PM and 2:33 PM:** Synced the project's files to GitHub.
- **2:45 PM:** Upgraded to tracking format 1.2.0, which added the decision gate at the end of each stage. A project's status is now one of: in play, on hold, killed, or launched.
- **3:02 PM:** Upgraded to tracking format 1.3.0. The pricing database was renamed to the competitor database. Competitor features offered by 30% or more of competitors are now labeled noteworthy, and those offered by 80% or more are labeled widespread.
- **3:19 PM:** Upgraded to tracking format 1.4.0, adding fields that record whether competitor features are growing, stable, or being phased out.
- **3:38 PM:** Upgraded to tracking format 1.5.0. Added a new Stage 02, Market Landscape & Trends. The earlier stages 02 through 04 became stages 03 through 05, and their previous work was kept.
- **3:40 PM:** Ran the Market Landscape analysis without moving the product's card.
  - The global custom software market is about $53.5 billion in 2026, according to Grand View Research, and is growing by about 19% per year.
  - The main drivers of demand are buyers finding vendors through AI search, buyers doing their own research before contacting sales, rising software subscription costs, and growing AI budgets.

### Known issues

- Some fields in the saved summary of the Market Landscape analysis were blank because the information names returned by the AI did not match the names the factory expected. A fix is pending in factory PR #15. The full analysis is still available in [the Market Landscape report](discovery/02-market-landscape-trends.md).
- The analysis focused on leanative.com as a website rather than on Leanative's consulting business.
- A duplicate copy of the report was saved as [02.-market-landscape-trends.md](<discovery/02.-market-landscape-trends.md>).
