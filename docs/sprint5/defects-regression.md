# Регресійний дефект v2 — Спринт 5 (S5-13)

# BUG-021: Регресія v2 — доставка для суми 1500,00 грн нараховує 120,00 грн замість 0,00 грн (BL-60)

**Severity:** Major   **Priority:** P2   **Status:** Open
**Linked:** unit test `DiscountCalculatorTest#shippingFee_boundaries(String, String)[2]` (результат на v1: `passed`); requirement BL-60; GitHub Issue #81 (мітка `module`)

### Description
Згідно з вимогою BL-60 («не менша за 1500»), при сумі замовлення після застосування знижок **від 1500,00 грн включно** вартість доставки має становити **0,00 грн** (безкоштовна доставка), а при сумі менше 1500,00 грн — 120,00 грн.
У попередній версії модуля (v1, 1.0.0) межове значення **1500,00 грн** оброблялося коректно: тест `DiscountCalculatorTest#shippingFee_boundaries(String, String)[2]` мав статус `passed`. У версії v2 (2.0.0) для межової суми `1500.00` метод розрахунку вартості доставки повертає `120.00` замість `0.00` (перехід `passed → failed`, регресія v2). Технічна причина: у v2 в методі `DiscountCalculator.shippingFee` порівняння `>= 0` змінено на `> 0`.
Severity Major: порушено бізнес-правило BL-60 на межовому значенні порогу безкоштовної доставки. Priority P2: регресія в модулі v2 впливає на розрахунок суми замовлення й потребує виправлення перед релізом.

### Preconditions
Розгорнуто модуль `code/modules/shopline/v2` (версія 2.0.0) із JDK 17.0.21 та Maven 3.9.9.

### Steps to reproduce
1. Перейти в директорію модуля `code/modules/shopline/v2`.
2. Виконати команду: `mvn -q -B test` (або `mvn test -Dtest=DiscountCalculatorTest#shippingFee_boundaries`).
3. Перевірити рядок `[2]` параметризованого тесту `shippingFee_boundaries` (вхідна сума `1500.00`).

### Actual result
На v2 тест `DiscountCalculatorTest#shippingFee_boundaries[2]` падає з помилкою: `expected: <0.00> but was: <120.00>`.

### Expected result
Вартість доставки становить `0.00` грн для суми `1500,00` грн (BL-60, «не менша за 1500»); на v1 тест мав статус `passed`.

### Environment
Модуль `code/modules/shopline/v2` (2.0.0); JDK 17.0.21; Maven 3.9.9; Windows 11; команда `mvn -q -B test`; дата прогону 23.11.2026.

### Attachments
- `docs/sprint5/surefire-v2/ua.kpi.tzyapz.shopline.DiscountCalculatorTest.txt` (рядок `[2]`, фіксація падіння на v2).
- `docs/sprint5/surefire-v1/ua.kpi.tzyapz.shopline.DiscountCalculatorTest.txt` (рядок `[2]`, на v1 — `passed`).
- `docs/sprint5/surefire-diff.md` — порівняння переходів між версіями v1 та v2.

### Reporter / Date
Матвієнко В. (ІТ), 30.11.2026

### Reviewer
Кочаров Д. (КТ) / Бобров П. (СМ) — Кочаров Д. (КТ), 01.12.2026 — прийнято
