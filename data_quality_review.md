# Data-quality review

The ETL checks that customer IDs are unique and that each customer has one subscription. Both checks passed. It also checks that `auto_renew` contains only 0/1 values and survey scores are within the 0–10 range; both checks passed.

The notebook counted unmatched records and found 0 unmatched login events, 0 unmatched survey responses, and 0 unmatched CRM customer IDs.

Dates are parsed with invalid values converted to missing (`NaT`). The notebook does not report how many dates were invalid or stop the run if any are, so date validity is not fully checked.