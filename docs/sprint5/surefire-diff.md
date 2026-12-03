# Порівняння Surefire v1 та v2 по кожному тесту (S5-06)

- **Дата:** 24.11.2026
- **Виконавець:** Матвієнко В. (ІТ)
- **Порівнювані звіти:** `docs/sprint5/surefire-v1` vs `docs/sprint5/surefire-v2`

## Зведення та звірка з журналом регресії

- **Загальна кількість запусків Surefire:** 96 у v1 → 96 у v2 (41 регресійний тест-метод + 2 запуски `ExampleTest`).
- **ExampleTest:** 2/2 `passed` на v1 та v2 (стартовий шаблонний тест; виключено з 81 регресійного кейсу згідно з планом регресії, розділ 2).
- **Рядки зі значенням «—» (тест лише в одній версії):** відсутні (0) — усі 96 запусків присутні в обох версіях.
- **Зміни статусів по запусках (`testcase`, 96 рядків):**
  - `passed → passed` (стабільно): **84**
  - `failed → passed` (виправлено, кандидати на Verified): **9**
  - `failed → failed` (не виправлено, кандидати на Reopened): **2** (`DiscountCalculatorTest#volumeDiscount_roundsHalfUp`, `PromoCodeValidatorRulesTest#expiryDateIsInclusive[2]`)
  - `passed → failed` (регресія v2): **1** (`DiscountCalculatorTest#shippingFee_boundaries[2]`)
- **Підсумок по методах (41 регресійний метод, без `ExampleTest`):**
  - стабільно: **29**
  - виправлено: **9**
  - не виправлено: **2**
  - регресія: **1**

## Пояснення змін (12 рядків)

Нижче наведено відповідність усіх 12 запусків `testcase`, які змінили статус або залишилися впалими на v2, до дефектів, вимог і фактичних результатів:

1. `DiscountCalculatorTest#volumeDiscountPercent_boundaries(String, int)[4]` → **BUG-015 (#27)**, вимога **BL-50** — **виправлено** (`failed → passed`; на v2 межа 5000,00 грн коректно застосовує знижку).
2. `DiscountCalculatorTest#volumeDiscount_roundsHalfUp` → **BUG-016 (#28)**, вимога **BL-50** — **не виправлено** (`failed → failed`; фактичний результат на v2: `expected: <150.01> but was: <150.00>`, округлення досі виконується вниз замість `HALF_UP`).
3. `CartTest#addItemWithQtyOutOfRangeIsRejected(int)[4]` → **BUG-017 (#29)**, вимога **BL-10** — **виправлено** (`failed → passed`; кількість понад верхню межу відхиляється коректно).
4. `CartTest#changeQtyOutOfRangeIsRejected(int)[3]` → **BUG-017 (#29)**, вимога **BL-10** — **виправлено** (`failed → passed`; зміна кількості за межі діапазону відхиляється коректно).
5. `CartNormalCasesTest#reAddingSameSkuIncreasesExistingLine` → **BUG-018 (#30)**, вимога **BL-20** — **виправлено** (`failed → passed`; повторне додавання наявного SKU збільшує кількість у рядку).
6. `CartNormalCasesTest#reAddingUpToMaxQtyIsAccepted` → **BUG-018 (#30)**, вимога **BL-20** — **виправлено** (`failed → passed`; повторне додавання до максимальної дозволеної кількості приймається).
7. `CartTest#reAddingSameSkuAboveMaxQtyIsRejected` → **BUG-018 (#30)**, вимога **BL-20** — **виправлено** (`failed → passed`; повторне додавання понад максимальну кількість відхиляється).
8. `PromoCodeValidatorRulesTest#expiryDateIsInclusive(int, boolean)[2]` → **BUG-019 (#50)**, вимога **BL-70** — **не виправлено** (`failed → failed`; фактичний результат на v2: промокод у день закінчення дії досі відхиляється як прострочений).
9. `PromoCodeValidatorRulesTest#applyRejectsUsedSingleUseCode` → **BUG-020 (#38)**, вимога **BL-70** — **виправлено** (`failed → passed`; повторне застосування одноразового промокоду відхиляється).
10. `PromoCodeValidatorRulesTest#singleUseCodeMustNotBeUsed(boolean, boolean, boolean)[2]` → **BUG-020 (#38)**, вимога **BL-70** — **виправлено** (`failed → passed`; перевірка стану використання одноразового промокоду працює коректно).
11. `PromoCodeValidatorReasonsTest#usedCodeReasonHasPriorityOverInvalidValue` → **BUG-020 (#38)**, вимога **BL-70** — **виправлено** (`failed → passed`; причина відхилення використаного промокоду має коректний пріоритет).
12. `DiscountCalculatorTest#shippingFee_boundaries(String, String)[2]` → **BUG-021 (#81)**, вимога **BL-60** — **регресія v2** (`passed → failed`; на v1 — `passed`, фактичний результат на v2: `expected: <0.00> but was: <120.00>` для межової суми `1500.00` грн).

## Детальна таблиця переходів

| Тест | v1 | v2 | Перехід |
|---|---|---|---|
| `CartNormalCasesTest#addItemWithQtyInsideRangeIsAccepted(int)[1]` | `passed` | `passed` | стабільно |
| `CartNormalCasesTest#addItemWithQtyInsideRangeIsAccepted(int)[2]` | `passed` | `passed` | стабільно |
| `CartNormalCasesTest#addItemWithQtyInsideRangeIsAccepted(int)[3]` | `passed` | `passed` | стабільно |
| `CartNormalCasesTest#addItemWithQtyInsideRangeIsAccepted(int)[4]` | `passed` | `passed` | стабільно |
| `CartNormalCasesTest#changeQtyToBoundaryValueIsAccepted(int)[1]` | `passed` | `passed` | стабільно |
| `CartNormalCasesTest#changeQtyToBoundaryValueIsAccepted(int)[2]` | `passed` | `passed` | стабільно |
| `CartNormalCasesTest#emptyCartHasZeroSubtotalAndCount` | `passed` | `passed` | стабільно |
| `CartNormalCasesTest#reAddingSameSkuIncreasesExistingLine` | `failed` | `passed` | виправлено (кандидат на Verified) |
| `CartNormalCasesTest#reAddingUpToMaxQtyIsAccepted` | `failed` | `passed` | виправлено (кандидат на Verified) |
| `CartNormalCasesTest#removeItemDeletesOnlyThatLine` | `passed` | `passed` | стабільно |
| `CartNormalCasesTest#subtotalAndItemCountOverSeveralLines` | `passed` | `passed` | стабільно |
| `CartNormalCasesTest#unitPriceIsRoundedToKopecksHalfUp(String, String)[1]` | `passed` | `passed` | стабільно |
| `CartNormalCasesTest#unitPriceIsRoundedToKopecksHalfUp(String, String)[2]` | `passed` | `passed` | стабільно |
| `CartNormalCasesTest#unitPriceIsRoundedToKopecksHalfUp(String, String)[3]` | `passed` | `passed` | стабільно |
| `CartTest#addItemWithBlankSkuIsRejected(String)[1]` | `passed` | `passed` | стабільно |
| `CartTest#addItemWithBlankSkuIsRejected(String)[2]` | `passed` | `passed` | стабільно |
| `CartTest#addItemWithBlankSkuIsRejected(String)[3]` | `passed` | `passed` | стабільно |
| `CartTest#addItemWithBlankSkuIsRejected(String)[4]` | `passed` | `passed` | стабільно |
| `CartTest#addItemWithNonPositivePriceIsRejected(String)[1]` | `passed` | `passed` | стабільно |
| `CartTest#addItemWithNonPositivePriceIsRejected(String)[2]` | `passed` | `passed` | стабільно |
| `CartTest#addItemWithNonPositivePriceIsRejected(String)[3]` | `passed` | `passed` | стабільно |
| `CartTest#addItemWithNonPositivePriceIsRejected(String)[4]` | `passed` | `passed` | стабільно |
| `CartTest#addItemWithNonPositivePriceIsRejected(String)[5]` | `passed` | `passed` | стабільно |
| `CartTest#addItemWithQtyOutOfRangeIsRejected(int)[1]` | `passed` | `passed` | стабільно |
| `CartTest#addItemWithQtyOutOfRangeIsRejected(int)[2]` | `passed` | `passed` | стабільно |
| `CartTest#addItemWithQtyOutOfRangeIsRejected(int)[3]` | `passed` | `passed` | стабільно |
| `CartTest#addItemWithQtyOutOfRangeIsRejected(int)[4]` | `failed` | `passed` | виправлено (кандидат на Verified) |
| `CartTest#addItemWithQtyOutOfRangeIsRejected(int)[5]` | `passed` | `passed` | стабільно |
| `CartTest#changeQtyOfMissingSkuThrows` | `passed` | `passed` | стабільно |
| `CartTest#changeQtyOutOfRangeIsRejected(int)[1]` | `passed` | `passed` | стабільно |
| `CartTest#changeQtyOutOfRangeIsRejected(int)[2]` | `passed` | `passed` | стабільно |
| `CartTest#changeQtyOutOfRangeIsRejected(int)[3]` | `failed` | `passed` | виправлено (кандидат на Verified) |
| `CartTest#reAddingSameSkuAboveMaxQtyIsRejected` | `failed` | `passed` | виправлено (кандидат на Verified) |
| `CartTest#removeMissingSkuThrows` | `passed` | `passed` | стабільно |
| `DiscountCalculatorTest#negativeSubtotal_throwsException` | `passed` | `passed` | стабільно |
| `DiscountCalculatorTest#negativeSubtotal_volumeDiscountThrowsException` | `passed` | `passed` | стабільно |
| `DiscountCalculatorTest#negativeSubtotalAfterDiscount_shippingFeeThrowsException` | `passed` | `passed` | стабільно |
| `DiscountCalculatorTest#shippingFee_boundaries(String, String)[1]` | `passed` | `passed` | стабільно |
| `DiscountCalculatorTest#shippingFee_boundaries(String, String)[2]` | `passed` | `failed` | регресія (новий дефект) |
| `DiscountCalculatorTest#shippingFee_boundaries(String, String)[3]` | `passed` | `passed` | стабільно |
| `DiscountCalculatorTest#volumeDiscount_normalCases(String, String)[1]` | `passed` | `passed` | стабільно |
| `DiscountCalculatorTest#volumeDiscount_normalCases(String, String)[2]` | `passed` | `passed` | стабільно |
| `DiscountCalculatorTest#volumeDiscount_normalCases(String, String)[3]` | `passed` | `passed` | стабільно |
| `DiscountCalculatorTest#volumeDiscount_roundsHalfUp` | `failed` | `failed` | не виправлено (кандидат на Reopened) |
| `DiscountCalculatorTest#volumeDiscountPercent_boundaries(String, int)[1]` | `passed` | `passed` | стабільно |
| `DiscountCalculatorTest#volumeDiscountPercent_boundaries(String, int)[2]` | `passed` | `passed` | стабільно |
| `DiscountCalculatorTest#volumeDiscountPercent_boundaries(String, int)[3]` | `passed` | `passed` | стабільно |
| `DiscountCalculatorTest#volumeDiscountPercent_boundaries(String, int)[4]` | `failed` | `passed` | виправлено (кандидат на Verified) |
| `DiscountCalculatorTest#volumeDiscountPercent_boundaries(String, int)[5]` | `passed` | `passed` | стабільно |
| `DiscountCalculatorTest#volumeDiscountPercent_boundaries(String, int)[6]` | `passed` | `passed` | стабільно |
| `ExampleTest#fivePercentTierAndFreeShipping` | `passed` | `passed` | стабільно |
| `ExampleTest#subtotalAndCountOfTwoDifferentItems` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorReasonsTest#applyRejectsFixedValueAboveSubtotal` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorReasonsTest#applyReturnsDiscountForValidCode(Type, String, String, String)[1]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorReasonsTest#applyReturnsDiscountForValidCode(Type, String, String, String)[2]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorReasonsTest#applyReturnsDiscountForValidCode(Type, String, String, String)[3]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorReasonsTest#applyReturnsDiscountForValidCode(Type, String, String, String)[4]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorReasonsTest#expiredReasonHasPriorityOverUsedCode` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorReasonsTest#invalidCodeHasNonEmptyReason(Type, String, boolean)[1]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorReasonsTest#invalidCodeHasNonEmptyReason(Type, String, boolean)[2]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorReasonsTest#invalidCodeHasNonEmptyReason(Type, String, boolean)[3]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorReasonsTest#usedCodeReasonHasPriorityOverInvalidValue` | `failed` | `passed` | виправлено (кандидат на Verified) |
| `PromoCodeValidatorRulesTest#applyRejectsExpiredCode` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorRulesTest#applyRejectsUsedSingleUseCode` | `failed` | `passed` | виправлено (кандидат на Verified) |
| `PromoCodeValidatorRulesTest#expiredReasonHasPriorityOverInvalidDiscountValue` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorRulesTest#expiryDateIsInclusive(int, boolean)[1]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorRulesTest#expiryDateIsInclusive(int, boolean)[2]` | `failed` | `failed` | не виправлено (кандидат на Reopened) |
| `PromoCodeValidatorRulesTest#expiryDateIsInclusive(int, boolean)[3]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorRulesTest#fixedDiscountEqualsCodeValue` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorRulesTest#fixedValueBoundaries(String, boolean)[1]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorRulesTest#fixedValueBoundaries(String, boolean)[2]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorRulesTest#fixedValueBoundaries(String, boolean)[3]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorRulesTest#fixedValueBoundaries(String, boolean)[4]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorRulesTest#percentDiscountRoundsHalfUp` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorRulesTest#percentValueBoundaries(String, boolean)[1]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorRulesTest#percentValueBoundaries(String, boolean)[2]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorRulesTest#percentValueBoundaries(String, boolean)[3]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorRulesTest#percentValueBoundaries(String, boolean)[4]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorRulesTest#singleUseCodeMustNotBeUsed(boolean, boolean, boolean)[1]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorRulesTest#singleUseCodeMustNotBeUsed(boolean, boolean, boolean)[2]` | `failed` | `passed` | виправлено (кандидат на Verified) |
| `PromoCodeValidatorRulesTest#singleUseCodeMustNotBeUsed(boolean, boolean, boolean)[3]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorRulesTest#singleUseCodeMustNotBeUsed(boolean, boolean, boolean)[4]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorRulesTest#validCodeIsAccepted` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorTest#codeLengthBoundaries(String, int, boolean)[1]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorTest#codeLengthBoundaries(String, int, boolean)[2]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorTest#codeLengthBoundaries(String, int, boolean)[3]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorTest#codeLengthBoundaries(String, int, boolean)[4]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorTest#codeWithAllowedCharactersIsAccepted(String)[1]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorTest#codeWithAllowedCharactersIsAccepted(String)[2]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorTest#codeWithAllowedCharactersIsAccepted(String)[3]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorTest#codeWithInvalidFormatIsRejected(String)[1]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorTest#codeWithInvalidFormatIsRejected(String)[2]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorTest#codeWithInvalidFormatIsRejected(String)[3]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorTest#codeWithInvalidFormatIsRejected(String)[4]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorTest#codeWithInvalidFormatIsRejected(String)[5]` | `passed` | `passed` | стабільно |
| `PromoCodeValidatorTest#invalidFormatReasonHasPriorityOverOtherViolations` | `passed` | `passed` | стабільно |
