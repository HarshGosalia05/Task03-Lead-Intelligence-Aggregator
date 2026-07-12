# Lead Intelligence Aggregator - Multi Source Business Scoring

This project contains an n8n workflow that aggregates business leads from multiple sources, normalizes the data, removes duplicates, scores opportunities, and sends the results to downstream outputs.

## What the workflow does

- Collects business data from Google Maps via Apify.
- Collects additional location data from OpenStreetMap Nominatim.
- Normalizes both sources into a shared schema.
- Merges records and resolves duplicates.
- Scores each lead using website presence, social presence, reviews, category match, and multi-source confirmation.
- Sorts by opportunity score and forwards the final records.

## Files in this repository

- [Task 3 \_- Lead Intelligence Aggregator - Multi Source Business Scoring.json](Task%203%20_-%20Lead%20Intelligence%20Aggregator%20-%20Multi%20Source%20Business%20Scoring.json) - n8n workflow export.
- [workflow.png](workflow.png) - main workflow screenshot.
- [workflow2.png](workflow2.png) - alternate workflow screenshot.
- [Lead Intelligence Aggregator - Multi Source Business Scoring.mp4](Lead%20Intelligence%20Aggregator%20-%20Multi%20Source%20Business%20Scoring.mp4) - workflow demo video.

## Workflow Preview

![Workflow preview](workflow.png)

## How to use

1. Import the JSON file into n8n.
2. Review the API credentials and any hard-coded values in the workflow before running it.
3. Execute the workflow and inspect the output from the scoring and export nodes.

## Notes

- The workflow export contains an Apify request URL with an embedded token. Replace it with your own secure credential before using it in a shared environment.
- If you update the workflow, keep the screenshot and video files in sync with the latest version.
