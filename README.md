# Thai fishery trade

Which trading partners buy the most Thai fishery products, and which contribute the largest trade surplus?

Super AI Engineer · [Explore the notebook](notebooks/main.ipynb)

## Trading partners, balances and seasonality

The three figures below use recorded trade values. The partner rankings measure size, the balance chart preserves direction, and the monthly view shows when the gap widens or narrows during Buddhist year 2568.

![Export destinations and import suppliers ranked separately by trade value.](figures/trading-partners.png)

Export destinations and import suppliers ranked separately by trade value.

![Exports minus imports by partner. Bars on opposite sides of zero distinguish surpluses from deficits.](figures/partner-balance.png)

Exports minus imports by partner. Bars on opposite sides of zero distinguish surpluses from deficits.

![Monthly fishery exports and imports in million baht. The distance between the two lines shows the monthly balance.](figures/monthly-trade.png)

Monthly fishery exports and imports in million baht. The distance between the two lines shows the monthly balance.

## How it works

I analyzed Thai fisheries trade records from THACkLE and data.go.th. Product codes, partner IDs, months and trade values make it possible to compare Thailand’s import sources with its export markets.

Product codes and partner IDs make import and export records comparable. Ranking each direction separately identifies the largest markets and suppliers. Subtracting imports from exports for the same partner answers a different question: which relationships contribute a surplus?

```mermaid
flowchart TD
    n0["Trade records"]
    n1["Standardize products and partners"]
    n2["Group trade values"]
    n3["Subtract imports from exports"]
    n4["Partner and monthly charts"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
```

## Run the project

Download the THACkLE trade tables and extract them at /content using thai-import-export_dataset.zip. Run the product mapping before the group-by and chart sections. Values and quantities are separate measures in the source.

[Main notebook](notebooks/main.ipynb)

Archived source: `2Thai-Import-ExportUntitled0.ipynb`. Cell numbers refer to the saved notebook order.

## Sources

- [Source dataset](https://www.thackle.or.th/th/dataset/93)
- [Thai open government data](https://data.go.th/dataset/impexp_product)
