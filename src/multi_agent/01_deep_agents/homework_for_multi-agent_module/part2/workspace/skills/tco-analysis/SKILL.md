---
name: tco-analysis
description: Use when comparing the total cost of ownership of an electric refrigerated truck with a diesel reefer (purchase price, subsidies, energy per km including the refrigeration unit, maintenance, residual value, financing, 5-year total).
---

# TCO analysis

1. Fix the comparison: same payload class (e.g. 6 t reefer), same duty cycle (daily km and operating days from /company_profile.md), same 5-year horizon.
2. Purchase price and subsidy: record the ex-showroom price of each vehicle in ₹ lakh. Name the subsidy scheme (PM E-DRIVE, state EV policy) and
   state whether the figure is India-specific and still in force. Net price = price - subsidy.
3. Energy cost per km, INCLUDING the refrigeration unit:
   - Electric: (traction kWh/km + reefer kWh/km) x depot tariff in ₹/kWh. Note the tariff source and whether it is a commercial/EV tariff.
   - Diesel: (traction L/km + reefer unit L/hour converted to L/km) x diesel price in ₹/L.
4. Maintenance in ₹/km for each vehicle, plus battery replacement or warranty cost within the horizon.
5. Residual value after 5 years as a % of price; say what the estimate rests on (resale data, battery health, or "assumption").
6. Financing: loan share, interest rate and tenor; EV loans often carry a higher rate, so do not assume equal rates without evidence.
7. Compute the 5-year total and the cost per km for both vehicles, and show the difference in ₹ lakh and ₹/km.
8. State every assumption with its units (₹ lakh, ₹/km, ₹/kWh, kWh/km, L/km) and its source URL, in a table.
9. Label every input "region-specific" (India) or "global". A global figure is NEVER used as an India figure without that label.
   If an input is missing, write "unknown" and show the result as a range instead of guessing.
