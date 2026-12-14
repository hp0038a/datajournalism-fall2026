# Assignment 6: Automating charts with Codex and Datawrapper
**Hannah Pietropaolo**

[assignment6.py](https://github.com/user-attachments/files/35960414/assignment6.py)

## Published Datawrapper charts

- **Housing:** https://datawrapper.de/_/tmqoB/
- **Education:** https://datawrapper.de/_/xFExJ/
- **Business:** https://datawrapper.de/_/ltfxN/

## Final flowchart
<img width="4284" height="5712" alt="IMG_2170 3" src="https://github.com/user-attachments/assets/121c3c1a-f3f2-4a05-ba82-06eea1cd9630" />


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
