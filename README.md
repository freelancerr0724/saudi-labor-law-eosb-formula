# Saudi Labor Law End-of-Service Benefits (EOSB) Formula Reference

A clean, open-source reference for calculating statutory End-of-Service Benefits (gratuity) under **Articles 84 and 85** of the Saudi Labor Law.

## Live Bilingual Calculator (English & Arabic)
If you want an instant calculation with PDF breakdown, Article 77 termination compensation, and leave encashment, use the free web tool:
- **English:** [KSA Gratuity Calculator](https://ksagratuitycalculator.com/)
- **Arabic:** [حاسبة مكافأة نهاية الخدمة](https://ksagratuitycalculator.com/ar/)
- **HR Letter Templates:** [Resignation & Clearance Templates](https://ksagratuitycalculator.com/en/templates)

## Statutory Rules Summary

### Article 84 (Employer Termination / Contract Expiry)
- **First 5 years of service:** `0.5 × last monthly wage` per year
- **After 5 years of service:** `1.0 × last monthly wage` per year
- Partial years are calculated pro-rata.

### Article 85 (Voluntary Resignation — Indefinite Contract)
| Service Duration | Gratuity Entitlement |
| :--- | :--- |
| Less than 2 years | 0% |
| 2 to less than 5 years | 1/3 (33.3%) of Article 84 award |
| 5 to less than 10 years | 2/3 (66.7%) of Article 84 award |
| 10 years or more | 100% of Article 84 award |

## JavaScript Reference Implementation

```javascript
function calculateSaudiEOSB(monthlyWage, yearsOfService, exitType = "termination") {
  const firstFiveYears = Math.min(yearsOfService, 5);
  const remainingYears = Math.max(yearsOfService - 5, 0);
  const baseAward = (firstFiveYears * 0.5 * monthlyWage) + (remainingYears * 1.0 * monthlyWage);

  if (exitType === "termination") return Number(baseAward.toFixed(2));

  if (yearsOfService < 2) return 0;
  if (yearsOfService < 5) return Number((baseAward / 3).toFixed(2));
  if (yearsOfService < 10) return Number(((baseAward * 2) / 3).toFixed(2));
  return Number(baseAward.toFixed(2));
}

// Example: SAR 10,000 monthly wage, 4 years of service
console.log(calculateSaudiEOSB(10000, 4, "termination")); // 20000
console.log(calculateSaudiEOSB(10000, 4, "resignation")); // 6666.67

Disclaimer
Calculations are provided for estimation and educational reference based on standard Saudi Labor Law provisions and should be verified against individual employment contracts.
