# What Sells? Video Game Sales Analysis (1980–2018)

An exploratory data analysis of 64,000+ video game releases, looking at which genres sell the most, where in the world they sell, whether critic scores matter, and how the Call of Duty franchise has performed over time.

Built in Python with pandas, NumPy and matplotlib as my final project for PIC 16A (Python with Applications) at UCLA, Fall 2026.

## Key findings

- **Shooters took over:** shooters grew from about 5% of copies sold in 2000 to 30% in 2016, matching Call of Duty's peak years.
- **Japan plays differently:** shooters sell only ~3% of their copies in Japan, compared with ~30% for role-playing games.
- **Reviews help, but not always:** games scoring 9–10 sell a median of 1.2M copies, about 4× more than games scoring 7–8, even though the overall correlation is weak (r = 0.28).
- **Call of Duty peaked in 2010–2015:** Black Ops (2010) and Modern Warfare 3 (2011) each sold about 31M copies.
- **PlayStation vs. Xbox:** Call of Duty's PlayStation share went from 46% in the PS3/Xbox 360 era to 65% in the PS4/Xbox One era.

## Data

[Video Game Sales 2024](https://www.kaggle.com/datasets/asaniczka/video-game-sales-2024) by asaniczka on Kaggle, scraped from VGChartz. Each row is one game released on one console; sales are in millions of copies, split by region.

**Limitation:** VGChartz sales tracking stops after 2018 (under 3% of 2019 games have sales data, and none from 2021 on), so the sales analysis covers games released up to 2018. PS5-era games and some franchises, like The Last of Us, have no sales data.

## How to run

1. Download `vgchartz-2024.csv` from the Kaggle link above.
2. Put it in the same folder as `Final_Project.ipynb`.
3. Open the notebook in Jupyter and run all cells.

Requires Python 3 with `pandas`, `numpy` and `matplotlib`.

## Questions explored

1. Which genres sell the most, and has that changed over time?
2. Which Call of Duty game sold the most, and when did the series peak?
3. Where in the world do different genres (and franchises) sell?
4. Do games with higher critic scores sell more?
5. Did Call of Duty sell better on PlayStation or Xbox?
