# Trade journal analysis


I manually logged 918 trades in Notion from 2022 through 2024. I wanted to see how my results changed depending on when I entered a trade, especially at 10 a.m. compared with 8 a.m. and noon. I purposefully left out the 9 a.m. and 11 a.m. time windows because they performed horribly compared to the other time windows. One R is the amount I risked on a trade. Across all 918 trades, my win rate was 38.67% and my total was −23.12R. My notebook has win-rate, cumulative R, average R, and much more for each time window in each year. 

An extremely brief description of my trading strategy: I look for price to sweep the high or low of the Asian session, the London session, or the previous day. I enter after a 1-minute break of structure in the opposite direction and place my stop just beyond the sweep. Every trade was taken on NQ futures. Every trade is also back-tested, not taken live.

My [notebook](analysis.ipynb) has the code, tables and charts. The two [original exports](data/raw) and the [cleaned dataset](data/trades_clean.csv) are included.

I know my raw dataset has many more variables tracked other than just the "hour trade was taken" variable. This notebook is to only compare performance between time windows, not any other variable (except for performance variables, such as average RR and cumulative RR).

To run it, open the project folder in VS Code, install the dependencies with `python -m pip install -r requirements.txt`, then open `analysis.ipynb`, select that Python kernel and click **Run All**.
