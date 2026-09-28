# A completed export with missing rows

## Ticket packet

A customer writes, “Our May report lists 158 orders. The CSV has 92 data rows even with all filters cleared. I ran it again this morning and got 92 again. We need the figures for month end.”

Case notes record export jobs E314 and E322 for the same workspace and May date range. Both finished successfully. The export guide says support should request a review of the export inputs after a repeated row-count mismatch. It gives no turnaround time.

## Customer reply draft

Your May CSV is still 66 rows short after you cleared the filters and ran it again. We have both export records, so you can skip another retry. Our export team can compare the records used for the CSV with those counted in the report. That check will tell us where the counts diverge.

## Internal handoff draft

**Impact.** The customer needs the May figures for month end. Their report shows 158 orders and both CSVs contain 92 data rows.

**Evidence.** Jobs E314 and E322 completed in the same workspace for the May date range. The customer cleared all filters before the second run.

**Requested decision.** Compare the distinct order IDs behind the report with each export's input set. Determine whether the 66-row difference arose during selection or file generation, then return the finding to support for the customer's update.
