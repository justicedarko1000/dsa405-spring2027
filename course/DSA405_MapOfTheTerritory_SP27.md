# Map of the Territory: What to Learn After DSA 405
### DSA 405 · Week 14 · Optional reading, no submission

This course used one toolkit on purpose: `pandas`, `requests`, BeautifulSoup, regular expressions, and Colab. That kept the attention on checking results rather than learning tools. When you work on real data at larger sizes, you will meet the tools below. Each one does a job you already know how to do. None of them changes the checks you learned: count the rows, know the grain, validate the join, fail loudly.

---

## The tools

| Tool | What it is, in its own documentation | What you already know that carries over |
|---|---|---|
| **Polars** | A DataFrame library based on Apache Arrow, with its core written in Rust. It has a lazy mode with query optimization: you describe the whole pipeline, and Polars plans how to run it before it touches the data. Install with `pip install polars`. | Everything from Weeks 2 to 7. The verbs are the same (filter, select, group, join, reshape); the syntax differs. A fan-out join is just as silent in Polars, so `validate=` habits still matter. |
| **DuckDB** | A SQL database you use from Python. It can query a CSV or Parquet file directly, for example `SELECT * FROM read_parquet('input.parquet');`, and it can run SQL on a pandas DataFrame. | Weeks 5 and 6. Tidy data and joins are the same ideas in SQL. The Week 5 trend slide showed DuckDB's `PIVOT` counting rows by default; read the defaults, as you did with `read_csv` in Week 2. |
| **Parquet and Arrow** | Apache Parquet is "an open source, column-oriented data file format designed for efficient data storage and retrieval." Apache Arrow is the matching format for data held in memory; Polars is built on it. | Week 2. A CSV makes the reader guess every column's type. Parquet stores the types with the data, so the leading-zero problem from the Week 2 Incident Review cannot happen silently, as long as the column was saved as text in the first place. |
| **Playwright** | A Python library to automate Chromium, Firefox, and WebKit browsers with a single API. It loads a page the way a browser does, including content built by JavaScript after the page arrives. | Weeks 9 and 10. You still find elements with CSS selectors, still check the count, still wait between requests, and still read `robots.txt` and the terms first. A real browser is slower and heavier than `requests`, so use it only when `requests` gets an empty page. |
| **uv** | "An extremely fast Python package and project manager, written in Rust," meant to replace `pip`, `virtualenv`, and several other tools with one. | P4's stranger test. A project file that pins every package version is what lets a stranger reproduce your notebook. uv makes that file for you. |

## Where your data lands at work

Most companies now keep their data on a cloud platform, such as Azure, Databricks, Google Cloud or Snowflake, rather than in files on one computer. A common way to organize it there is the **medallion architecture**. In Databricks' documentation, "the bronze layer contains raw, unvalidated data," "the silver layer represents validated, cleaned, and enriched versions of the data," and gold data "is often highly aggregated" for reports and dashboards.

You have already built every layer. Saving the raw API response in Week 11 is bronze. Your cleaning log from Weeks 3 and 4, and your verification suite from Week 7, are what move data from bronze to silver. Your P4 summary tables are gold. On a platform the same steps run on a schedule, and a failed check stops the data from moving up a layer, which is the cloud version of failing loudly.

If you want to try it, Databricks Free Edition is "a no-cost version of Databricks designed for students, educators, hobbyists" (docs.databricks.com/aws/en/getting-started/free-edition), and DuckDB on your laptop is enough to practice the three layers as three Parquet files.

## Where to start

- If your next project has more data than Colab's memory: try **Polars** or **DuckDB** on the same question you answered in your project, and check that you get the same numbers.
- If you will share data with other people: save your cleaned table as **Parquet** next to the CSV, and read it back to confirm the types.
- If a site you need builds its content with JavaScript: read Week 8 again, try Lab 10's optional task on spotting one, then try **Playwright** on one page before you write a loop.
- If you will keep your project repository alive: set it up with **uv** and run the stranger test again.

## The part that does not change

Tools change every year. The questions in this course do not: What does one row mean? How many rows should there be? What happened to the rows that disappeared? Who is missing? Was I allowed to collect this? Keep asking them, whatever the tool.

---

*Sources, checked Dec 23 and 24, 2026: Databricks documentation, "What is the medallion lakehouse architecture?" (docs.databricks.com/aws/en/lakehouse/medallion); Polars README (docs.rs/crate/polars); DuckDB guides, "Querying Parquet Files" and "SQL on Pandas" (duckdb.org/docs/2.0/guides); Apache Parquet overview (parquet.apache.org/docs/overview); Playwright for Python README (github.com/microsoft/playwright-python); uv documentation (docs.astral.sh/uv).*
