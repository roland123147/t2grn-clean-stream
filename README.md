# T²GRN Clean Stream Kitchen

First version (Mission 7, EVOKE Zimbabwe 2026) of a weigh-in and hand-over app for kitchen food waste.
Team T²GRN, Harare. Student prototype using SAMPLE DATA, not hotel data.

## What it does
- **Weigh:** pick a bin (raw plant scraps, cooked and plate waste, general), enter kg, say if the bin was clean, save. The weigh-in time is recorded to test whether weighing fits a busy kitchen. It does not rate individual staff.
- **See:** days logged, typical weigh-in time, clean percentage, 7-day chart, station average vs the hotel's reported estimate, CSV export.
- **Hand over:** a recipient requests a pickup of clean raw plant scraps, hotel staff agree, both weights are recorded (sent vs received). Cooked food, meat and dairy are never offered.

## Run it
Open `index.html` in a browser, or in VS Code use the Live Server extension. No build step.

## Current status
- Data is stored in the browser (localStorage) for now.
- Next: replace the `api` object in `index.html` with AWS calls (API Gateway, Lambda, DynamoDB). See `COPILOT_PROMPT.md`.

## Intentionally not included yet
User accounts, photo upload, carbon calculator, forecasting. We first need to learn whether kitchen staff will keep separating waste during busy service.
