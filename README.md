# Does the 10 a.m. entry window hold up?

I manually journaled 918 historical trades from January 2022 through December 2024. I used Python and pandas to test whether trades entered at 10 a.m. Eastern averaged more realized R than the 8 a.m. and noon trades pooled together. The gap was **+0.0154R per trade in 2022–2023** and **+0.0591R in 2024**. The full journal totaled **−23.12R** across all five entry windows.

## The full journal

| Trades | Wins | Losses | Flats | Win rate | Mean R/trade | Total R |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 918 | 355 | 562 | 1 | 38.67% | −0.0252 | −23.12 |

![Cumulative realized R by closing date, January 2022 to December 2024](figures/cumulative_r.png)

## Results by entry window

| Eastern entry hour | Trades | Win rate | Mean R/trade |
| --- | ---: | ---: | ---: |
| 08:00 | 278 | 39.93% | +0.0174 |
| 10:00 | 214 | 42.52% | +0.0595 |
| 12:00 | 76 | 40.79% | +0.0596 |

The three windows account for 568 trades. The 09:00 and 11:00 windows contribute the other 350 trades to the full-journal baseline and cumulative chart.

![Mean realized R for the 08:00, 10:00 and 12:00 Eastern entry windows](figures/average_r_by_window.png)

## Historical consistency

Each 08:00 and 12:00 trade receives equal weight in the pooled mean. The gap is the 10:00 mean minus the pooled mean. I used the full-precision means for subtraction and rounded the displayed values.

| Period | 10:00 trades | Pooled trades | 10:00 mean R | Pooled mean R | Gap, R/trade |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2022–2023 | 144 | 228 | +0.0834 | +0.0680 | +0.0154 |
| 2024 | 70 | 126 | +0.0103 | −0.0488 | +0.0591 |

The 10:00 mean fell in 2024. Its relative advantage grew because the pooled mean fell further. I had reviewed these windows before choosing the comparison, which limits the analysis to historical consistency. The later noon group also contains just 24 trades.

## Year-by-year charts

The annual charts use the three selected Eastern entry windows. Each cumulative line starts over in January.

| Year | Average R per trade | Cumulative R by entry window |
| --- | --- | --- |
| 2022 | [Bar chart](figures/average_r_2022.png) | [Cumulative chart](figures/cumulative_r_by_window_2022.png) |
| 2023 | [Bar chart](figures/average_r_2023.png) | [Cumulative chart](figures/cumulative_r_by_window_2023.png) |
| 2024 | [Bar chart](figures/average_r_2024.png) | [Cumulative chart](figures/cumulative_r_by_window_2024.png) |

## How results were measured

- The two private Notion exports contained 662 and 256 whole-trade records. All 918 had a usable realized result. Checking date, entry minute and side led to zero confirmed duplicate removals. Four reviewed entry clocks resolved the conflicting or ambiguous hour labels.
- One R is the initial amount risked on a trade. I divided the whole position’s recorded P&L percentage, including fees as logged, by an assumed initial risk of 1% per trade. Partial exits contribute through the whole-position result.
- Positive R counts as a win, negative R as a loss and zero as flat. The win rate includes every trade in its group, including flats.
- Dates before January 1, 2024 form the first period. January 1 onward forms the second. The assigned closing date is the entry date, which assumes same-day exits. The curve adds daily R in date order. Its unit is R.

## Run the example

1. Download or clone this repository and open its folder in VS Code with the Python and Jupyter extensions installed.
2. In the terminal for your Python environment, run `python -m pip install -r requirements.txt`.
3. Open `analysis.ipynb`, select that Python environment as the kernel and choose **Run All**.

The included `data/example_trades.csv` contains **12 fictional trades**. The example returns 5 wins, 6 losses, 1 flat and +0.60R in total. It shows how to reproduce the calculations. The tables above and the eight charts under `figures/` use the 918 private journal records. Running the notebook writes the example charts to the project root. The example covers 2023 and 2024. Its plots use axes scaled for those fictional outcomes.

To use your own journal, save a cleaned CSV with these headers and change the input path in Cell 1.

| Column | Expected value |
| --- | --- |
| `closed_on` | Closing date in YYYY-MM-DD format |
| `window_et` | Eastern entry hour, e.g. `08:00` |
| `result_r` | Realized whole-trade result in risk units, e.g. `-1.0`. Use 0 for a flat trade. |
