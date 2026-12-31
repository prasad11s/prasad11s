# Prasad Shimpi

**Data Scientist | ML and LLM tools that non-technical teams use**
MS Applied Data Science, Syracuse University, Dec 2026 | Syracuse, NY

[Portfolio](https://prasadshimpi.netlify.app/) | [LinkedIn](https://www.linkedin.com/in/prasadshimpi/) | [HuggingFace](https://huggingface.co/prasad11s) | [Email](mailto:prasadshimpi11@gmail.com)

I build machine learning models and LLM tools that people outside data teams use to make decisions: a donor upgrade model for a university fundraising team, a public data portal for 150+ community groups, and a failure diagnosis app for a factory floor. I test every result against a simple baseline before I claim it.

Open to full-time Data Scientist, Applied AI Engineer and Data Analyst roles.

## Featured projects

| Project | What it does | Stack | Link |
| --- | --- | --- | --- |
| NEXIS AI Finance Team (Project Lead) | Led a 6-person team building a BUY, SELL or HOLD tool for Apple stock from prices, news and SEC filings. No direction model beat an always-up baseline, so the tool predicts price range and defaults to HOLD. LLM sentiment scored 77% vs FinBERT 53%, hybrid retrieval put the right passage in the top 3 for 90% of test questions, and a critic caught 10 of 10 planted false claims. | Python, LangGraph, FAISS, BM25, OpenAI | [Link](https://nexis-ai-fall-2026-7249195450.us-east1.run.app/) |
| India Budget Intelligence | Cited RAG app over all 97 Union Budget speeches since 1947, scraped from 729 government PDFs. Wrote the test questions before the code, traced a wrong figure to missing table data, and table-aware chunking cut affected test errors from 5 of 7 to 0 of 7. | Python, ChromaDB, OpenAI embeddings, Streamlit | [Link](https://india-budget-intelligence-uiika6fdyhtbjysvqdse5p.streamlit.app/)|
| How Countries Compare Beyond Wealth | Reusable World Bank API pipeline (217 countries, 2000 to 2025) stored in SQLite and queried with SQL JOINs. Income explains 76% of the variation in a combined education, governance and health score; regression reached 0.75 cross-validated R² and k-means grouped 168 countries. | Python, SQL, SQLite, scikit-learn | <!-- add repo link --> |
| Course Study Companion (TAPIA 2026 AI Hackathon) | Co-led a 7-person team that built and deployed a multi-agent study app in 4 hours. Wrote the generator agent that produces concept maps, review sheets and quizzes, with a check that rejects invented concepts. | Python, Streamlit, OpenRouter | [Team repo](https://github.com/OrikG-bit/TAPIA_2026_QWERTY) |
| NFT Real Estate Price Prediction | Caught target leakage when one feature carried 97.5% of importance and inflated R² to 0.98. Tuned XGBoost reached an honest 0.51 test R², vs 0.48 for random forest and 0.14 for linear regression. | Python, XGBoost, scikit-learn | <!-- add repo link --> |
| Rice Production Forecasting | 5-person course project. Imputed 6,461 missing rainfall values across 688 districts and built a PyTorch network with state and district embeddings: 24.3% WMAPE on 2019 test data, second of the team's five models. | Python, PyTorch, pandas | <!-- add repo link --> |

## More projects

| Project | What it does | Stack | Link |
| --- | --- | --- | --- |
| FinBERT LLM Explainability | Compared SHAP and LIME explanations of FinBERT on financial sentiment for 9,543 tweets | Python, HuggingFace, SHAP, LIME | [Live demo](https://huggingface.co/spaces/prasad11s/FinBERT-Explainability) |
| Kp Index Forecasting | 4-person course project forecasting the geomagnetic Kp index 1 to 12 hours ahead from NASA OMNI2 hourly data (2011 to 2025) with LSTM and GRU models | Python, LSTM, GRU | |
| Text to SQL | Query a relational database in plain English with Llama 3.3 70B | Python, LangChain, Groq, SQLite | |
| Democratic Values and Political Ideology | Bayesian analysis of populism's effect on democratic values across six countries, V-Dem data 1970 to 2020 | R, rstanarm, ggplot2 | |
| Energy Demand Forecasting | Residential energy demand for July with Random Forest and XGBoost (R² 0.478) | R, Shiny, XGBoost | [Live app](https://prasadshimpi.shinyapps.io/eSc_july_pred/) |

## Experience

**Fundraising Analytics Intern** | Syracuse University Advancement and External Affairs | Aug 2026 to Dec 2026
Built a donor upgrade model to show gift officers which donors giving under $1,000 a year are most likely to reach $1,000, using about 1.5M giving records joined with event, volunteer and wealth data. The top 10% of the ranked list holds 77% of upgrades. Presented to non-technical fundraisers and handed over a scored donor list and a pipeline they can rerun.

**Graduate Research Assistant** | Lender Center for Social Justice, Syracuse University | Aug 2025 to May 2026
Built a free portal so 150+ community groups can use neighborhood data for grants without reading Census tables. Prototyped in Streamlit, ArcGIS and Power BI and presented at Lender Expo 2026; when each hit a publishing limit, shipped 13 free HTML and JavaScript dashboards with SVG maps. Gave every Census ACS and BLS figure a margin of error and added an LLM assistant that answers only from verified page data (27 of 28 right on a golden test set).

**Lean Six Sigma Consultant** | JMA Wireless, Syracuse University client project | Feb 2026 to May 2026
Led the data and ML workstream on a 5-person DMAIC project finding why an antenna kept needing rework. Built a Random Forest model that suggests each failing port's likely cause (93% top-3 accuracy, first version) and a multilingual voice bot (Whisper, GPT-4o-mini) that turns operators' spoken notes into rework logs. Piloted the Streamlit app on the production floor and handed over models, code and documentation.

**Power BI Developer** | Senwell Group Pvt. Ltd | Apr 2024 to Jul 2024
Built an operations app with Power Apps, Power Automate and Power BI on Snowflake, using SQL for drill-down.

**Data Scientist** | ChemView Consulting Pvt. Ltd | Nov 2023 to Mar 2024
Mapped needs from 80+ page consulting reports; automation cut report time from 3.5 hours to under 30 minutes.

## Technical skills

**Machine learning:** gradient boosting, random forest, calibration, grouped CV, leakage review; scikit-learn, XGBoost, PyTorch
**LLM applications:** RAG (FAISS, ChromaDB, BM25 hybrid search), tool calling, LangGraph, LangChain, LLM evaluation (golden sets, critic checks), Whisper
**Data:** Python (pandas, NumPy), SQL, R, Snowflake, MySQL, SQLite, Census ACS and BLS data, web scraping
**Delivery and BI:** Streamlit, HTML and JavaScript, Netlify, Playwright, Power BI (DAX), Power Apps, ArcGIS, Git

## Education

**MS, Applied Data Science** | Syracuse University | Jan 2025 to Dec 2026
**BSc, Data Science** | Symbiosis Skills and Professional University, Pune | Aug 2019 to Aug 2022

## Conferences

**Tapia Conference (CMD-IT/ACM), Atlanta** | Scholarship recipient | Sep 2026
