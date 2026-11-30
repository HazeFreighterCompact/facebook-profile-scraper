# Facebook Profile Scraper

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:1877F2,100:0C2D6B&height=220&section=header&text=Facebook%20Profile%20Scraper&fontSize=60&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Extract%20Public%20Data%20For%20Research%20And%20Analysis&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-3.4.0-0C2D6B?style=for-the-badge&logo=git&logoColor=white)
![Downloads](https://img.shields.io/badge/downloads-95.7K-1877F2?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-python%20%7C%20cli-3776AB?style=for-the-badge&logo=python&logoColor=white)

</div>

---

## 🔍 The Art Of Data Extraction

Facebook is a goldmine of public information. Millions of businesses, public figures, and organizations maintain profiles filled with valuable data: contact details, post history, follower counts, and engagement metrics. For market researchers, journalists, and competitive analysts, this data is invaluable.

But manually copying this data is impossible. Facebook's interface is designed for human interaction, not bulk data extraction. Scrolling through thousands of posts to find a specific date or extracting a list of public group members would take days.

**Facebook Profile Scraper** is a powerful, open-source tool designed to automate this process. It is a Python-based scraper that extracts publicly available data from Facebook profiles and pages. It can pull posts, comments, reactions, and basic profile information. It is the ultimate tool for data-driven research, but it must be used responsibly.

<img width="1200" height="630" alt="og (1)" src="https://github.com/user-attachments/assets/3accb8df-ebbc-44bf-a4f4-b0b0c5ccee32" />

---

## 🏗️ The Three Layers Of The Scraper

We have structured the scraper to be modular, respectful, and easy to use.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **Authentication** | Securely logs in using your session cookies | Requests, Selenium |
| **Extraction** | Parses the HTML/JSON to find the data | BeautifulSoup, Regex |
| **Export** | Saves the data to a structured format | Pandas, JSON |

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **Public Post Extraction** | Scrape posts, timestamps, and text content |
| **Reaction Analysis** | Count likes, loves, and other reactions |
| **Comment Scraper** | Extract comments and replies from public posts |
| **Profile Metadata** | Get follower counts, category, and contact info |
| **Rate Limiting** | Built-in delays to avoid triggering Facebook's anti-bot system |
| **CSV/JSON Export** | Save your data in a format ready for Excel or Python |

---

<div align="center">

### 🔗 Ready to extract public data?

[![Get Scraper](https://img.shields.io/badge/🔍_GET_SCRAPER-1877F2?style=for-the-badge&logoColor=white)](https://share.google/mS97xbhB8vCEVWKB7)

</div>

---

## ⚙️ Quick Setup

You will need Python 3.9+ and your Facebook session cookies.

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/facebook-profile-scraper.git

# Step 2: Install dependencies
pip install -r requirements.txt

# Step 3: Export your Facebook cookies to a JSON file
# (Use a browser extension like "EditThisCookie")

# Step 4: Run the scraper
python scraper.py --url "https://facebook.com/example_page" --cookies cookies.json
```

Once the script starts, it will display a live progress bar. When it finishes, you will find a `.csv` file in the output folder containing all the extracted data.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-0C2D6B?style=for-the-badge&logoColor=white)](https://share.google/mS97xbhB8vCEVWKB7)

</div>

---

## 🧠 Under The Hood: The HTML Parsing

How does the scraper extract data from Facebook? It uses **HTML Parsing**.

When you request a Facebook page, the server returns a massive HTML document. This document is filled with nested `div` tags, `span` tags, and inline JavaScript. The data you want (the post text, the like count) is buried deep inside.

Our scraper uses `BeautifulSoup` to navigate this DOM tree. It looks for specific CSS classes and `data-` attributes that Facebook uses to identify content. For example, it might look for a `div` with the class `x1yztbdb` to find the post text. If Facebook changes their class names (which they do frequently), the scraper breaks.

---

## 🛠️ Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-2C2D72?style=flat-square&logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Requests](https://img.shields.io/badge/Requests-2C2D72?style=flat-square&logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>


---

## 🤝 Community & Contributing

We believe that public data should be accessible to researchers. If you have found a bug in the parser, improved the rate-limiting logic, or want to add support for a new data type, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-data`).
3. **Commit** your changes (`git commit -m 'Add new data'`).
4. **Push** to the branch (`git push origin feature/new-data`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your research, ask for help with cookies, and discuss the latest trends in data scraping.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@fb-scraper.dev.

---

<div align="center">

### ⭐ If this tool helps your research, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/facebook-profile-scraper)

---

### 🚀 Start scraping today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-3776AB?style=for-the-badge&logoColor=white)](https://share.google/mS97xbhB8vCEVWKB7)

<sub>Crafted with precision and ❤️ by the Facebook Profile Scraper community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:0C2D6B,100:1877F2&height=120&section=footer)

</div>