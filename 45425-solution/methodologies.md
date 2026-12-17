# Методологии

Добавьте в этот файл не менее трёх карточек методов. Каждая карточка должна находиться между маркерами `METHOD_START` и `METHOD_END`.

## Пример: CUPED

Карточка ниже показывает формат и ожидаемый уровень детализации. Она находится вне маркеров ответа, поэтому не учитывается при подсчёте методов.

```yaml
name: CUPED

description: >
  CUPED is used in randomized A/B tests to measure the effect of product
  rollouts on service metrics such as conversion, orders, revenue,
  retention, and user activity. It uses pre-experiment data to reduce
  metric noise and improve the precision of the estimated effect.

goal: >
  Reduce the variance of the treatment effect estimate and increase
  experiment sensitivity without increasing the sample size.

use_when:
  - The experiment is randomized.
  - The same units are observed before and during the experiment.
  - The pre-experiment metric is correlated with the target metric.

do_not_use_when:
  - Randomization is absent or broken.
  - The covariate is affected by the treatment.
  - Historical data is unavailable for most experimental units.
  - Network interference invalidates the A/B test design.

required_data:
  - experiment_unit_id
  - treatment_assignment
  - outcome_metric
  - pre_experiment_metric

procedure:
  - Estimate theta using the covariance between the outcome and pre-experiment metric.
  - Adjust the outcome using the pre-experiment metric.
  - Estimate the treatment effect using the adjusted outcome.
  - Compare confidence intervals before and after adjustment.

checks:
  - Validate randomization and check for sample-ratio mismatch.
  - Confirm that the covariate was measured before the rollout.
  - Check the correlation between the covariate and target metric.
  - Report confidence intervals and variance reduction.

sources:
  - https://arxiv.org/abs/2606.18750
  - https://habr.com/ru/companies/X5Tech/articles/780270/
```

## Ваш ответ

<!-- METHOD_START -->
## Factor decomposition

```yaml
name: Factor decomposition

description: >
  Factor decomposition breaks down a multiplicative target KPI (completed
  orders) into exact additive contributions of underlying funnel conversions,
  active user counts, and order frequency without leaving an unexplained residual
  term (primarily used for Case 1: Yandex Lavka).

goal: >
  Quantify the exact share of the 18% weekly order decline attributable to each
  individual component of the order formula (active users, frequency, funnel
  conversions, and cancellation rate) to isolate primary bottlenecks.

use_when:
  - A key aggregate metric experiences a sharp or sustained drop (e.g., -18% weekly orders over 6 weeks in Case 1).
  - The target metric can be expressed as an exact mathematical product of sub-metrics across product funnel stages.

do_not_use_when:
  - Key assumption violated, metric definitions or event logging rules changed mid-period, breaking mathematical identity across time.
  - Causal attribution is required under multiple overlapping interventions (factor decomposition identifies *where* the metric fell, not *why*).
  - Sub-metric denominators contain zero values without boundary handling in logarithmic weights.

required_data:
  - unit_of_observation - service_week (platform-wide and aggregated by region_id)
  - time_period - 6-week baseline pre-drop period vs. 6-week post-drop period
  - region_id
  - week_start_date
  - active_users_cnt
  - orders_per_user_rate
  - app_to_cart_conv
  - cart_to_checkout_conv
  - checkout_to_paid_conv
  - order_completion_rate
  - completed_orders_cnt

procedure:
  - Express completed orders as the multiplicative identity. Orders = active_users_cnt * orders_per_user_rate * app_to_cart_conv * cart_to_checkout_conv * checkout_to_paid_conv * order_completion_rate.
  - Compute mean weekly values for each component during the 6-week pre-drop baseline (t0) and the 6-week drop period (t1).
  - Apply additive factor decomposition (LMDI-I) to calculate each component's exact contribution. Delta_X_i = L(Orders_t1, Orders_t0) * ln(X_i,t1 / X_i,t0), where L(a, b) = (a - b) / ln(a / b).
  - Rank components by negative contribution to isolate the 1–2 primary drivers of the 18% decline.

checks:
  - Verify data quality and accounting identity. Confirm that the sum of all factor contributions equals the observed order change (-18%) with zero unexplained residual.
  - Check robustness of factor rankings by comparing results across alternative baseline windows (4-week vs. 8-week pre-drop baseline).

sources:
  - https://fin-ctrl.ru/blog/factorniy-analiz-chto-eto-i-kak-ego-provodit
```
<!-- METHOD_END -->

<!-- METHOD_START -->
## Switchback

```yaml
name: Switchback

description: >
  Switchback is an experimental design that alternates treatment (new dispatching
  algorithm) and control (baseline algorithm) across discrete time intervals
  within spatial delivery zones to measure system-wide marketplace effects
  without order-level network interference (primarily used for Case 2: Yandex
  Eda).

goal: >
  Obtain an unbiased causal estimate of the new order-batching and routing
  algorithm's impact on delivery time, cancellation rate, completed orders, and
  courier utilization under marketplace spillover effects.

use_when:
  - Order-level or courier-level randomization creates severe network interference because couriers compete for orders and alter supply-demand balance (Case 2).
  - Treatment can be toggled on and off across discrete time windows (e.g., 30-minute or 60-minute intervals) within delivery zones.

do_not_use_when:
  - Key assumption violated - carryover effects persist across adjacent time intervals (e.g., batched orders assigned at the end of a treatment window spill into the control window) without sufficient burn-in/washout buffers.
  - The intervention produces long-term user learning or permanent habit shifts that cannot revert within a single time block.
  - Switching intervals are shorter than the average order fulfillment cycle, causing severe cross-window contamination.

required_data:
  - unit_of_observation - delivery_zone_id x time_interval_30m
  - time_period like 2-week pre-experiment historical baseline + 4-week switchback experiment window
  - delivery_zone_id
  - interval_start_ts
  - treatment_algorithm_flag
  - washout_buffer_flag
  - avg_delivery_time_min
  - cancellation_rate
  - completed_orders_per_hour
  - courier_utilization_rate

procedure:
  - Select pilot delivery zones and partition each day into randomized time blocks (e.g., 60- or 90-minute blocks aligned with 30-minute telemetry intervals) stratified by peak/off-peak hours.
  - Assign treatment_algorithm_flag = 1 (new algorithm) or 0 (old algorithm) at the zone-block level and mark the first 15–30 minutes of each block as washout_buffer_flag = 1.
  - Exclude washout buffer observations and compute block-level averages for delivery time, cancellations, completed orders, and courier utilization.
  - Estimate the average treatment effect using cluster-robust standard errors grouped by delivery_zone_id and time block.

checks:
  - Verify experimental integrity and carryover assumptions - run a balance check on incoming order demand and active courier supply across treatment vs. control blocks, and test sensitivity to longer washout buffers (15 min vs. 30 min).
  - Quantify uncertainty by computing wild-cluster bootstrap 95% confidence intervals and running an A/A switchback simulation on the 2-week pre-experiment data.

sources:
  - https://habr.com/ru/companies/deliveryclub/articles/670762/
```
<!-- METHOD_END -->

<!-- METHOD_START -->
## Synthetic control

```yaml
name: Synthetic control

description: >
  Synthetic control is a quasi-experimental causal inference method that
  constructs a weighted combination of unexposed control regions matching the
  pre-rollout outcome trajectory and covariates of treated regions when
  treatment assignment is non-random (primarily used for Case 3: Yandex Market).

goal: >
  Estimate region-specific changes in orders, GMV, delivery revenue, and
  contribution margin relative to synthetic counterfactuals for the seven
  non-randomly selected regions. Interpret results as quasi-experimental
  estimates conditional on adequate pre-treatment fit; do not assume they
  generalize automatically to other regions.

use_when:
  - Treated regions were selected non-randomly based on high last-mile logistics costs and differ systematically from other regions (Case 3).
  - Pre-rollout trends and seasonality vary across regions, violating standard parallel trends assumptions, and retroactive A/B testing is impossible.

do_not_use_when:
  - Key assumption violated - treated regions fall outside the convex hull of control regions (e.g., pre-rollout trends or logistics costs are more extreme than any combination of control regions, yielding poor pre-treatment fit).
  - Control regions experience spillover effects or simultaneous pricing shocks during the post-rollout evaluation window.
  - Pre-rollout historical window is too short to reliably estimate region weights without overfitting noise.

required_data:
  - unit_of_observation like region_id x week_start_date
  - time_period like 26-week pre-rollout calibration window + 8-week post-rollout evaluation window
  - region_id
  - week_start_date
  - treated_region_flag
  - rollout_week_date
  - delivery_fee_rub
  - completed_orders_cnt
  - gmv_rub
  - delivery_revenue_rub
  - logistics_cost_per_order_rub
  - contribution_margin_rub
  - region_income_or_audience_profile
  - assortment_coverage
  - logistics_density

procedure:
  - For each treated region, define its own rollout date, pre-treatment window,
    and post-treatment evaluation window.
  - Build a donor pool that excludes regions already treated during that
    region's evaluation window; exclude donors after their own rollout.
  - Fit a separate synthetic control for each treated region. Standardize
    predictors or specify their weights so that ruble-valued metrics do not
    dominate order counts solely because of scale.
  - Calculate actual-minus-synthetic effects for each outcome and region, then
    aggregate the seven region-level effects using a pre-specified weighting
    rule.
  - Report contribution-margin effects alongside orders and delivery revenue;
    assess transferability separately by comparing treated regions' baseline
    characteristics with those of any proposed expansion regions.

checks:
  - Report pre-treatment fit for every treated region, including RMSPE relative
    to the outcome's scale, and flag regions with poor fit.
  - Run placebo tests using comparable rollout dates, evaluation windows, and
    donor eligibility rules; report how sensitive results are to donor-pool
    choices and leave-one-out checks.
  - Treat placebo results as uncertainty evidence, not proof of randomized
    assignment; only seven regions were treated.

sources:
  - https://ru.wikipedia.org/wiki/Синтетический_контроль
```
<!-- METHOD_END -->

<!-- METHOD_START -->
## Prophet

```yaml
name: Prophet

description: >
  Prophet is an additive time series forecasting model that decomposes multi-year
  daily metrics into piecewise linear trend, weekly and annual seasonality, and
  external event regressors to estimate a counterfactual baseline when a global
  rollout has no control group (primarily used for Case 4: Yandex Music).

goal: >
  Estimate how observed listening, retention, and subscription metrics differ
  from a forecast-based counterfactual that accounts for trend, seasonality,
  and recorded external events. This deviation is not, by itself, a causal
  effect of the recommendation algorithm.

use_when:
  - A feature or algorithm was launched simultaneously to 100% of users on a single day with no holdout control group (Case 4).
  - Rich daily historical data (18 months) and a calendar of confounding events (releases, holidays, marketing campaigns) are available.

do_not_use_when:
  - Key assumption violated - unrecorded confounding events occurred on or after the launch date that are missing from the external regressor calendar.
  - Historical seasonal patterns are non-stationary due to major platform shifts over the past 18 months.
  - Post-launch evaluation horizon extends too far into the future where trend extrapolation variance becomes excessively wide.
  - Causal attribution is required but the launch coincides with campaigns, releases, or other changes whose effects cannot be estimated separately from pre-launch data or a suitable comparison series.

required_data:
  - unit_of_observation like platform_day
  - time_period like 510 pre-launch training days (~17 months) + 30 post-launch evaluation days (18 months total)
  - event_date
  - avg_listening_time_min
  - tracks_played_per_user
  - day7_retention_rate
  - paid_subscription_conv
  - major_release_flag
  - marketing_campaign_flag
  - public_holiday_flag

procedure:
  - Prepare the 18-month daily time series and encode major_release_flag, marketing_campaign_flag, and public_holiday_flag as external regressors.
  - Train the Prophet model exclusively on pre-launch data with weekly and yearly seasonality enabled.
  - Forecast the 30-day post-launch period using only external regressors whose effects can be estimated from pre-launch data; document events with no comparable historical variation.
  - Report observed-minus-forecast differences and prediction intervals as deviations from the modeled baseline, not as causal lift attributable to the algorithm.
  - If causal attribution is required, use a suitable comparison series or controlled interrupted time-series design when available; otherwise state that the algorithm's effect cannot be isolated from concurrent events.

checks:
  - Use rolling-origin backtests with the same 30-day horizon and report
    forecast error and prediction-interval coverage.
  - Test sensitivity to the training window, annual seasonality, changepoints,
    and external regressors; 18 months of history provides limited evidence
    for annual patterns.
  - Compare the forecast with a seasonal-naive baseline and avoid treating
    actuals outside a prediction interval as a causal significance test.

sources:
  - https://habr.com/ru/companies/tuturu/articles/959408/
  - http://www.machinelearning.ru/wiki/index.php?title=Prophet
```
<!-- METHOD_END -->

<!-- METHOD_START -->
##  Regression analysis

```yaml
name: Regression analysis

description: >
  Regression analysis (local linear and two-stage least squares / instrumental
  variable regression around a threshold) estimates the causal effect of
  mentoring support on course completion and retention when eligibility is
  determined by a 60-point diagnostic score cutoff with imperfect compliance
  (primarily used for Case 5: Yandex Practicum).

goal: >
  Measure whether additional mentor support increases course completion and
  student retention for students near the 60-point diagnostic threshold,
  eliminating selection bias from baseline student preparedness.

use_when:
  - Program assignment follows a known cutoff rule (diagnostic score < 60 points), creating a local discontinuity (Case 5).
  - Imperfect compliance exists - some eligible students below 60 decline support, while some students above 60 receive support via curator exceptions.

do_not_use_when:
  - Key assumption violated - students or curators manipulate diagnostic scores around the 60-point cutoff (violating continuity of running variable density at the threshold).
  - Exclusion restriction fails - crossing the 60-point diagnostic score triggers other mandatory curriculum changes besides mentor support.
  - Sample size within the local bandwidth around 60 points is too small to detect meaningful completion lift.

required_data:
  - unit_of_observation like student_id
  - time_period like full cohort lifecycle from diagnostic test through course completion deadline
  - student_id
  - diagnostic_score
  - below_cutoff_60_flag
  - support_assigned_flag
  - support_used_flag
  - course_completed_flag
  - module_retention_rate
  - prior_experience_level

procedure:
  - Restrict the sample to students within an optimal bandwidth around the 60-point diagnostic score threshold (e.g., 45 to 75 points) and center the running variable at zero (score_centered = diagnostic_score - 60).
  - Estimate a first-stage regression predicting actual support_used_flag from the threshold instrument below_cutoff_60_flag, score_centered, interaction terms, and student baseline covariates.
  - Estimate a second-stage local linear regression predicting course_completed_flag and module_retention_rate using predicted support usage to obtain the Local Average Treatment Effect (LATE) for compliers.
  - Compare LATE estimates with Intent-to-Treat (ITT) estimates of simply offering support below 60 points.

checks:
  - Verify threshold continuity assumptions via a McCrary density test at 60 points (confirming no score manipulation) and check covariate smoothness across the cutoff.
  - Assess robustness and uncertainty by testing multiple bandwidth windows (+/- 5, +/- 10, +/- 15 points), running placebo cutoffs (e.g., at 50 and 70 points), and reporting heteroskedasticity-robust 95% confidence intervals.

sources:
  - https://blog.karpov.courses/regressionnyj-analiz-chto-eto-takoe-prostymi-slovami-primery-modeli-i-zadachi-regressii/
  - https://habr.com/ru/companies/otus/articles/485972/
```
<!-- METHOD_END -->

<!-- METHOD_START -->

## Segment analysis
```yaml
name: Segment analysis

description: >
  Segment analysis slices target KPIs and estimated treatment effects across
  Geography, Cohorts, User type, and Acquisition channel to uncover
  heterogeneous responses across subpopulations (used across Case 1, Case 3,
  and Case 5).

goal: >
  Identify which specific geographic regions, user cohorts, acquisition channels,
  or student profiles drive aggregate metric drops or exhibit strong positive
  treatment responses to guide targeted rollouts.

use_when:
  - Aggregate metric changes or pricing/support effects vary across territories and user groups (e.g., asynchronous regional drops in Case 1, regional price elasticity in Case 3, student baseline skill in Case 5).
  - Decision-makers need to tailor rollouts or budget allocation to high-response segments rather than applying a uniform policy.

do_not_use_when:
  - Key assumption violated - segment definitions or attribution rules changed during the observation window, causing artificial shifts across slices.
  - Over-segmentation creates micro-slices with sparse observations where random noise masks true differences.
  - Simpson's paradox distorts slice-level comparisons when segment composition shifts rapidly without weighting.

required_data:
  - unit_of_observation like segment_slice (region_id x user_type x cohort_week x acquisition_channel)
  - time_period like pre-change baseline window vs. post-change evaluation window
  - region_id
  - cohort_week
  - user_type
  - acquisition_channel
  - baseline_skill_tier
  - target_kpi_value
  - segment_volume_cnt

procedure:
  - Define orthogonal segmentation axes aligned with business levers (Geography and Acquisition channel in Case 1; regional income/logistics density in Case 3; baseline skill tier in Case 5).
  - Compute baseline metrics, post-change metrics, and causal effect estimates separately within each segment slice.
  - Weight segment-level deltas by segment volume share to quantify each slice's contribution to the overall service outcome.
  - Classify segments into high-gain/high-risk priority groups for targeted action.

checks:
  - Verify data quality by auditing segment classification stability over time and excluding slices below minimum sample size thresholds (n < 300 units).
  - Account for multiple-testing uncertainty by applying Benjamini-Hochberg false discovery rate (FDR) correction and reporting 95% confidence intervals per segment.

sources:
  - https://www.hse.ru/data/876/170/1241/segmentation.pdf
  - https://ru.wikipedia.org/wiki/Сегментация_рынка
  ```
<!-- METHOD_END -->

<!-- METHOD_START -->

## Unit economics
```yaml
name: Unit economics

description: >
  Unit economics evaluates the financial viability of product, pricing, and
  operational decisions by modeling Revenue, Costs, and EBITDA per unit (order,
  user, or student) before and after an intervention (used across Case 1, Case 3,
  and Case 5).

goal: >
  Determine whether proposed decisions—such as scaling regional delivery fee
  increases (Case 3), funding order recovery levers (Case 1), or hiring
  additional mentors (Case 5)—improve net contribution margin and EBITDA.

use_when:
  - Causal or forecasting models have estimated volume and conversion changes, but revenue gains may be offset by higher operational, logistics, or staffing costs (Cases 1, 3, 5).
  - Management must decide whether to scale, modify, or stop a program based on net profitability rather than top-line volume alone.

do_not_use_when:
  - Key assumption violated - variable cost allocation (last-mile delivery cost, mentor hourly cost, or customer acquisition cost) is inaccurate or omits marginal capacity step-ups.
  - Causal volume/conversion inputs are unavailable or statistically indistinguishable from zero.
  - Strategic regulatory or critical safety requirements dictate the decision regardless of unit profitability.

required_data:
  - unit_of_observation like unit_transaction (order_id in Cases 1 & 3; student_id in Case 5) x region_id
  - time_period like post-rollout evaluation window and projected 6-month LTV horizon
  - region_id
  - completed_orders_cnt
  - avg_order_value_rub
  - delivery_revenue_rub
  - cogs_and_logistics_cost_rub
  - mentor_support_cost_per_student_rub
  - tuition_revenue_per_student_rub
  - gross_margin_rub
  - ebitda_impact_rub

procedure:
  - Construct the unit contribution margin formula for each case, e.g., in Case 3, Net Margin = (Orders_post * (AOV * TakeRate + Delivery_Fee - Last_Mile_Cost)); in Case 5, Net Margin = (Completion_Lift * Tuition_Margin - Mentor_Hours * Hourly_Rate).
  - Populate the model with causal volume and conversion estimates from upstream analyses (Synthetic control, DiD, or Regression).
  - Compare total regional or cohort EBITDA before vs. after the intervention to check whether price or retention gains outweigh lost orders or staffing costs.
  - Formulate the final scale, modify, or rollback recommendation based on net EBITDA impact.

checks:
  - Audit data quality and cost assumptions - verify that marginal fulfillment/mentor costs reflect peak-load rates rather than understated historical averages.
  - Perform break-even sensitivity analysis by varying key parameters (order elasticity, last-mile cost, or mentor utilization) by +/- 20% to identify the threshold where EBITDA turns negative.

sources:
  - https://practicum.yandex.ru/blog/chto-takoe-yunit-ekonomika-kak-schitat/
  - https://online.hse.ru/blog/statyi/perevod-s-professionalnogo/junit-jekonomika-kak-rasschitat-vybrat-metriki-i-uluchshit-pokazateli
  - https://habr.com/ru/articles/823626/
```
<!-- METHOD_END -->