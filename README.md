# Job Recommendation System

A legacy prototype for matching students to companies and shortlisting candidates against company requirements.

> **Attribution:** Originally published by Vikash Jha — [https://github.com/vikashjha2050/Job-recommendation-system](https://github.com/vikashjha2050/Job-recommendation-system). Republished with permission. See [ATTRIBUTION.md](ATTRIBUTION.md).

## Repository cleanup notes
- Removed bundled Flask framework source and compiled bytecode; install dependencies through pip instead.
- Removed the original CSV datasets and resume PDF because the supplied data contained names, grades, contact details, or other personal information. Provide your own lawfully obtained, anonymized datasets before running the scripts.
- Removed old IDE settings and original Git history.
- Replaced embedded Glassdoor credentials with environment-variable placeholders. Configure `GLASSDOOR_PARTNER_ID` and `GLASSDOOR_API_KEY` only if you have valid credentials and the API is available to you. Never commit real credentials.
- This is a legacy prototype. Some scripts depend on old APIs, old package versions, MongoDB, and data files that are not included. It needs compatibility updates before it can be considered production-ready.

## Suggested environment
Install dependencies selectively based on the script you intend to run. The original code references Flask, pandas, NumPy, scikit-learn, PyMongo, requests, BeautifulSoup, and PyPDF2. The source archive did not contain a reliable dependency lockfile.

## Original project summary
# Job-recommendation-system
This project has two modules
1.Recommending companies to students based on companies requirements and students skills.
2.Shortlisting students for companies based on their requirements


