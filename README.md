# 🗺 Eric's Portfolio
 
Welcome to my portfolio! Here you'll find a summary of my data, business and design projects.
 
## 📚 Table of Contents
- [Data Projects](#data-projects)
- [Business Cases](#business-cases)
- [Design Projects](#design-projects)
- [Contact](#contact)
 
***
 
# Data Projects
 
| Project Link | Completion Date | Tools | Project Description |
|---|---|---|---|
| 📈 [R&D Spending and Revenue Growth in Big Tech](https://github.com/EricChen-repo/tech-rd-revenue-growth) | December 2026 | MySQL, Python, REST API | Pulled 10-K filings for 20 large-cap tech companies (FY2020-2025) from the SEC EDGAR API, loaded them into a SQL database and analyzed them in Python (pandas, plotnine). Compared R&D and SG&A intensity across companies and years, then benchmarked Amazon against the sample average. Found only a weak positive link between R&D intensity and next-year revenue growth (r ≈ 0.25, 78 company-years), so R&D spending alone doesn't explain growth. Amazon's R&D-to-revenue ratio grew about twice as fast as its peers' (about 6.6% vs 3.2% a year). |
| 🩺 [Medi-Cal Expansion and Cervical Cancer Screening](https://github.com/EricChen-repo/asri-case-study) | August 2026 | R, California health data | Studied screening trends in Medi-Cal health plans with a 5-person research team. Average rates rose from 52% in 2015 to 61% in 2019, then fell to 55% by 2023. |
| 🏀 [NBA Player Efficiency in the Positionless Era](https://github.com/EricChen-repo/nba-efficiency) | June 2026 | R (tidyverse, caret, ggplot2), Basketball Reference | Analyzed five seasons of NBA per-game stats (845 players) to test whether traditional positions still describe how players produce. Used PCA, position-specific stepwise regression with 10-fold cross-validation, logistic regression and k-means clustering. Found that centers and point guards are statistically distinct while forwards and shooting guards overlap heavily, supporting the "positionless basketball" idea. |
| 📊 [Cultural Significance of the iPhone](https://github.com/EricChen-repo/iphone-google-trends/tree/main) | March 2026 | R (forecast, broom, knitr), Google Trends | Analyzed 19 years of monthly Google Trends search interest in "iPhone" (2007-2026) to see how its cultural relevance has changed. Removed trend and seasonality with classical decomposition and differencing, fitted an AR(2) model chosen with ACF/PACF plots and AIC, and used spectral analysis (Daniell-smoothed periodogram) to confirm a persistent annual cycle tied to September releases. Forecast search interest 36 months ahead and documented the model's limits. |


***
 
# Business Cases
 
| Project Link | Completion Date | Focus Area | Project Description | Outcome |
|---|---|---|---|---|
| 🌍 [International Diversification: Innocents Abroad Case Study](https://github.com/EricChen-repo/innocents-abroad) | December 2026 | International finance, portfolio analysis | Tested whether a U.S. investor benefits from investing abroad using a Harvard Business School case dataset of 8 countries' stock markets (1990-2013) plus the S&P 500, MSCI EAFE and MSCI EM. Compared dollar returns and volatility, measured cross-market correlations, split returns into local-market and currency effects, and built minimum-variance and Sharpe-optimal S&P 500/EAFE portfolios across three periods. Group project. | Found that currency risk erased nearly all of EM's 13.5-point local-currency edge (+0.49% in dollars), and that adding about 35% EAFE cut volatility by only about 0.6 points (18.50% to 17.87%) for 1.2 points of lost return, with no benefit in 2002-2013. |
| 💸 [Zelle Group Split: A Business Case for Bill Splitting](https://github.com/EricChen-repo/zelle-pm-case) | June 2026 | Product strategy, user research, financial modeling | Proposed a redesigned bill-splitting feature for Zelle after surveying 32 UC Davis students about how they split costs. Built a competitor comparison, a persona, wireframes and mockups, a three-scenario revenue model, a cost estimate, adoption KPIs and a 13-month rollout plan. Group project. | Base case returns about 290% ROI by the end of year two on a $4.9M build cost (about 33% in the worst case), with a target of 15% more transaction volume. |
| 🏠 [Airbnb Holiday Campaign: Your Getaway, Your Way](https://github.com/EricChen-repo/airbnb-case-comp) | November 2025 | Marketing strategy, campaign planning, financial analysis | Designed a holiday marketing campaign for Airbnb after reviewing its past holiday ads and defining target audiences. Proposed social media storytelling, free pop-up experiences and out-of-home ads on a $90M budget, with KPIs, a four-phase timeline and a risk plan. Group project. | Projected a 687% return on marketing investment, lifting Q4 revenue from a $2.83B base case to $3.54B, plus brand lift targets of 6-8% awareness and 10-15% purchase intent. |
 
# Design Projects
Project Link | Completion Date | Tools | Project Description
|---|---|---|---|
| 🖼️ [Gallery: A Memory Collection Platform](https://github.com/EricChen-repo/gallery-case-study) | November 2026 | Figma, survey research | Designed a memory collection app with a team of 4, informed by a 24-response survey and tested with 5 users. [Try the prototype](https://www.figma.com/proto/k1JMDVB9FyJfr52SqjnKCg/Team--1-D.I-Fall-Fellowship?node-id=54-9). |
| 🤝 [Clubly: Know Before You Go](https://github.com/EricChen-repo/clubly-case-study) | Fall 2026 | User interviews, product design | Practice case study. Interviewed 8 UC Davis students about joining clubs and designed an RSVP and event preview concept to help them decide whether to attend. |
***

# Contact
 
- 💼 [LinkedIn](https://www.linkedin.com/in/ericchen23)
