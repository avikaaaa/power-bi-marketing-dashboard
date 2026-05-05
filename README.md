📊 Insurance Marketing Campaign Dashboard
Built with Power BI | IBM Watson Dataset | by Avika Srivastava

"What makes a customer valuable? Which channel wins the most hearts? And why do some campaigns fall flat while others soar?"
I built this dashboard to find out. 🚀

🌟 What Is This Project?
This is an interactive Power BI dashboard that dives deep into an insurance company's marketing campaign data. Using IBM Watson's real-world dataset of 9,134 customers, I explored what drives customer lifetime value, which sales channels perform best, and how different customer segments respond to campaigns.
It's not just charts and numbers — it's a story about customers, and what the data says about them.

🗂️ Dataset Details
Source : IBM Watson Analytics Sample Dataset
Records : 9,134 customers
Columns : 24 features
Coverage Period : Jan–Feb 2011 (policy expiry window)
Available on Kaggle

🏗️ What I Built — Visual by Visual
1. 🃏 KPI Cards — The Headline Numbers
Three cards sitting at the top of the dashboard showing:

Response Rate % — what % of customers actually said yes to the campaign
Average CLV — how valuable is the average customer
Total Customers — the dataset size in context

Why cards? Because these are the first numbers any stakeholder wants to see — no scrolling, no searching.

2. 📊 Average CLV by Coverage — Who's Worth More?
A horizontal bar chart comparing Basic, Premium, and Extended coverage customers by their average lifetime value.
Key Insight: Extended coverage customers have significantly higher CLV — they're the most valuable segment to target.
Why horizontal bar? The category labels are text-based and read more naturally left to right.

3. 🍩 Total Customers by Sales Channel — Where Do Customers Come From?
A donut chart breaking down the 4 sales channels: Agent, Branch, Call Center, and Web.
Key Insight: Agents dominate at ~37% — human touch still wins in insurance sales.
Why donut? Perfect for part-to-whole comparisons where you want to see both proportions and a clean summary.

4. 🔵 Response, Income & CLV — Do Rich Customers Respond More?
A scatter plot mapping Income (X) against CLV (Y), with dots coloured by campaign response (Yes/No).
Key Insight: Response behaviour is surprisingly spread across income levels — it's not just about how much someone earns.
Why scatter? It's the best visual for spotting correlations, clusters, and outliers between two numeric variables.

5. 📊 Total Customers by Policy Type & Response — Which Policy Converts Best?
A stacked bar chart showing Personal Auto, Corporate Auto, and Special Auto — split by campaign response.
Key Insight: Special Auto customers have a notably higher Yes proportion — a signal for where to focus future campaigns.
Why stacked bar? It shows both the total volume AND the Yes/No composition in a single glance.

6. 🔽 Interactive Slicers — Explore Any Segment You Want
Three slicers on the left let you filter the entire dashboard instantly:
-Vehicle Class (Four-Door Car / Luxury Car / SUV / Sports Car...)
-State (Arizona / California / Nevada / Oregon)
-Education (Bachelor / College / Doctor / High School / Master)
Why slicers? They transform a static report into an exploratory tool — one click and every visual updates simultaneously.

