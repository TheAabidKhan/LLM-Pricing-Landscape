LLM Pricing Landscape: What Does AI Cost?

Analysis of pricing for 375 large language models (LLMs) from the OpenRouter API. Python cleans the data, SQL (SQLite) answers the business questions, and Tableau Public presents the results.

Tools: Python (pandas, requests) · SQL (SQLite) · Tableau Public · Google Colab · GitHub

Dashboard: [View on Tableau Public](https://public.tableau.com:9443/views/AImodelscostcomparison/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

Dashboard

1. Business problem

Companies building on generative AI have to choose between hundreds of models, and prices vary enormously. A product team that picks the wrong model can overspend by 10x to 100x.

This project answers four questions:

1.Which models and providers are the most expensive, and which are the cheapest?
2.Does a larger context window mean a higher price?
3.How do providers tier their models (premium, mid-range, budget)?
4.How fast is the market growing, and how common are free models?

2. Data

Source: OpenRouter public models API (https://openrouter.ai/api/v1/models)

Collected: 23 November 2026 (prices change often, so treat this as a snapshot)

Raw size: 469 model listings
Final size after cleaning: 375 models, 9 columns

Column	Meaning
1.model_id, name	Model identifier and display name
2.provider	Company that makes the model (taken from the ID)
3.context_length	Maximum tokens the model can read at once
4.prompt_price_per_1m	Price in USD per 1 million input tokens
5.completion_price_per_1m	Price in USD per 1 million output tokens
6.created / month	Date the model was listed on OpenRouter
7.is_free	True if both prices are 0

4. Data cleaning (Python)
Problem found	Fix	Why
~openai appeared as a separate provider	Merged into openai	It is an alias of the same company, so it split the counts
:batch versions of models (same model at half price)	Removed	They duplicate real models and inflate counts and averages
Paid models with an output price of 0	Removed	Bad data; it would pull averages down and break price ratios
Prices stored per token	Converted to USD per 1 million tokens	Easier to read and compare

Result: 469 rows reduced to 375, with no duplicates and no missing values.

4. Analysis (SQL)

All queries are in the notebook as separate, labeled cells. SQL concepts used: WHERE, GROUP BY, HAVING, CASE WHEN, subqueries, and window functions (RANK() OVER (PARTITION BY ...), LAG()).
