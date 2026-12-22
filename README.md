# Which US hospitals readmit more patients than expected?

A Power BI analysis of the CMS Hospital Readmissions Reduction Program (HRRP) file for FY 2026, covering 3,055 hospitals and 11,720 scored results.

![National View](images/National_Tab.png)
![State-wide comaprison](images/State_Comparison.png)
![Hospital_view](images/Hospital%20_Profile%20png.png)

## Why I built this

Medicare now cuts payments to a large share of US hospitals because too many patients come back within 30 days of discharge. For FY 2026, the year this data covers, it cut payments at 2,304 hospitals, about 78% of those assessed. Under the Hospital Readmissions Reduction Program (HRRP), CMS scores hospitals on unplanned 30-day readmissions across six conditions and procedures:

- Heart attack
- Heart failure
- Pneumonia
- COPD
- Coronary artery bypass surgery
- Hip or knee replacement

## How "too many" is measured

CMS doesn't really compare raw rates. For Instance, A hospital that treats older, sicker patients will naturally see more of them return. So what CMS does is that it calculates two numbers for each hospital and condition:

- The **predicted rate** is what this hospital is likely to see with its own patients.
- The **expected rate** is what an average hospital would see with those same patients.

Dividing predicted by expected gives us the excess readmission ratio (which is more like saying "How many patients are readmitted for a particular ailment above the normal). A ratio of 1.0 means the hospital performs like an average one. Above 1.0 means more readmissions than expected. For example, a heart-failure ratio of 1.08 means the hospital's predicted rate is 8% higher than an average hospital's would be for the same patients.

A ratio above 1.0 isn't automatically a penalty. Since FY 2019, CMS has compared each hospital with the median for a peer group, not with a flat 1.0. Peer groups are based on the share of a hospital's patients who are on both Medicare and Medicaid, which mostly means low-income patients. A ratio counts toward a cut only when it is above the peer group's median and the hospital had at least 25 eligible cases. The cut applies to all of the hospital's traditional Medicare payments for inpatient stays, not only heart failure, and it is capped at 3%.

## The problem this project solves

A quality or finance leader has a limited budget for fixes like follow-up calls, medication reviews and home visits. They can't fix all six conditions at once, so this project answers the first question that budget raises: which conditions, states and hospitals push past 1.0 most often? That turns a ratio in a government file into a decision about where to look first.

## What I found

1. **Nearly half of results are worse than expected.** 48.1% sit above 1.0, yet the average ratio is only 1.002. Most results sit just below 1.0. A smaller group runs as high as 1.6 and pulls the average up.
2. **No single condition explains it.** The share worse than expected ranges only from 46.8% for pneumonia to 49.9% for bypass surgery.
3. **Hip and knee replacement is the most volatile.** It fills almost every place in both the top 20 ratios (up to 1.630) and the bottom 20 (down to 0.470). Hospitals treat fewer of these patients, and ratios built on small numbers swing more by chance.
4. **State matters far more than condition.** In New Jersey, 65.4% of 272 results are worse than expected. In Maine, it's 20.4% of 49. Small states are noisy. Wyoming has only 33 results, and filtered to a single condition its share rises above 80%.
5. **One condition can drive a hospital's whole profile.** Fairfield Medical Center in Ohio is worse than expected on five of six conditions, but four of those gaps are small. For hip or knee replacement, CMS predicts a 9.53% readmission rate against 5.85% expected. That works out to about four extra readmissions for every 100 patients.

## Data and its limits

The data is the CMS Hospital Readmissions Reduction Program hospital file for FY 2026 and covers patients discharged between July 1, 2021 and June 30, 2024. The file has 18,330 rows, one for each of 3,055 hospitals and each of the six conditions.

- **Not every row has a ratio.** CMS published a ratio for 11,720 rows. The other 6,610 are blank, and the file's footnote column gives the reason. All findings use the 11,720 scored results.
- **Most case counts are missing.** The number of discharges is blank in 55% of rows and the number of readmissions in 56%, so this report works from ratios and rates, not patient counts.
- **The file cannot show who is penalised.** CMS sets the payment cut by comparing each ratio with its peer group's median, and neither the medians nor the payment amounts are in this file.
- **Small numbers swing.** A ratio built on few patients moves further by chance, and the file gives no range of uncertainty. Read ratios for small hospitals, small states and hip or knee replacement with that in mind.
- **Maryland is included but exempt.** Maryland hospitals receive ratios, but CMS exempts them from the payment cuts under an agreement with the state.
- **Hospital names repeat.** 3,055 hospital IDs share 2,995 names, so every hospital is labelled with its name and CMS ID.
- **The data does not update.** The report is fixed on the FY 2026 file as the constant changes from the source file means that changes to the numbers can distort the analysis

## How it is built

The report is built in Power BI Desktop and saved as a Power BI Project (.pbip). This format stores the data model and report as text files, so every change I make can show up in Git.

**Cleaning in Power Query**

- Facility ID is stored as text, so IDs keep their leading zeros (010001 stays 010001).
- Text entries such as "N/A" and "Too Few to Report" are replaced with blanks, so the count and rate columns can be stored as numbers.
- Dates are read in US month-first format.
- A small lookup table turns CMS measure codes, such as READM-30-HF-HRRP, into plain condition names, such as Heart Failure.
- The file location is held in a parameter, ProjectFolder, so the report opens on any computer.

**The model**

A star schema with one fact table and two lookup tables:

- **Readmissions:** one row per hospital and condition, holding the rates and the ratio.
- **Hospital:** one row per hospital, with its name, ID and state.
- **Condition:** one row per condition.

Each lookup table filters the fact table in one direction only. All measures live in a separate _Measures table, grouped into folders:

- **Core:** Scored Results, Worse Than Expected, % Worse Than Expected and Average Ratio.
- **Comparison:** National % Worse, which uses REMOVEFILTERS(Hospital) so the national line ignores the state and hospital chosen but still follows the condition chosen.
- **Formatting:** measures that set bar colours and write titles that change with the filters.

**Design decisions**

- **Rank hospital and condition pairs, not whole hospitals.** Averaging a hospital across conditions hides its extremes, and a hospital with one bad score would outrank a hospital with five. Ranking pairs compares one score with another.
- **Show the spread, not condition averages.** Average ratios by condition differ by only 0.003, so a bar chart of them would look flat on an honest axis or exaggerated on a cut one. The distribution chart shows the real story: a long tail of high ratios.
- **Colour by status.** Green is below 1.00, amber is 1.00 to 1.05, and red is above 1.05.
- **Hospital profile waits for a choice.** The page stays blank until one hospital is picked, so national averages never appear under a single hospital's title.


## How to open it

1. Install Power BI Desktop.
2. Download this repository. Either click Code > Download ZIP on this page and unzip it, or run:

    git clone https://github.com/nkemjiokeke/hospital-readmission-penalty-analysis.git 
3. Open Readmissions.pbip in Power BI Desktop.
4. Point the report at your copy of the data. Go to Home > Transform data > Edit parameters, and set ProjectFolder to the full path of the folder you downloaded, ending with a backslash. For example: C:\Users\yourname\Downloads\hospital-readmission-penalty-analysis\
5. Click Apply changes. The report loads the CSV from the data\raw folder and all three pages fill in.

## What I would do next

- Add each peer group's median ratio, to show which hospitals sit just above their peer median, where a small improvement could remove the penalty.
- Add each hospital's Medicare payments, to estimate how much money is at stake. For a large hospital, I estimate even a 1% cut could run into millions of dollars a year.

## Sources

- [CMS: Hospital Readmissions Reduction Program](https://www.cms.gov/medicare/payment/prospective-payment-systems/acute-inpatient-pps/hospital-readmissions-reduction-program-hrrp)
- [CMS: FY 2027 HRRP payment reduction infographic](https://www.cms.gov/files/document/fy-2027-hrrp-infographic-pdf.pdf)
- [Healthcare Dive, 8 October 2026: readmission penalties for FY 2027 and FY 2026](https://www.healthcaredive.com/news/hospital-readmission-reduction-program-penalties-rise-2027-cms/832473/)