# Behaviour this project must keep

Review every change against these rules as well as for ordinary defects. Report any change that breaks one, and say which.

1. When a progressive loan’s stored installments have been replaced by re-aging, the system rebuilds its interest model by replaying transactions over the regular schedule regenerated from the loan terms.
2. When a reopened loan has no eligible installment due by the business date, the system leaves its prior closure activity off future installment dates.
3. When re-aging transfers a repayment period’s outstanding balance, the system excludes that period’s chargeback credits from its effective installment amount.
4. When a discount reduction lowers scheduled amortization below income already realized on an active loan, the system reverses the excess and posts the adjustment to accounting.
5. When an unpaid progressive loan is re-aged between due dates under equal amortization, the system retains the overdue periods and their original due dates alongside the period ending on the re-age date and the new repayments.
6. When a recovery payment supplies its amount as a string, the system validates and reads it using the request locale’s decimal separator, while accepting a JSON number independently of locale.
7. On a loan whose credit allocation is rule-based, the outstanding principal of an overpaid credit balance refund is its principal portion less the principal already mapped to installments.
8. When a positive absolute adjustment explicitly reuses the original working-capital repayment’s external ID, the system releases the ID from the reversed repayment and assigns it to the replacement.
9. When a borrower pays off an installment fee redistributed by equal-split re-amortization, the system clears the pending charge on balance refresh.
10. The periodic accrual job completes for every loan in a batch: a calculation for a past date never fails because of the state of one loan's schedule model.
