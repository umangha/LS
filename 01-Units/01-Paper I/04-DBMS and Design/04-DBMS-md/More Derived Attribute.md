---
tags:
  - DBMS
  - paper-1
  - unit-4
---

| Derived Attribute | Derived From | Why It's Derived |
|-------------------|--------------|------------------|
| Age | Date of Birth | Changes over time; computed as current date − DOB |
| Total Price | Quantity × Unit Price | Computed from stored values |
| Years of Service | Hire Date | Current date − hire date |
| GPA | Course grades + credit hours | Calculated from stored grades |
| Net Salary | Gross Salary − Deductions | Computed from stored components |
| Profit | Revenue − Expenses | Calculated from stored figures |
| BMI | Weight ÷ (Height²) | Computed from stored measurements |
| Full Name | First Name + Last Name | Concatenation of stored parts |
| Days Until Due | Due Date − Current Date | Time-dependent computation |
| Order Total | Sum of line-item subtotals | Aggregation of stored values |
| Remaining Balance | Loan Amount − Total Paid | Computed from stored values |
| Tax Amount | Taxable Amount × Tax Rate | Calculated from stored values |
| Discount Price | Price − (Price × Discount %) | Computed from stored values |
| Inventory Value | Quantity on Hand × Unit Cost | Calculated from stored values |
| Employee Tenure | Hire Date → Current Date | Time-based computation |
| Interest Earned | Principal × Rate × Time | Calculated from stored values |
| Average Rating | Sum of ratings ÷ count | Aggregated from stored ratings |

**Key characteristics of derived attributes:**
- **Not stored** in the database (usually) — computed on demand
- **Derived from** one or more stored (base) attributes
- Often **time-dependent** (e.g., Age, Tenure)
- Can involve **aggregation** (e.g., totals, averages)
- Sometimes **stored** for performance reasons (denormalization), but then must be kept in sync
