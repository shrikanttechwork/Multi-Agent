---
name: pharma-compliance-check
description: Use when judging whether an electric (or any) refrigerated vehicle can hold the 2-8 C range required for pharma cargo, including heat up to 42 C, door-open events, and refrigeration power while charging or on standby.
---

# Pharma compliance check

1. Restate the requirement from /company_profile.md: hold 2-8 C end to end, with an excursion alarm (temperature, duration threshold) and logged data.
2. Define the stress case: ambient up to 42 C, the planned number of door-open events per route, and the longest leg between charges.
3. Refrigeration energy: find the reefer unit's power draw (kW) at 42 C and how much usable range it removes from the battery.
4. Door-open recovery: find evidence on pull-down time back to 2-8 C after a door-open event at high ambient.
5. Charging and standby: check whether the reefer keeps cooling while the truck is parked, charging, or the traction battery is low
   (shore power, separate battery, or nothing). An unpowered standby period is a compliance failure.
6. Evidence: require a measured study, OEM test report, or regulator/standard reference (e.g. CDSCO / WHO GDP guidance on temperature-controlled
   transport). Label each source peer-reviewed, preprint, institutional report or vendor claim. Vendor claims alone are not proof.
7. Conclude with exactly one of: "supported by evidence", "plausible but unproven", or "unknown". Say "unknown" whenever there is no
   measurement at 40 C+ with the reefer running. Never declare compliance from a global study without labelling it global.
