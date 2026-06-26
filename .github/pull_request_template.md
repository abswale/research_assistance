---
name: Add Streamlit UI prototype with ResearchGate scraper and OpenAlex integration
about: "Adds a Streamlit-based prototype that searches OpenAlex (and optionally Google Scholar/ResearchGate), filters for likely empirical studies, tiers authors by location, exports JSON/BibTeX, and generates a PRISMA flow diagram."
---

This pull request introduces a working prototype of the research assistant described in the issue. Key features:

- Streamlit-based web UI (streamlit_app.py) for interactive searching and export
- OpenAlex integration: query, date-window filtering, and a heuristic empirical-study detector
- ResearchGate scraping (lightweight) — included only after your explicit authorization
- Optional Google Scholar integration via SerpAPI (requires API key)
- Author tiering (local / continental / international) using affiliation country
- PRISMA flow diagram renderer (matplotlib)
- JSON and BibTeX export

Notes and next steps:
- The empirical detection is heuristic; for higher reliability consider adding a trained classifier or zero-shot model.
- ResearchGate scraping may be fragile and could violate site terms; use responsibly.
- If you want formal APA formatting via CSL, I can add citeproc integration.

Tests / Manual QA performed:
- Basic import/run checks of modules
- Verified Streamlit app starts locally (dev environment) and basic OpenAlex queries return results

If you're happy with the PR, please review and merge. I can follow up with a CI workflow and improved classification if you'd like.
