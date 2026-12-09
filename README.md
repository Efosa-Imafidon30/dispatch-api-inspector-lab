# Dispatch API Inspector Lab

This fictional parcel-dispatch API is a public test fixture for API Change Inspector. The contract lives in `openapi.json` on `main`. No live parcel service or personal data is involved.

Use the repository activity view to compare a commit or pull request. The GitHub Actions workflow also checks the contract on push and pull-request events and writes the findings count to the run summary. A successful run means the comparison completed. Breaking findings are reported in the summary.

The sample has two operations. Create Dispatch accepts a destination and priority. Health provides an independent operation for comparison.

A README-only change is a useful check for the notification connection. It should appear in the Inspector activity feed as **No detected change** because the API contract stays the same.
