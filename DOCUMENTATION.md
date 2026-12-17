# Mini #19 — Python pandas GroupBy, Pivot & Aggregation Pack — Full Documentation

I am Muhammad Hashir. I built this project to practise the pandas grouping tools properly. It takes
one order file from a fictional online gadgets store and answers ten business questions with ten
pandas techniques. Each technique writes its own small CSV file.

All data in this project is SAMPLE / DEMO data. The store is fictional. I named it "GadgetHub.pk".
The orders, products, prices, and numbers are invented. I do not claim any of it as real client data
or real business data. The pandas patterns are real. The business is not.

## 1. Overview

This is Mini #19 in my Data Analyst portfolio. It is the aggregation companion to Mini #13, my
pandas cleaning pack. Mini #13 was about cleaning one messy file. This one is about grouping one
clean file and asking questions of it.

The project covers one fictional Pakistani online gadgets store for January to June 2026. The file
holds 1,000 order lines. Those lines cover 20 products, 6 categories, 4 sales channels, 5 cities,
and 4 payment methods. The total value is PKR 39,936,829 across 1,534 units.

The deliverable is a pack, not a dashboard. There is no chart and no web page in this repo. What I
ship is:

- One SAMPLE order file with 1,000 lines.
- A generator script that rebuilds that file exactly, from seed 19.
- An analysis script with ten pandas techniques.
- Ten small CSV outputs, one per technique.
- A findings write-up in `outputs/findings.md`.
- A machine-readable summary in `outputs/summary.json`.
- A check script with 366 checks. It recomputes the numbers from the raw file with the Python
  standard library only. It does not use pandas, so it cannot repeat a pandas mistake and call it
  correct.

One idea runs through the whole project. Most business questions about a sales file are grouping
questions. Which category earns the money? Which channel only looks busy? Which city leads? Each
question picks different group keys. The arithmetic after that is the same. So I built one technique
per question, and I made the techniques agree with each other. The category totals, the pivot
totals, the monthly totals, the payment totals, and the Pareto total all land on the same grand
total, PKR 39,936,829. If one of them ever disagreed, that technique would be wrong.

The headline answers, all from the SAMPLE data, are:

- Mobiles earn PKR 21,474,048. That is 53.77% of all revenue.
- Laptops earn PKR 13,928,500, or 34.88%, from only 54 lines.
- The Website is the biggest channel at PKR 18,898,644 (47.32%).
- Lahore is the leading city at PKR 15,041,107 (37.66%).
- May 2026 is the peak month at PKR 9,883,200 (24.75%).
- Cash on delivery, COD, takes 481 of the 1,000 lines (48.1%).
- The top 4 of the 20 products take 58.13% of all revenue.

## 2. Business problem

A store owner rarely asks for raw rows. The owner asks grouped questions. The questions this pack
answers are:

- Which category pays the bills?
- Where does each category sell — Website, App, Daraz, or WhatsApp?
- How does revenue move month by month, category by category?
- Which payment method rides on which channel?
- How much of its category does one single order line represent?
- Is the store growing month on month, or was one month a spike?
- What are the top three products inside each category?
- How wide is the range each city actually buys?
- How do payment methods compare on total, average, smallest, and biggest line?
- How concentrated is the revenue in a few products?

Three traps make these questions easy to answer wrongly.

The first trap is volume without value. A channel can have many order lines and still bring little
money, if the lines are cheap items bought one at a time. Counting lines alone overstates that
channel. In this data Daraz has 256 lines, the third most of the four channels. But its average line
is only PKR 15,329.05. The Website average is PKR 61,760.27. Same store, same six months. Judging
Daraz by line count alone overstates it about four times on value.

The second trap is the overall average. The average line in the whole file is PKR 39,936.83. No
channel actually averages that. The Website averages PKR 61,760.27 and Daraz averages PKR 15,329.05.
One overall average describes a store that does not exist. The average only becomes useful after
grouping.

The third trap is a pivot that does not reconcile. A pivot table looks finished even when it is
wrong. The only way to trust it is to prove its row totals equal the monthly totals and its column
totals equal the category totals. I check that cell by cell.

So the problem I set myself was this. Answer the owner's questions with the standard pandas grouping
tools, one technique per question, and prove every number a second way, without pandas.

## 3. What it delivers

The pack delivers twelve output files and three scripts.

The outputs are:

| File | Rows | What it answers |
|---|---:|---|
| `outputs/findings.md` | — | The write-up: headlines plus one finding per technique |
| `outputs/summary.json` | — | Every headline number, machine-readable |
| `outputs/t01_category_summary.csv` | 6 | Which category pays the bills? |
| `outputs/t02_category_channel.csv` | 24 | Where does each category sell? |
| `outputs/t03_pivot_month_category.csv` | 6 | Revenue by month and category |
| `outputs/t04_crosstab_channel_payment.csv` | 5 | Which payment rides which channel? |
| `outputs/t05_line_share_of_category.csv` | 1,000 | Each line's share of its category |
| `outputs/t06_monthly_growth.csv` | 6 | Monthly trend and growth |
| `outputs/t07_top3_products_per_category.csv` | 18 | Top three products per category |
| `outputs/t08_city_distinct_counts.csv` | 5 | How wide is each city's range? |
| `outputs/t09_payment_method_agg.csv` | 4 | Payment methods, five numbers at once |
| `outputs/t10_pareto_products.csv` | 20 | How concentrated is the revenue? |

Row counts here exclude the header line in each CSV.

The scripts are:

- `src/generate_data.py` rebuilds the SAMPLE file. It uses seed 19 and only the standard library.
  Re-running it gives the same file, byte for byte.
- `src/analyze.py` runs the ten techniques. It writes the ten CSV files, `summary.json`, and
  `findings.md`.
- `src/checks.py` verifies everything. It reads the raw file with the standard library, recomputes
  the aggregates itself, and compares them against every output, the summary, the findings, and the
  README.

The findings file is the deliverable a person reads first. The ten CSVs are the evidence behind it.
The summary JSON is for a machine that wants the headline numbers without parsing prose.

What it does not deliver is also clear. There are no charts. There is no profit figure, because the
data has no cost side. There is no forecast. Six months of invented data cannot support one, and I
did not pretend otherwise.

## 4. Data

There is one data file: `data/raw/orders_SAMPLE.csv`. It has 1,000 rows plus a header, and ten
columns.

| Column | Meaning |
|---|---|
| `order_id` | Order line number, `ORD-2001` to `ORD-3000`, unique per line |
| `order_date` | Order date, `yyyy-mm-dd`, January to June 2026 |
| `category` | Mobiles, Laptops, Accessories, Audio, Home Appliances, or Wearables |
| `product` | Product name. The price is fixed per product |
| `channel` | Website, App, Daraz, or WhatsApp |
| `city` | Lahore, Karachi, Islamabad, Rawalpindi, or Faisalabad |
| `payment_method` | COD, JazzCash, Easypaisa, or Card |
| `quantity` | Units on the line, 1 to 4 |
| `unit_price` | Price per unit in PKR, fixed per product |
| `line_total` | `quantity` × `unit_price` |

Some facts about the file, all verified by the check script:

- 1,000 lines, 1,534 units, grand total PKR 39,936,829.
- Dates run from 2026-01-01 to 2026-06-28.
- Quantity is 1 on 632 lines, 2 on 242 lines, 3 on 86 lines, and 4 on 40 lines.
- Unit prices run from PKR 999 for a Phone Cover to PKR 162,000 for a Dell Inspiron 15.
- Every line satisfies `line_total = quantity × unit_price`.
- Every product has exactly one price, every time it sells.
- There are no empty cells. Every `order_id` is unique.

The 20 products sit in six categories. Mobiles has four products: Samsung Galaxy A15, Infinix Note
40, Xiaomi Redmi 13, and Oppo A18. Laptops has three: HP Laptop 15, Lenovo IdeaPad Slim 3, and Dell
Inspiron 15. Accessories has four: USB-C Cable 1m, Wireless Mouse, Laptop Stand, and Phone Cover.
Audio has three: Bluetooth Earbuds, Wired Earphones, and Bluetooth Speaker. Home Appliances has
three: Electric Kettle, Ceiling Fan, and Iron Steamer. Wearables has three: Smartwatch Fit Pro,
Fitness Band, and Smartwatch Ultra.

### How the demo data was designed

The generator is weighted on purpose. Flat random data would give flat findings, and flat findings
teach nothing. So I weighted the story in, and I wrote the weights down in `data/README.md`:

- Channel weights: Website 32%, App 28%, Daraz 24%, WhatsApp 16%.
- City weights: Lahore 34%, Karachi 26%, Islamabad 16%, Rawalpindi 13%, Faisalabad 11%.
- Payment weights: COD 46%, JazzCash 22%, Easypaisa 18%, Card 14%.
- Month weights: January 13%, February 12%, March 15%, April 16%, May 26%, June 18%. May is the
  peak. February is the quietest.
- Each channel has its own category mix. The Website skews to Mobiles and Laptops. Daraz skews hard
  to cheap Accessories and Audio. WhatsApp skews to Mobiles and Home Appliances.
- Quantity is mostly 1. On Daraz it is 1 on 82% of lines by weight. In the finished file, 221 of the
  256 Daraz lines have quantity 1.

That last pair of choices is what makes Daraz cheap. It is not one trick. Daraz sells cheaper
categories, and it sells them one unit at a time.

The generator picks the channel first, then the category from that channel's mix, then a product in
the category, then the month, the day, the quantity, the city, and the payment method. The day is
always between 1 and 28, so no month needs special handling. That also means no order ever falls on
the 29th, 30th, or 31st. A real store file would have those days. I note that in section 12.

Because the story is weighted in, the findings are the weights coming back out. That is the point of
a teaching dataset. It also means no finding here is evidence about any real store.

## 5. Architecture / pipeline

The pipeline is three scripts and plain files. Nothing runs as a service. Nothing needs a network.

```text
src/generate_data.py  (seed 19, standard library only)
        |
        v
data/raw/orders_SAMPLE.csv  (1,000 lines)
        |
        v
src/analyze.py  (pandas)
        |
        +--> outputs/t01 ... t10 CSV files
        +--> outputs/summary.json
        +--> outputs/findings.md
        |
        v
src/checks.py  (standard library only, no pandas)
        reads the raw file, recomputes everything,
        compares against every output above
```

Each script finds the project root from its own file path. So the scripts work from any current
directory, as long as the folder layout stays as it is.

`generate_data.py` accepts an optional `--out` path. The check script uses that. It regenerates the
data into a temporary folder and byte-compares it with the shipped file. That proves the SAMPLE file
in the repo is exactly what the generator makes.

`analyze.py` reads the raw CSV once, with `order_date` parsed as dates. It adds a `month` column in
`yyyy-mm` form. Then it runs the ten techniques in order and writes each result as it goes. At the
end it builds the summary dictionary and the findings text from the computed values. The findings
numbers are not typed by hand. They come from the same variables that fill the CSVs.

There is one guard at the top of `analyze.py`. If the file has fewer than two rows, or no usable
dates, it stops with a clear error instead of writing nonsense outputs.

`checks.py` is deliberately independent. It imports no pandas. It reads the raw file with the `csv`
module, builds its own totals with dictionaries, and compares. If pandas and my dictionary code
agree, the number is right. If they disagree, the check fails and I fix the build, never the check.

The only dependency is pandas. `requirements.txt` says `pandas>=2.0,<3`. In practice the analysis
needs pandas 2.2 or newer, because technique 6 resamples with the `"ME"` month-end alias. I explain
that honestly in sections 10 and 12.

## 6. Database design

There is no database in this project. No SQL, no SQLite file, no server. The data is one flat CSV,
and the analysis holds it in memory as one pandas DataFrame. For 1,000 rows and grouping questions,
a database would add moving parts and teach nothing. The grouping tools are the subject here, so the
DataFrame is the design.

The main frame, `df`, holds the ten raw columns plus three derived columns:

- `month` — the order month as text, `yyyy-mm`. Techniques 3 and 6 group on it, directly or through
  the date index.
- `category_total_pkr` — the revenue total of the line's own category, broadcast back onto every
  line by `transform`. Technique 5 builds it.
- `share_of_category` — `line_total / category_total_pkr`, rounded to six decimals. Also technique
  5.

Each technique then builds its own small frame and writes it out. Those frames are the real design.
Each one is a grouped view with a clear grain:

- `t01` — one row per category, 6 rows.
- `t02` — one row per category and channel pair, 24 rows. Every pair appears, because every category
  sells on every channel in this data.
- `t03` — one row per month, 6 rows, one revenue column per category, plus a `Total` column.
- `t04` — one row per channel, 4 rows, one count column per payment method, plus a `Total` row and
  column from the crosstab margins.
- `t05` — one row per order line, 1,000 rows. This is the only output that keeps the raw grain. That
  is the whole point of `transform`.
- `t06` — one row per month, 6 rows, with lines, revenue, and month-on-month growth.
- `t07` — one row per top product, 18 rows. Three per category, six categories.
- `t08` — one row per city, 5 rows, with distinct counts.
- `t09` — one row per payment method, 4 rows.
- `t10` — one row per product, 20 rows, sorted by revenue, with cumulative revenue and cumulative
  share.

There are no keys to enforce and no joins to get wrong, because there is one table. The integrity
rules that a database would normally hold are held by the check script instead: unique `order_id`,
no empty cells, one price per product, and `line_total = quantity × unit_price` on every row.

If this were real store data at real scale, I would put the orders in a database and group there. At
teaching scale, the DataFrame keeps every step visible in one script, and that visibility is worth
more than the database would be.

## 7. Transformation & analysis logic

This section walks the ten techniques in order. For each one I say what pattern I used, what
question it answers, and what came out.

### Technique 1 — groupby summary by category

Pattern: `groupby("category").agg(...)` with named aggregations. I count lines with `size`, sum
units, sum revenue, and take the mean line value, all in one `agg` call. Then I add each category's
share of the grand total and sort by revenue, biggest first.

Mobiles lead with 365 lines and PKR 21,474,048 (53.77%). Laptops are second with PKR 13,928,500
(34.88%) from only 54 lines. Their mean line is PKR 257,935.19, because a laptop costs what it
costs. Accessories are the mirror image: 212 lines, the second most, but only PKR 605,712 (1.52%),
with a mean line of PKR 2,857.13. Cheap, frequent, small. Together, Mobiles and Laptops are 88.7% of
all revenue. The other four categories share the remaining 11.3%.

### Technique 2 — multi-level groupby, category × channel

Pattern: `groupby(["category", "channel"])` with the same aggregations. Six categories times four
channels gives 24 rows. I sort by category, then revenue inside the category.

The biggest single cell in the store is Mobiles on the Website: 148 lines, PKR 8,930,809. The second
is Laptops on the Website: 27 lines, PKR 8,630,500. The Website sells the expensive mix. Daraz lives
at the other end. Its biggest category by lines is Accessories, 104 lines, but that is only PKR
255,381. Daraz sells just 4 laptop lines in six months. This table is where the Daraz story becomes
visible, cell by cell.

### Technique 3 — pivot table, month × category

Pattern: `pivot_table(index="month", columns="category", values="line_total", aggfunc="sum",
fill_value=0)`. I order the columns by category size, biggest first, so Mobiles is the first column.
Then I add a `Total` column.

A pivot is a groupby in a grid. The proof is in the margins. Each row total equals that month's
revenue from technique 6. Each column total equals that category's revenue from technique 1. The
check script verifies every one of the 36 cells against its own recomputation, plus both margins.

Four of the six categories peak in May: Mobiles, Laptops, Home Appliances, and Accessories.
Wearables peak in April, at PKR 305,976. Audio peaks in June, at PKR 263,956, just above its May
figure of PKR 262,441. Mobiles in May alone are PKR 5,440,382.

### Technique 4 — crosstab, channel × payment method

Pattern: `pd.crosstab(channel, payment_method, margins=True)`. This counts lines, not rupees. The
margins add the `Total` row and column.

COD is the top payment method on every channel, not just overall. On the Website it takes 134 of 306
lines. On the App, 136 of 268. On Daraz, 128 of 256, exactly half. On WhatsApp, 83 of 170. Even the
most digital channel still runs on cash at the door. The column totals are COD 481, JazzCash 220,
Easypaisa 185, and Card 114.

### Technique 5 — transform, each line's share of its category

Pattern: `groupby("category")["line_total"].transform("sum")`. This is the one technique that does
not collapse rows. It writes the category total back onto all 1,000 lines. Then each line's share is
its own total divided by its category total.

The shares inside each category sum to 1.0. The check script proves that for all six categories. The
biggest single line is never more than 4.65% of its own category. That line is a laptop order of PKR
648,000 — four Dell Inspiron 15 units — against a Laptops total of PKR 13,928,500. No single order
carries a category. That is a healthy sign, and only `transform` shows it without losing the
line-level view.

### Technique 6 — monthly resample and growth

Pattern: set `order_date` as the index, `resample("ME")` to month-end buckets, aggregate line count
and revenue, then `pct_change()` for month-on-month growth.

Revenue by month: January PKR 6,262,854, February PKR 6,141,356, March PKR 4,824,321, April PKR
6,004,805, May PKR 9,883,200, June PKR 6,820,293. Growth runs -1.94% in February, -21.45% in March,
+24.47% in April, +64.59% in May, and -30.99% in June. May is a spike, not a new level. June falls
back toward the earlier range. In the story I weighted May as an Eid-season peak. The technique
shows the shape honestly either way: one strong month, then a fall.

One detail matters here. The alias is `"ME"`, month-end. Older pandas used `"M"`. The `"ME"` alias
needs pandas 2.2 or newer. Section 12 covers what happens on older pandas.

### Technique 7 — top three products per category

Pattern: group by category and product, sum revenue, then
`groupby("category")["revenue_pkr"].rank(method="first", ascending=False)`. I keep ranks 1 to 3. Six
categories times three gives 18 rows.

In Mobiles the top product is Infinix Note 40 at PKR 6,551,832, then Samsung Galaxy A15 at PKR
5,822,500, then Oppo A18 at PKR 5,039,832. Xiaomi Redmi 13, at PKR 4,059,884, is fourth and drops
out of this table. In Laptops, HP Laptop 15 leads at PKR 5,800,000. In Accessories, Laptop Stand
leads at only PKR 227,943. The scale difference between categories is the finding. The rank method
is `"first"`, so a tie would be broken by row order, not shared. There are no ties in this data.

### Technique 8 — distinct counts per city

Pattern: `groupby("city")` with `nunique` on product, category, and order. This answers a different
kind of question. Not how much, but how wide.

Lahore leads on revenue with PKR 15,041,107 (37.66%) from 341 lines. Karachi is second at PKR
9,784,181 (24.50%). Then Islamabad at PKR 6,387,814 (15.99%), Rawalpindi at PKR 4,495,342 (11.26%),
and Faisalabad at PKR 4,228,385 (10.59%). On range, Lahore, Karachi, Islamabad, and Faisalabad each
sell all 20 products. Only Rawalpindi is narrower, at 19 products. Every city sells all six
categories. So the gap between cities is revenue, not range. The smaller cities buy almost the full
range, just less of it.

### Technique 9 — multi-function agg by payment method

Pattern: one `groupby("payment_method").agg(...)` that takes lines, total, mean, minimum, maximum,
and units together. Five numbers per method, one pass.

COD leads on total: 481 lines, PKR 19,911,443 (49.86% of revenue), mean line PKR 41,395.93. JazzCash
has the highest mean line, PKR 43,242.00, from 220 lines. Easypaisa has the lowest mean, PKR
33,401.55, from 185 lines. Card is smallest on lines, 114, with PKR 4,332,860 (10.85%). Every method
has a minimum line of PKR 999, the Phone Cover. The maximum lines differ: COD PKR 648,000, JazzCash
PKR 514,000, Easypaisa PKR 486,000, Card PKR 385,500. The payment mix follows the basket. Bigger
baskets lean to JazzCash and COD. Smaller baskets lean to Easypaisa.

### Technique 10 — Pareto, cumulative share by product

Pattern: group by product, sum revenue, sort descending, then `cumsum()` for cumulative revenue and
cumulative share. I flag the top 20% of products. Twenty percent of 20 products is 4.

The top product is Infinix Note 40 at PKR 6,551,832, which is 16.41% of all revenue on its own. Add
Samsung Galaxy A15 and the cumulative share is 30.98%. Add HP Laptop 15, 45.51%. Add Oppo A18,
58.13%. So the top 4 products, 20% of the range, bring in 58.13% of the money. The bottom products
barely register. Phone Cover, the last row, adds PKR 76,923 and closes the cumulative share at
exactly 100.0%. Concentration is a number here, not a feeling.

### Rounding

Money is integer PKR in the raw file, so sums are exact integers. Means and shares are rounded to
two decimals. Transform shares keep six decimals, because a single line's share is small. The
rounded category shares sum to 100.00%. So do the city shares and the payment shares. Where a
rounded share and an exact share differ in the last digit, the exact value is the one in the CSV
revenue columns.

## 8. Outputs

All outputs land in `outputs/`. The analysis writes twelve files: ten technique CSVs,
`summary.json`, and `findings.md`.

The technique CSVs are small and plain. Each has a header row, simple column names with units in
them, like `revenue_pkr` and `revenue_share_pct`, and no index column. A person can open any of them
in a spreadsheet and read it without cleaning.

`summary.json` holds 35 keys. It names the dataset as SAMPLE data in its first key, so the label
travels with the numbers. Then it carries the totals, the top category, channel, city, and month
with their revenue and share, the COD figures, the Daraz and Website average line values, the Pareto
figures, the best growth month, and the counts of months, categories, channels, cities, and payment
methods.

`findings.md` is the reading deliverable. It opens with the SAMPLE banner, gives the headline
numbers, then one short finding per technique, then a section on the Daraz trap, then the limits.
The numbers inside it are computed by `analyze.py`, not typed. When I re-ran the analysis in a clean
copy, every CSV and the summary came back byte-identical. The findings file came back with one line
worded slightly differently from the shipped copy, because the shipped copy was lightly re-wrapped
after generation. The numbers in it were identical. I note that in section 12.

The outputs are committed to the repo, not just generated. That is deliberate. A reader who never
runs Python can still see every result, and a reader who does run Python can diff their run against
the shipped files.

## 9. Data-quality checks

`src/checks.py` holds 366 checks. All 366 pass. The script exits with code 0 when everything passes
and code 1 when anything fails. It prints the count either way, and lists each failure by name.

The checks fall into groups:

- **Files exist.** The raw CSV, both READMEs, requirements, the three scripts, the summary, the
  findings, and all ten technique CSVs. If any required file is missing, the script fails cleanly
  with the list, instead of crashing with a traceback.
- **Raw file hygiene.** The header matches the ten expected columns exactly. There are 1,000 rows.
  No empty cells. Every `order_id` is unique. Every line total equals quantity times unit price. The
  category, channel, city, and payment values are exactly the expected sets. Each of the 20 products
  has a single price.
- **Summary headlines.** The grand total, top category, top channel, top city, peak month, COD lines
  and revenue, Daraz and Website averages, Pareto share, total units, and distinct products are
  recomputed from the raw file and compared.
- **Every technique table.** Row counts first, then values. The category table's revenue, lines,
  units, share, and mean per category. All 24 category-channel revenues. All 36 pivot cells, both
  pivot margins, and each pivot column against its category total. Every crosstab cell and margin.
  All 1,000 transform shares against line divided by category total, and the shares summing to 1.0
  inside each category. Monthly revenue, lines, and growth per month. The top-three lists and ranks
  per category, rebuilt from scratch. City lines, revenue, and distinct counts. Payment totals,
  means, minimums, maximums, lines, and units. The Pareto order, every cumulative value, the
  top-four share, the final 100.0%, and the top-20% flag count.
- **Prose carries real numbers.** The findings and the README must contain the grand total, the top
  category, the top city, the peak month, the Pareto share, the SAMPLE banner, and nine pinned
  headline values, like the Laptops revenue and the Daraz average. The README must also carry the
  total units.
- **Generator determinism.** The generator re-runs into a temporary folder. The result must
  byte-match the shipped SAMPLE file.
- **Suite size.** The last two checks pin the README's own claim. The README says 366 checks, so the
  suite must have 366 checks. If I add a check and forget the README, the suite fails itself.

The grand total is the thread through all of it. Techniques 1, 2, 3, 6, 9, and 10 each sum to PKR
39,936,829, and the checks prove each one against the raw file separately.

I ran the suite two ways for this documentation. First as-is, in the project folder: 366 passed, 0
failed, and no file changed. The check script only reads, plus its temporary regeneration. Second in
a clean copy, after deleting the raw file and every output and rebuilding from the generator and the
analysis: 366 passed, 0 failed again. The rebuilt raw file, all ten CSVs, and the summary were
byte-identical to the shipped ones.

One honest note about this documentation file itself. The check script has no inventory or
file-count check. It checks that named files exist. It does not count the files in the folder. So
adding `DOCUMENTATION.md` does not break the suite, and the count stays
366. I confirmed that by running the suite with this file in place.

What the checks do not cover, I say plainly in section 12. They are strong on values. They are
weaker on some secondary columns and on prose that is not a pinned number.

## 10. How to run / reproduce

Five steps, from a fresh clone:

1. Clone the repo and enter the folder: `git clone
   https://github.com/mhkh-stock/mini19-python-pandas-groupby-pivot` then `cd
   mini19-python-pandas-groupby-pivot`.
2. Install the one dependency: `pip install -r requirements.txt`. Then confirm pandas is version 2.2
   or newer, because technique 6 needs the `"ME"` resample alias. On pandas 2.0 or 2.1 the analysis
   stops at technique 6. Section 12 explains this.
3. Read `outputs/findings.md`. That is the deliverable, and it is already in the repo. No run is
   needed to see the results.
4. To rebuild everything: `python3 src/generate_data.py`, then `python3 src/analyze.py`. The first
   step regenerates the SAMPLE file exactly. The second rewrites all twelve outputs.
5. To verify: `python3 src/checks.py`. It should print `366 checks passed, 0 failed` and exit with
   code 0.

One warning for practising on your own data. If you replace the raw CSV with your own file, using
the same ten columns, re-run only steps 4's analysis and step 5. Do not re-run the generator. It
would overwrite your file with the SAMPLE data. Also expect some findings sentences to need editing,
because a few of them describe this store's story by name. Section 12 lists that too.

## 11. Results

All results below are from the SAMPLE data. They show what the techniques find. They are not
findings about any real store.

### Two categories carry the store

Mobiles and Laptops together are 88.7% of revenue. Mobiles earn PKR 21,474,048 from 365 lines.
Laptops earn PKR 13,928,500 from 54 lines. The other four categories — Wearables, Audio, Home
Appliances, Accessories — earn PKR 4,534,281 between them. A store owner reading this would protect
phone and laptop stock first. Everything else is support.

Accessories show why lines alone mislead. They have 212 lines, more than Audio, Wearables, or Home
Appliances. They earn the least, PKR 605,712. If the owner judged by order count, Accessories would
look like the second pillar of the store. By money, they are 1.52% of it.

### The Website sells value, Daraz sells volume

Channel revenue: Website PKR 18,898,644 (47.32%), App PKR 11,211,650, WhatsApp PKR 5,902,298, Daraz
PKR 3,924,237. Channel lines: Website 306, App 268, Daraz 256, WhatsApp 170. Daraz is third by lines
and last by revenue. Its average line is PKR 15,329.05 against the Website's PKR 61,760.27, the
App's PKR 41,834.51, and WhatsApp's PKR 34,719.40.

The category mix explains it. Daraz sells 104 Accessories lines and 58 Audio lines, and only 47
Mobiles lines and 4 Laptops lines. The Website sells 148 Mobiles lines and 27 Laptops lines. Daraz
is not broken. It is a different shop inside the same store, and it should be judged on its own
terms — cheap items, one at a time, 221 of its 256 lines at quantity 1.

### Lahore leads, but range is not the gap

Lahore takes 37.66% of revenue. Karachi takes 24.50%. Together they are over 60% of the store. Yet
four of the five cities buy all 20 products, and the fifth, Rawalpindi, buys 19. So the smaller
cities are not limited by range. They simply order less. If this were real, the growth question
would be about reaching more buyers in Faisalabad and Rawalpindi, not about listing more products
for them.

### May is a spike, not a new level

Monthly revenue sits between PKR 4.8 million and PKR 6.8 million in five of the six months. May
jumps to PKR 9,883,200, up 64.59% on April. June falls 30.99% to PKR 6,820,293. March is the
quietest month at PKR 4,824,321, down 21.45%. One strong month does not make a trend. Anyone who
hired or stocked up on the May number alone would feel it in June.

### COD still rules, on every channel

COD takes 481 lines and PKR 19,911,443, which is 49.86% of revenue. It is the top payment method on
all four channels, including the Website and the App. JazzCash is second at 220 lines and PKR
9,513,239, with the highest average line, PKR 43,242.00. Easypaisa takes 185 lines with the lowest
average, PKR 33,401.55. Card is last at 114 lines. A store like this one lives or dies on cash
handling at the door, whatever its app looks like.

### Four products bring in most of the money

The top 4 products — Infinix Note 40, Samsung Galaxy A15, HP Laptop 15, and Oppo A18 — take 58.13%
of revenue. Three are phones and one is a laptop. The top 7 products, adding Lenovo IdeaPad Slim 3,
Xiaomi Redmi 13, and Dell Inspiron 15, take 88.65%. The remaining 13 products share 11.35%.
Stock-outs on the top four would hurt more than everything else combined. And no single order is a
risk by itself: the biggest line in the file, PKR 648,000, is 4.65% of its category and about 1.6%
of the whole half-year.

## 12. Limitations & honest notes

I keep this section plain. These are the real limits, including two mistakes I found while writing
this documentation. I have not quietly fixed them here. They are recorded for a review pass.

- **SAMPLE data only.** The store, the orders, and the findings are invented. The generator weights
  are the findings. Nothing here is evidence about GadgetHub, Daraz, or any real store.
- **Revenue only, no profit.** There is no cost column. No product cost, no delivery cost, no
  channel fee, no returns, no discounts, no tax. Every rupee figure is gross line value. A category
  can lead on revenue and still lose money. This pack cannot see that.
- **One product per order.** Each `order_id` is a single line with one product. So distinct orders,
  1,000, equals lines. A real store has multi-line orders, and average order value would need the
  order grain, not the line grain. Here the two are the same, which is why I say average line value.
- **Fixed prices.** Each product has one price for six months. No sales, no price rises, no channel
  pricing. Real data would need the price on the line, which the file does carry, but the generator
  never varies it.
- **Days 1 to 28 only.** The generator never creates an order on the 29th, 30th, or 31st. Monthly
  totals are still comparable inside this file, but the calendar is not a real calendar.
- **One half-year.** January to June 2026 only. No year-on-year comparison is possible. The May
  spike cannot be separated from seasonality with one May.
- **pandas version floor.** `requirements.txt` allows `pandas>=2.0,<3`, but technique 6 resamples
  with `"ME"`, which needs pandas 2.2 or newer. I proved this the hard way. On pandas 2.1.4 the
  analysis writes techniques 1 to 5, then stops with `ValueError: Invalid frequency: ME`. On pandas
  2.2.3 the full rebuild works and every output matches. The requirements line should say
  `pandas>=2.2,<3`. Until it does, check your pandas version before running. The check script itself
  needs no pandas and passes either way, because it reads the shipped outputs.
- **Daraz rank wording is wrong in three places.** The README, the findings, and `data/README.md`
  call Daraz the second-biggest channel by lines. It is not. The Website has 306 lines and the App
  has 268. Daraz has 256, so Daraz is third by lines and last by revenue. The point the text is
  making still holds — Daraz volume overstates Daraz value about four times — but the rank is wrong,
  and the checks do not catch it because they pin numbers, not rank words. This documentation states
  the correct rank. The other files still need the fix.
- **README technique table is slightly out of date.** It shows technique 6 as `resample("M")`. The
  code uses `resample("ME")`. It shows technique 7 as `rank()` / `nlargest`. The code uses `rank()`
  only. Small things, but a reader copying the table would write older code than the repo runs.
- **Findings text is partly hard-coded.** The numbers in `findings.md` are computed. Some sentences
  around them are fixed text that describes this store: the Daraz trap section, COD being top on
  every channel, revenue falling back in June, May being seasonal. On different data those sentences
  could be wrong while every number beside them is right. The shipped findings file also differs
  from a fresh regeneration in one line's wording, because it was lightly re-wrapped by hand. The
  numbers are identical.
- **Check coverage has soft spots.** The checks are strong on revenue and counts. They do not verify
  every secondary column. Technique 2's lines, units, and means are not checked, only its revenue.
  Technique 5's order IDs are not matched back to the raw file. The city and payment share columns
  are not checked. Several summary fields, like the top channel share and the best growth month, are
  not recomputed. The date check only confirms dates start with `2026-0`, which would also accept
  July to September. And as the Daraz rank shows, prose claims that are not pinned numbers can be
  wrong while all 366 checks pass.
- **Tie handling is simple.** Technique 7 ranks with `method="first"`, so tied products would be
  ordered by row position and one would drop out of the top three silently. There are no ties in
  this data. On real data I would decide the tie rule on purpose.
- **Top-20% rounding.** Technique 10 flags `round(products × 0.20)` products. With 20 products that
  is exactly 4. With other counts it rounds, and the flagged share is then approximately the top
  fifth, not exactly.

None of these limits break the teaching purpose. The techniques are correct, the numbers reconcile,
and the checks prove it. But a reader should know exactly where the edges are.

## 13. File structure

```text
mini19-python-pandas-groupby-pivot/
├── README.md                  Project overview and key numbers
├── DOCUMENTATION.md           This file
├── LICENSE                    Proprietary, all rights reserved
├── requirements.txt           pandas only
├── data/
│   ├── README.md              Data dictionary and generator weights
│   └── raw/
│       └── orders_SAMPLE.csv  1,000 SAMPLE order lines
├── src/
│   ├── generate_data.py       Rebuilds the SAMPLE file, seed 19
│   ├── analyze.py             The ten pandas techniques
│   └── checks.py              366 independent checks, no pandas
└── outputs/
    ├── findings.md            The findings write-up
    ├── summary.json           Headline numbers, machine-readable
    ├── t01_category_summary.csv
    ├── t02_category_channel.csv
    ├── t03_pivot_month_category.csv
    ├── t04_crosstab_channel_payment.csv
    ├── t05_line_share_of_category.csv
    ├── t06_monthly_growth.csv
    ├── t07_top3_products_per_category.csv
    ├── t08_city_distinct_counts.csv
    ├── t09_payment_method_agg.csv
    └── t10_pareto_products.csv
```

That is 21 files in the tree above. With the `.gitignore` file at the root, which covers Python
caches, database files, and virtual environments, the folder holds 22 files in total.

The project is published at https://github.com/mhkh-stock/mini19-python-pandas-groupby-pivot

I built it to learn the grouping tools by using them on questions a store owner would really ask,
and to prove the answers twice. The data is invented. The method is the part I stand behind.
