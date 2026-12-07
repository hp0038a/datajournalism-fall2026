# Assignment 6: Automating charts with Codex and Datawrapper
**Hannah Pietropaolo**

[assignment6.py](https://github.com/user-attachments/files/35960414/assignment6.py)

## Published Datawrapper charts

- **Housing:** https://datawrapper.de/_/tmqoB/
- **Education:** https://datawrapper.de/_/xFExJ/
- **Business:** https://datawrapper.de/_/ltfxN/

## Final flowchart

```mermaid
flowchart TD
    A["Run assignment6.py with uv"] --> B["Request Datawrapper API key in Terminal"]
    B --> C["Read bill_categories_sample.csv from the script folder"]
    C --> D["Read bill records, category flags and legislative statuses"]
    D --> E["Set the five required statuses in the required order"]
    E --> F["Repeat for Housing, Education and Business"]
    F --> G["Select the current category column"]
    G --> H["Keep records where that category is true"]
    H --> I["Exclude bills with Withdrawn status"]
    I --> J["Group remaining bills by legislative status"]
    J --> K["Count the bills in each status"]
    K --> L["Include missing required statuses with a count of zero"]
    L --> M["Arrange counts in the required status order"]
    M --> N["Prepare chart data and design settings"]
    N --> O["Send data and chart settings to Datawrapper API"]
    O --> P["Create and publish the category chart"]
    P --> Q{"More categories remaining?"}
    Q -->|Yes| F
    Q -->|No| R["Print the three public chart URLs and counts"]
    R --> S["End"]
    B -.-> T["API key is used for authentication and is not saved"]
    T -.-> O
```

## Independent count checks

I independently checked one status count in each category against the supplied CSV. For each check, I filtered the relevant category column to `TRUE` and the `Status` column to `Under Council Review` in Excel, then counted the remaining bill records. I compared each result with the corresponding Datawrapper chart.

| Category | Status checked | Independent Excel count | Datawrapper chart count |
|---|---|---:|---:|
| Housing | Under Council Review | 68 | 68 |
| Education | Under Council Review | 40 | 40 |
| Business | Under Council Review | 90 | 90 |

All three independent counts matched the corresponding chart counts.

## Chart methodology and design

The script reads the supplied CSV and processes Housing, Education and Business in a repeating loop. For each category, it selects bills marked `true`, excludes bills with the status `Withdrawn`, groups the remaining records by legislative status, and calculates the number of bills in each status. It includes all five required statuses, including statuses with zero bills, in the same order across all three charts:

1. New
2. Under Council Review
3. Enacted
4. Under Congressional Review
5. Official Law

The script sends the calculated data and chart settings to the Datawrapper API, creates and publishes each chart, and prints the public URLs. The API key is entered at runtime in Terminal and is not saved in the script or another file.

The charts use consistent horizontal bar-chart formatting, readable labels and a zero-based value axis. Each chart includes a headline, description, byline, D.C. Council source credit and a note explaining that categories can overlap.

## AI Disclosure
I used Codex to write and edit portions of this assignment.
