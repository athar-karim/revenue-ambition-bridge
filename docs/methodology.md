# Methodology and Validation

## Decision this demo supports

Bridge a revenue target to a bottom-up starting point and test deal scenarios.

## Walkthrough

Compare the baseline with a different deal mix and inspect the remaining gap.

Check the summary against an underlying row or detailed panel before interpreting it. For a scenario control, change one assumption at a time so the effect is traceable.

## Data and limits

The website describes this as an illustrative demo. This release packages the already served browser implementation and its sample fixtures, not an internal workbook, native build, or production dataset. Scenario outcomes are not forecasts or booked revenue.

## Technical notes

Start a local static server as shown in the README. The entry point is index.html, with no back-end service in this release. The site may request Google Fonts; it does not include the portfolio analytics script or collect portfolio GA events. Browser storage, where used by the demo, is local to the browser.
