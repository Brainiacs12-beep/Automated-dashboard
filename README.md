# AI-Powered Sales Dashboard

An interactive data dashboard built with Python, Pandas, Plotly, and Dash in a Jupyter Notebook. It loads sales data, visualizes it, and generates automatic insights shown on the dashboard.

## Project Overview
Businesses collect a lot of sales data but often struggle to read it quickly. This project turns a raw CSV file into a visual dashboard with short, readable insights, so trends can be understood at a glance.

## Features
- Loads and explores sales data from a CSV file
- Interactive bar chart of monthly sales (Plotly)
- Automated insights: best month, weakest month, overall growth %, and average sales
- Dashboard built with Dash, running inside Jupyter Notebook
- Code structured so an LLM (OpenAI or Gemini) can replace the insight cell later

## Tools and Technologies
| Tool | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data loading and analysis |
| Plotly | Interactive graphs |
| Dash | Dashboard framework |
| Jupyter Notebook | Development environment |
| CSV file | Sample sales dataset |

## Dataset
`sales_data.csv` contains monthly sales data with these columns:
- `Month`: month name
- `Sales`: total sales for the month
- `Profit`: profit for the month

## How It Works
1. Data is loaded with Pandas and explored using `head()`, `info()`, and `describe()`
2. A bar chart is created with Plotly Express
3. Insights are calculated from the data (max, min, growth, average)
4. A Dash app combines the chart and the insights into one dashboard

## Sample Insights
- Highest sales were in Dec
- Lowest sales were in Jan
- Sales grew from the first to the last month
- Average monthly sales shown as a figure

## Screenshots

### Final Dashboard
![Dashboard](screenshots/dashboard.png)

## Future Improvements
- Connect an LLM API (OpenAI or Gemini) for AI-generated insights
- Add dropdown filters and sliders
- Add a download button for the insights report
- Deploy online using Render or Hugging Face Spaces

## Learnings
- Working with Pandas for data analysis
- Building interactive charts with Plotly
- Creating dashboards with Dash
- Presenting data insights clearly

## Author
[Prerna Nichat]
[Honeywell Future Skills Internship]
