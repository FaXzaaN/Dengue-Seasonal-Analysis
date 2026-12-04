# Seasonal Patterns in Dengue Cases and Climate: Iquitos and San Juan

A statistics course project (Estimation Theory, BS Statistics, University of Gujrat) studying how weekly dengue cases relate to season and climate in two cities with different climates: Iquitos (Peru) and San Juan (Puerto Rico).

**Full report:** [Read the report (PDF)]([Dengue Seasonal Analysis].pdf)

## Research question
Do dengue cases follow a seasonal pattern, and do rainfall, temperature and humidity stay associated with cases once season is taken into account?

## Data
- Weekly dengue case counts and climate measurements (rainfall, average, minimum and maximum temperature, humidity).
- 1,456 weekly records: Iquitos (July 2000 to June 2010, 520 weeks) and San Juan (April 1990 to April 2008, 936 weeks).
- Secondary, aggregated data with no individual patient information.
- Source: Weekly dataset supplied for the course project (original source to be confirmed)

## Methods
- Descriptive statistics, correlations, and yearly and seasonal summaries
- Poisson regression as a baseline for count data
- Negative binomial regression with seasonal and trend terms, because the case counts were overdispersed
- Lag analysis of 0 to 8 weeks between climate and cases
- Robust (Newey-West) standard errors
- Tools: IBM SPSS Statistics, Python (pandas, NumPy, SciPy, statsmodels, matplotlib)

## Key findings
- Dengue cases follow a strong yearly cycle in both cities. Cases peak around December to February in Iquitos and September to November in San Juan.
- Simple correlations with climate look stronger than they are, because climate and dengue share the same seasonal cycle.
- After adjusting for season, only temperature in San Juan stayed significant: about 21% more expected weekly cases per 1 °C. Rainfall and humidity did not.

## Limitations
- Only two cities, and reported (not true) case counts.
- The model uses no information on past cases, and its residuals remain autocorrelated.
- The data are observational, so the results show associations, not causes.
- Factors such as human movement, vector control and population immunity were not in the dataset.

## Author
Faizan Iqbal, BS Statistics student, University of Gujrat
[LinkedIn]([www.linkedin.com/in/faizan-iqbal-677077422])
