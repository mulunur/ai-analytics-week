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

Скопируйте блок ниже необходимое количество раз и заполните его. Проверяются только карточки между маркерами `METHOD_START` и `METHOD_END`.

<!-- METHOD_START -->

## Название метода

```yaml
name:

description: >

goal: >

use_when:
  -
  -

do_not_use_when:
  -
  -

required_data:
  -
  -

procedure:
  -
  -

checks:
  -
  -

sources:
  -
```

<!-- METHOD_END -->
