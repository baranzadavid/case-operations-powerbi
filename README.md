# Case Operations Dashboard

A Power BI report that shows where permit cases get stuck, which offices need help and whether the backlog is improving. All data is synthetic.

![Preview of the main charts](docs/preview.png)

*Preview drawn in Python with the same data. Open the project in Power BI to see the report.*

## What it answers

| Page | Question |
|---|---|
| Overview | How many cases are open, and how many are critical? |
| Bottlenecks | Which activity takes longest, and where? |
| Workload | Who holds the open cases? |

A case is critical after more than 30 days in the same activity.

## Findings on 9 October 2026

- 73 cases are open and 22 are critical (30.1%).
- The South Office holds 32 of the 73 open cases.
- Technical review takes 42.5 days there, against 26 to 28 days in the other offices.

## Open it

1. Install a recent version of [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (Windows, free).
2. Download this repository and open `Case Operations.pbip`.
3. Select **Refresh** if the visuals are empty. The data is inside the model, so there are no file paths to change.

## Data model

A star schema with two fact tables that share the same dimensions:

- **Step:** one row per activity of each case
- **Snapshot:** one row per open case per week
- **Case, Activity, Calendar:** shared dimensions

`Snapshot` exists because past backlog cannot be rebuilt from a list of open cases.

## The measure worth reading

`Open Cases` must count only the latest weekly cut. A plain `MAX` of the date fails when a chart is split by activity: an activity with no cases this week would show an older week. The measure finds the latest cut for the whole report first, then counts.

```dax
Open Cases =
VAR LastCut =
    CALCULATE (
        MAX ( Snapshot[Snapshot Date] ),
        REMOVEFILTERS ( 'Case' ),
        REMOVEFILTERS ( Activity ),
        REMOVEFILTERS ( Snapshot[Officer], Snapshot[Days in Activity] )
    )
RETURN
    CALCULATE (
        DISTINCTCOUNT ( Snapshot[Case ID] ),
        KEEPFILTERS ( Snapshot[Snapshot Date] = LastCut )
    )
```

The project uses the PBIP format, so model and report are text files that Git can compare. The same tables are in `data/` as CSV.

Developed with AI assistance.
