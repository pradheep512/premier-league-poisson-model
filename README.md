# Premier League Match Prediction Using Poisson Regression

A quantitative football forecasting project using historical Premier League results, recent team performance, and statistical modelling to estimate match outcomes.

The model predicts expected goals, calculates win/draw/loss probabilities, and converts these estimates into theoretical fair decimal odds.

**Key research result:** Across 491 out-of-sample match predictions, the team-form Poisson model achieved lower log loss and Brier scores than two simple forecasting baselines.

## Project Overview

Football match outcomes are inherently uncertain. Rather than predicting a single winner with certainty, this project uses probabilistic modelling to estimate the likelihood of different outcomes.

The model combines historical Premier League results with current-season performance to capture both long-term team strength and recent form.

**Research Objective:** Investigate whether historical team performance and recent form can generate informative, well-calibrated match outcome probabilities that outperform simple statistical benchmarks.

The project consists of two components:

1. **Match Prediction:** Estimate expected goals, outcome probabilities, and fair decimal odds for selected Premier League fixtures.
2. **Model Backtesting:** Evaluate predictive performance using historical walk-forward testing, benchmark comparisons, and probability calibration.

## Data Sources

### Historical Premier League Data (2021/22–2025/26)

Historical match results are obtained from [Football-Data.co.uk](https://www.football-data.co.uk/).

The dataset includes:

- Home and away teams
- Full-time goals scored
- Full-time match results
- Match dates

### Current Season Data (2026/27)

Current-season match results are reconstructed from the [PL Catalogue GitHub repository](https://github.com/oladeeayo/pl-catalogue).

Although the original dataset contains player-level observations, this project uses the records to reconstruct team-level match results.

The model does not directly incorporate individual player statistics.

The prediction notebook attempts to retrieve updated current-season data when executed. If downloading fails, it can use a locally cached CSV, with a warning that the data may be outdated.

## Methodology

### 1. Data Processing

Historical and current-season datasets are cleaned and standardized into a consistent match-level format.

The data processing pipeline:

- Standardizes team names across datasets
- Reconstructs current-season fixtures
- Removes incomplete match results
- Checks match-level data consistency
- Orders historical observations chronologically

### 2. Feature Engineering

The model constructs pre-match features based on historical team performance.

These include:

- Recent goals scored and conceded
- Historical attacking and defensive performance
- Home and away performance
- Exponentially weighted recent form

Recent observations receive greater emphasis while older matches provide information about longer-term team strength.

Features are calculated using historical information available before the match being predicted.

### 3. Poisson Regression

The model estimates the expected number of goals scored by each team using regularized Poisson regression.

The goal distributions are:

- **Home goals: Gₕ ~ Poisson(λₕ)**
- **Away goals: Gₐ ~ Poisson(λₐ)**

Where:

- **λₕ** = Expected home goals
- **λₐ** = Expected away goals
- **Gₕ** = Actual home goals
- **Gₐ** = Actual away goals

The regression model uses a logarithmic link function:

**log(λ) = β₀ + β₁X₁ + β₂X₂ + ... + βₖXₖ**

Here, X represents a pre-match feature and β represents its estimated coefficient.

Regularization reduces sensitivity to noisy historical observations and helps control overfitting.

### 4. Match Outcome Probabilities

Assuming independent Poisson goal counts, the difference between home and away goals follows a Skellam distribution.

**Gₕ − Gₐ ~ Skellam(λₕ, λₐ)**

The model calculates three possible outcomes.

**Home Win**

P(Home Win) = P(Gₕ > Gₐ)

**Draw**

P(Draw) = P(Gₕ = Gₐ)

**Away Win**

P(Away Win) = P(Gₕ < Gₐ)

The three probabilities sum to 1.

### 5. Fair Decimal Odds

Predicted probabilities are converted into theoretical fair decimal odds.

**Fair Odds = 1 / P(Outcome)**

For example, if a team has a 50% predicted probability of winning:

**Fair Odds = 1 / 0.50 = 2.00**

These are model-implied fair odds without bookmaker margins.

## Model Backtesting

To evaluate predictive performance, the model was tested on historical Premier League matches using a chronological walk-forward framework.

The backtesting process:

1. Trains the model using historical match information.
2. Generates predictions for subsequent matches.
3. Compares predicted probabilities against actual outcomes.
4. Repeats the process across evaluation periods.
5. Compares performance against simpler statistical baselines.

### Benchmark Models

Three forecasting approaches were evaluated:

- **Team-form Poisson:** Regularized Poisson regression incorporating historical team performance and recent form.
- **Constant-goals Poisson:** A simpler model based on historical average home and away goals.
- **Empirical outcome frequencies:** A baseline using historical home-win, draw, and away-win frequencies.

### Backtesting Results — 2025/26

Evaluated on 380 Premier League matches.

| Model | Accuracy | Log Loss | Brier Score |
|---|---:|---:|---:|
| **Team-form Poisson** | **48.42%** | **1.0338** | **0.6215** |
| Constant-goals Poisson | 42.63% | 1.0821 | 0.6550 |
| Empirical outcome frequencies | 42.63% | 1.0840 | 0.6560 |

The team-form Poisson model achieved approximately:

- **5.79 percentage points higher accuracy** than the constant-goals baseline.
- **4.47% lower log loss** than the constant-goals baseline.
- **5.10% lower Brier score** than the constant-goals baseline.

### Backtesting Results — 2026/27

Evaluated on 111 matches available in the backtesting dataset.

| Model | Accuracy | Log Loss | Brier Score |
|---|---:|---:|---:|
| **Team-form Poisson** | **41.44%** | **1.0641** | **0.6438** |
| Constant-goals Poisson | 40.54% | 1.0924 | 0.6620 |
| Empirical outcome frequencies | 40.54% | 1.0937 | 0.6627 |

The team-form Poisson model continued to outperform both baselines on log loss and Brier score, although the improvement in classification accuracy was smaller.

### Overall Findings

Across the two evaluation periods:

- **491 matches** were evaluated.
- The team-form model achieved lower log loss than both baselines in each period.
- The team-form model achieved lower Brier scores than both baselines in each period.
- Improvements in classification accuracy varied between seasons.

These results provide preliminary evidence that recent team performance contains useful predictive information beyond league-average scoring rates and historical outcome frequencies.

However, outperforming simple baselines does not establish superiority over bookmaker probabilities or more sophisticated forecasting models.

## Probability Calibration Analysis

In addition to prediction accuracy, the project evaluates whether forecast probabilities correspond to observed outcome frequencies.

For example, among matches assigned a 70% home-win probability, a well-calibrated model should observe home wins approximately 70% of the time over a sufficiently large sample.

### Calibration Methodology

Predictions were grouped into probability intervals.

For each interval, the analysis compared:

- Average predicted probability
- Observed outcome frequency
- Number of matches in the interval

Calibration was evaluated separately for home wins, draws, and away wins.

### Expected Calibration Error (ECE)

Expected Calibration Error measures the weighted average absolute difference between predicted probabilities and observed outcome frequencies across probability bins.

Lower values indicate closer agreement between predicted and observed frequencies under the chosen binning method.

### Calibration Results

Evaluated across 491 historical matches.

| Outcome | Observations | ECE | Percentage |
|---|---:|---:|---:|
| Away Win | 491 | 0.0408 | 4.08% |
| Home Win | 491 | 0.0430 | 4.30% |
| Draw | 491 | 0.0447 | 4.47% |

### Interpretation

The calibration analysis suggests that predicted probabilities are reasonably aligned with observed frequencies across the evaluated matches.

Key observations:

- Home-win probabilities generally follow the ideal calibration line.
- Draw probabilities are concentrated within a relatively narrow range.
- Some higher away-win probability groups show signs of overconfidence.
- All three outcomes have ECE values of approximately 4–4.5 percentage points.

These findings are descriptive rather than definitive. ECE is sensitive to probability-bin selection and sample size, and uncertainty estimates have not yet been established.

## Evaluation Metrics

| Metric | Description | Preferred Direction |
|---|---|---|
| Classification Accuracy | Percentage of correctly predicted match outcomes | Higher |
| Log Loss | Penalizes inaccurate probability assignments | Lower |
| Brier Score | Measures squared error across outcome probabilities | Lower |
| Goals MAE | Average absolute difference between predicted and actual goals | Lower |
| Expected Calibration Error | Measures probability calibration across bins | Lower |

Log loss and Brier score are emphasized because the project's primary objective is probabilistic forecasting rather than simply selecting the most likely winner.

## Example Prediction

The following output was generated during development for an Arsenal home match against Tottenham.

### Arsenal vs Tottenham

| Metric | Arsenal | Tottenham |
|---|---:|---:|
| Expected Goals | 2.501 | 0.786 |
| Win Probability | 74.77% | 9.65% |
| Fair Decimal Odds | 1.34 | 10.36 |

**Draw Probability:** 15.59%

**Draw Fair Odds:** 6.41

**Most Likely Outcome:** Arsenal Win

These figures illustrate the model's output and are not a verified forecast for a specific upcoming fixture.

## Technologies Used

| Technology | Application |
|---|---|
| Python | Statistical modelling and data processing |
| pandas | Data cleaning and feature engineering |
| NumPy | Numerical computations |
| SciPy | Poisson and Skellam distributions |
| scikit-learn | Regularized Poisson regression and model evaluation |
| Matplotlib | Calibration and model-performance visualizations |
| Jupyter Notebook | Interactive analysis and predictions |

## Running the Project

### 1. Clone the Repository

Clone this repository to your local machine:

```bash
git clone https://github.com/pradheep512/premier-league-poisson-model.git
```

Navigate into the project folder:

```bash
cd premier-league-poisson-model
```

### 2. Install Dependencies

Install the required Python libraries:

```bash
pip install pandas numpy scipy scikit-learn matplotlib jupyter
```

### 3. Open the Prediction Notebook

Open the Premier League prediction notebook in VS Code or JupyterLab.

The notebook attempts to download current-season data from GitHub. If the download fails, a local `player_data.csv` file may be used as a fallback.

Run the notebook cells sequentially to load data, construct features, and train the prediction model.

### 4. Generate Predictions

The notebook supports interactive team selection.

Example:

```text
Enter HOME team: Arsenal
Enter AWAY team: Spurs
```

The model returns:

- Expected goals for both teams
- Home-win probability
- Draw probability
- Away-win probability
- Theoretical fair decimal odds
- Most likely match outcome
- Five most likely scorelines

### 5. Run the Backtesting Notebook

Open `02_Model_Backtesting.ipynb` and run the cells sequentially.

The notebook evaluates historical match predictions and generates model-comparison metrics and calibration visualizations.

Backtesting outputs can be used to assess predictive performance and investigate weaknesses in the model.

## Model Limitations

1. **Independent Goal Distributions:** Home and away goals are assumed to follow conditionally independent Poisson distributions.

2. **Player Availability:** Injuries, suspensions, and confirmed starting lineups are not directly incorporated.

3. **Data Freshness:** Predictions depend on the latest successfully retrieved or cached match results.

4. **Promoted Teams:** Teams with limited Premier League history may have less reliable estimates.

5. **Calibration Uncertainty:** Calibration results depend on binning choices and sample size.

6. **Changing Team Strength:** Transfers, managerial changes, and tactical adjustments may reduce the predictive relevance of historical performance.

7. **Benchmark Strength:** The model has been compared with simple statistical baselines, but not yet comprehensively evaluated against historical bookmaker probabilities.

8. **Statistical Significance:** Confidence intervals for the observed forecasting improvements have not yet been established.

## Future Improvements

Potential research extensions include:

- Paired bootstrap confidence intervals for forecasting improvements
- More extensive walk-forward testing across historical seasons
- Comparison with historical bookmaker-implied probabilities
- Team-level expected goals (xG) and expected goals against (xGA)
- Stronger opponent-strength adjustments
- Dixon–Coles and bivariate Poisson goal models
- Dynamic team-strength ratings
- Probability recalibration where supported by validation evidence
- Injury and lineup adjustments

## Disclaimer

This project is intended for educational purposes and quantitative research.

Model-generated probabilities and fair odds are statistical estimates, not guaranteed outcomes or validated betting recommendations.
