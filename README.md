# Travel Data Analysis & Cost Insights

In this project, I used **Python**, **NumPy**, and **Pandas** to clean and explore a real-world travel dataset. The goal was to break down trip expenses, understand traveler demographics, and see which destinations are the most popular—or the most expensive.

---

## Why I Built This
Raw travel records often come with messy formatting, missing numbers, and unorganized text. I wanted to walk through a practical data cleaning workflow and pull out clear, useful numbers that show how much people actually spend on accommodation and transportation across different trips.

---

## What's Inside This Repository
* `Travel Data Analysis & Cost Insights.ipynb` — The main Jupyter Notebook containing all my data cleaning steps, calculations, and outputs.
* `Travel details dataset.csv` — The raw dataset used for the analysis.
* `README.md` — Project overview and setup instructions.

---

## Tools Used
* **Python 3**
* **Pandas** — For loading the CSV, cleaning text formats, handling missing values, and grouping destination data.
* **NumPy** — For fast array math and calculating averages, totals, min/max values, and standard deviation.
* **JupyterLab** — For writing and testing the code interactively.

---

## How I Cleaned the Data
Before running any calculations, the dataset needed a bit of cleanup:
1. **Fixing Currency Formats:** The `Accommodation cost` and `Transportation cost` columns had `$` signs and commas mixed in as text. I stripped those characters out and converted the columns into proper numbers.
2. **Handling Missing Values:** 
   * Replaced blank cost entries with `0` so they wouldn't break the math.
   * Filled in missing values for `Traveler age` and `Duration (days)` using the average of each column.
3. **Adding Total Trip Cost:** Combined accommodation and transportation expenses into a new `Total_cost` column to look at each trip as a whole.

---

## Key Things Analyzed
* **Overall Spending:** Calculated the combined cost across all trips, alongside average spending for stays and transport.
* **Cost Spread:** Found the cheapest trip, the priciest trip, and the standard deviation to see how widely prices vary.
* **Traveler & Trip Basics:** Checked the average age of travelers and how many days a typical trip lasts.
* **Destination Breakdown:** 
  * Found the single most visited destination and listed the **Top 10 most popular spots**.
  * Grouped trips by destination to see which location has the highest average total cost.

---

## Run It Yourself
1. **Clone the repo:** `git clone https://github.com/md-zihad-coder/Travel_Data_Analysis.git`
2. **Go into the folder:** `cd Travel_Data_Analysis`
3. **Install the libraries:** `pip install numpy pandas jupyterlab`
4. **Open JupyterLab:** `jupyter lab`
