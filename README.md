# RedView Scraper

Automated scraper for NSFWDog subreddits (~80k via sitemap) and Reddit NSFW content. Collects creators, posts, and comments, and pushes them to Airtable.

## Setup

1. Clone the repository:
```bash
git clone https://github.com/bmrmitch-cmyk/RedView.git
cd RedView

	2.	Install dependencies:

pip install -r requirements.txt

	3.	Configure Airtable:

	•	Open redview_scraper.py
	•	Replace YOUR_API_KEY with your Airtable API key
	•	Replace YOUR_BASE_ID with your Airtable Base ID

	4.	Run the scraper:

python redview_scraper.py

Optional: GitHub Actions

To run automatically:
	1.	Add your Airtable credentials to GitHub Secrets (AIRTABLE_API_KEY and BASE_ID)
	2.	Enable the workflow in .github/workflows/scrape.yml

This will run the scraper on the schedule defined in the workflow.

Notes
	•	NSFWDog CSS selectors may need updating if the site layout changes.
	•	Use delays (time.sleep) to avoid overwhelming servers.
	•	Compatible with Python 3.9+ and Pythonista on iOS (with dependencies installed via StaSh).

