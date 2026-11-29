# Jubran and the Evening Slot: Upload Timing on YouTube Trending

An exploratory analysis of whether publish day and hour are linked to the views and engagement of US trending **Education** and **Entertainment** videos, framed as advice for a part-time creator who uploads in the evening.

**Authors:** Mohamed Adel and Ali Nadeer (pair project)
**Deliverables:** `Project_Jubran_charts.ipynb` (analysis) and `Project2_Pairwork_AliNadeer_Mohd_Adel_Youtube_TrendingDS.pdf` (20-slide summary)

---

## 1. Problem statement

**Persona.** Jubran teaches at General Assembly in the US, films Education and Entertainment videos in the evening, and uploads right after his shift. His upload day varies (Monday one week, Thursday or Sunday the next). He has never checked whether publish day or hour affects performance, so his channel may be growing more slowly than it could.

**Question.** Is upload timing linked to the performance of US Education and Entertainment videos on YouTube trending, and which day-and-hour windows would give Jubran the most views and engagement without costing him free time?

**Objectives**

1. Compare median views across publish days and hours to find higher-performing upload windows.
2. Check whether peak engagement lines up with peak views.
3. Compare timing patterns between Education and Entertainment.
4. Recommend day-and-hour windows that fit his post-shift schedule.

**Scope note.** The data covers videos that reached the trending list, not all uploads. Results describe videos that already trended and cannot be read as the effect of timing on an average upload.

---

## 2. Methodology

### Data

| Item | Detail |
|---|---|
| Input file | `youtube.csv`. The notebook does not cite its origin. |
| Raw size | 161,470 rows × 17 columns, with no missing values |
| Countries | US, Canada, Great Britain, France (`publish_country`) |
| Publish dates | 2006-07-23 to 2018-06-14 |
| Trending dates | 2017-11-14 to 2018-06-14 |
| Grain | One row per video per trending day, so a video appears on several rows |
| Key columns | `video_id`, `trending_date` (`yy.dd.mm`), `publish_date` (`dd/mm/yyyy`), `time_frame` (e.g. `17:00 to 17:59`), `published_day_of_week`, `category_id`, `tags` (pipe-separated), `views`, `likes`, `dislikes`, `comment_count` |

### Preparation

1. Dropped the `index` column and checked for nulls (none).
2. Removed 219 exact duplicate rows, leaving **161,251** rows.
3. Mapped `category_id` to names with `pd.cut` over 18 category bins. The mapping gives `Education` (id 27) and `Entertainment` (id 24).
4. Parsed `publish_date` and `trending_date` to datetimes.
5. Derived features:
   - `interactions` = likes + dislikes + comment_count
   - `publish_hour`: integer hour taken from the start of `time_frame`
   - `time_block`: Before noon (0–11), Afternoon (12–16), Evening (17–20), Late (21–23)
   - `tag_count`: number of `|`-separated tags (rows with `[none]` tags are left empty)
   - `tag_group`: 1–5, 6–10, 11–20, 21–30, 31+
   - `engagement_rate` = interactions ÷ views, per row
6. Filtered to the analysis subset, `jubran_yt`: **US, Education or Entertainment, 11,599 rows, 1,855 unique videos, 540 channels**.

### Analysis

The notebook is descriptive. It uses `groupby` and `pivot_table` aggregations plus bar, line, pie and heatmap charts. It runs no significance tests and fits no models.

- **Median, not mean.** Views are heavily right-skewed (overall mean 2.42M, median 385K, max 424M), so medians are the main statistic.
- **Whole-dataset exploration** (Mohamed and Ali's earlier sections): volume by day, category and country; median and mean views and interactions by trending date, time frame and country; views vs interactions scatter plots.
- **Jubran subset:**
  - median views and interactions by publish day and by publish hour
  - day × time-block heatmap of median views, with row counts
  - median views by time block and category
  - median views by tag-count group and category
  - median engagement rate by time block (Education only)
  - days from publish to first trending, capped at 5+ (`#NAME?` video IDs excluded)

### Tools

Python 3, pandas, NumPy, matplotlib, seaborn. `missingno` and `plotly` are imported but not used.

---

## 3. Key findings

All figures are from the notebook (US, Education + Entertainment) unless marked otherwise.

### 3.1 Publish day

| Day | Rows | Median views | Median interactions |
|---|---:|---:|---:|
| Monday | 1,974 | 513,150 | 15,203 |
| Tuesday | 2,066 | 629,403 | 18,927 |
| Wednesday | 1,937 | 529,288 | 14,215 |
| Thursday | 1,822 | 601,438 | 17,530 |
| Friday | 1,801 | 836,179 | 19,025 |
| Saturday | 889 | 696,698 | 21,782 |
| **Sunday** | 1,110 | **1,199,610** | **30,936** |

Sunday leads on both metrics, at about 2.3× Monday's median views. Sunday and Saturday also have the fewest rows.

### 3.2 Day × time block (median views)

| Day | Before noon | Afternoon | Evening (17–20) | Late (21–23) |
|---|---:|---:|---:|---:|
| Monday | 599K | 502K | 518K | 389K |
| Tuesday | 688K | 735K | 321K | 618K |
| Wednesday | 967K | 525K | 445K | 374K |
| Thursday | 517K | 583K | 713K | 691K |
| Friday | 639K | 646K | 846K | 1.45M |
| Saturday | 516K | 644K | 1.28M | 521K |
| Sunday | **2.43M** | 867K | 1.34M | 1.08M |

- Jubran's current evening slots give 518K (Mon), 713K (Thu) and 1.34M (Sun). Sunday evening is the strongest weekday-hour cell that fits his schedule.
- Sunday before noon is the highest cell overall, on 200 rows. Friday late (283 rows) comes next.
- Monday through Thursday evenings are all at or below 713K.

### 3.3 Publish hour

Hourly medians are drawn as bar charts in the notebook. The values below are the slide labels, since the notebook does not print them.

- Views peak at 9 AM (1.10M), then 7 AM (981K) and 9 PM (956K).
- Interactions peak at 7 AM (35.8K), then 9 AM (29.7K) and 9 PM (28.4K).
- 8 AM drops to 488K views, so a strong hour does not make a strong morning.

### 3.4 Category and time block (median views)

| Time block | Entertainment (rows) | Education (rows) |
|---|---:|---:|
| Before noon | 743,848 (2,637) | 200,178 (67) |
| Afternoon | 727,148 (3,450) | **485,494** (1,172) |
| Evening | 681,936 (2,686) | 420,550 (188) |
| Late | **876,320** (1,171) | 259,422 (228) |

- Education does best in the afternoon, at about 15% above evening.
- Entertainment does best late, at about 28% above evening.
- Education before-noon (67 rows) and evening (188 rows) rest on few rows.

### 3.5 Engagement rate (Education only, median)

| Before noon | Afternoon | Evening | Late |
|---:|---:|---:|---:|
| 2.9% | **4.3%** | 3.8% | 4.0% |

Education's afternoon engagement is about 48% above before noon. The notebook computes this for Education only.

### 3.6 Tag count (median views)

| Tags | 1–5 | 6–10 | 11–20 | 21–30 | 31+ |
|---|---:|---:|---:|---:|---:|
| Entertainment | 622K | **392K** | 657K | **913K** | 794K |
| Education | 401K | **307K** | 468K | 370K | **475K** |

6–10 tags is the weakest group in both categories. Above that the pattern is not monotonic: Education drops from 11–20 to 21–30 tags.

### 3.7 Time to first trend (notebook only)

38.4% of Education and 43.1% of Entertainment videos first trend one day after publishing. Education has a longer tail: 13.5% take five or more days, against 8.2% for Entertainment.

### 3.8 Where the slides and notebook differ

Where they disagree, the notebook's computed values are used above.

| Topic | Slides | Notebook |
|---|---|---|
| Counts on the day slide | "1,110 videos" (Sunday) and "1,974 videos" (Monday) | These are **rows** (video × trending day). The subset has 1,855 unique videos, so each day's unique-video count is much lower. |
| "Both categories peak in the afternoon" (slide 11) | Axis labelled "Median Views"; x-axis shows "28" in place of 18 | The chart plots the **share of each category's videos published per hour** (cells 92–93), which is upload volume, not performance. It does not support a view-count peak at 3 PM. |
| Date range | "July 2006 to June 2018" | That is the span of publish dates. Trending observations run 2017-11-14 to 2018-06-14. |
| Categories | "15+" | 18 categories are mapped. |
| Engagement chart (slide 16) | Title does not name a category | Computed for Education only. |
| Sunday 7–9 AM | Recommended as the first test | The notebook shows Sunday before noon (0–11) at 2.43M and hourly medians pooled across all days. A Sunday 7–9 AM cell is not computed. |
| Hourly values (9 AM 1.10M, etc.) | Stated on slides 9, 10 and 12 | Only charted, so they could not be checked against printed output. |

---

## 4. Recommendations

| # | Recommendation | Supporting finding |
|---|---|---|
| 1 | **Make Sunday the default upload day.** Replace Monday, which is the weakest day. | Sunday has the highest median views (1.20M) and interactions (30.9K). Monday has the lowest views (513K). |
| 2 | **Use Sunday evening as the baseline slot.** It fits his after-shift schedule. | Sunday 17–20 has a median of 1.34M views on 260 rows, against 518K for Monday evening and 713K for Thursday evening. |
| 3 | **Test Sunday before noon as an experiment.** It is the highest cell, but it needs a morning upload. Narrow to 7–9 AM only after testing. | Sunday 0–11 has a median of 2.43M views on 200 rows. The 7–9 AM narrowing is not computed in the notebook, and 8 AM is weak across all days. |
| 4 | **Education: schedule for 12:00–16:59.** | Highest block for views (485K vs 421K in the evening) and engagement (4.3% vs 3.8%). |
| 5 | **Entertainment: schedule for 21:00–23:59.** | Highest block for views (876K vs 682K in the evening). |
| 6 | **Avoid 6–10 tags.** Otherwise there is no strong tag-count rule. | Lowest median views for both categories (392K Entertainment, 307K Education). |
| 7 | **Run an 8-week fixed-slot test, then check the result.** Treat all of the above as hypotheses. | The data shows association, not cause. Row-level medians over-weight videos that stay on trending longer. Some cells are small. |

**Limitations to address next**

- Count each video once (one row per video) and re-run the medians.
- Add channel subscriber counts to separate timing from channel popularity.
- The data has no time-zone documentation, so hours may not match the audience's local time.
- Recommendations 4 and 5 fall outside an "after shift" window. Whether Jubran can schedule uploads ahead of time is an open question.

---

## 5. Reproducing the analysis

**Inputs.** Place `youtube.csv` next to the notebook. It is not included here, and the notebook does not say where it came from.

```bash
pip install pandas numpy matplotlib seaborn missingno plotly jupyter
jupyter notebook Project_Jubran_charts.ipynb
```

**Before running, note:**

- The notebook reads `pd.read_csv("./youtube.csv ")` with a **trailing space** in the path (cell 2). Remove the space, or rename the file to match.
- The saved outputs show pandas 3.x behaviour (`str` dtype, `pandas.DataFrame`). Other pandas versions were not tested.
- Cell 116 calls `display(monthly.round(0))`, but `monthly` is never defined in the notebook. It will raise a `NameError`, so delete or skip that cell. Run the other cells top to bottom, because later cells depend on `jubran_yt` and `time_block` created earlier.
- Several early cells (36, 81–82, 99–105, 121) are empty.
