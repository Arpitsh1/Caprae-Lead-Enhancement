# Caprae Lead Enrichment & Analysis

## 📘 Project Overview
This project analyzes and enriches a customer dataset (`customers-100.csv`) to generate lead scores for each company.  
It is inspired by Caprae Capital’s approach to evaluating business leads efficiently using data-driven methods.

## 🧠 Business Understanding
### What is Caprae’s Mission?
Caprae’s mission is to identify, evaluate, and invest in promising small businesses using a disciplined ETA (Entrepreneurship Through Acquisition) approach. They combine operational insight with data analysis to drive long-term value creation.

### Why do you want to work at Caprae Capital?
Because Caprae blends entrepreneurial mindset with structured investment thinking. It’s a place where analytical skills, creativity, and business judgment come together — a strong environment for learning real-world private equity practices.

### How is Caprae Changing the ETA and PE Space?
Caprae is using technology, automation, and modern data pipelines to make ETA more scalable and efficient. They bridge traditional PE with modern analytics — empowering acquisition entrepreneurs with tools to make better, faster decisions.

---

## ⚙️ Technical Details
- **Language:** Python  
- **Libraries Used:** pandas, numpy  
- **Dataset:** `customers-100.csv` (100 customer records)  
- **Output File:** `enhanced_leads.csv` (includes calculated lead scores)

### How It Works
1. The script loads customer data from the CSV file.
2. It processes each company name, assigns a lead score based on business rules.
3. The enriched data is saved as a new CSV file with scores appended.

Run it with:
```bash
python lead_scoring.py
