# AI-powered-multi-agent-procurement-system
An AI-powered multi-agent procurement system built with CrewAI that automates product discovery, web search, AI scraping, product comparison, and professional procurement report generation using Tavily, ScrapeGraphAI, and modern LLMs.
# AI Procurement Agent using CrewAI

## Overview

AI Procurement Agent is a multi-agent procurement automation system built with CrewAI. The system searches for products across multiple e-commerce websites, extracts detailed product information using AI-powered web scraping, compares available options, and automatically generates a professional procurement report.

The project demonstrates how multiple AI agents can collaborate to automate an end-to-end purchasing workflow, from search query generation to final procurement recommendations.

---

## Features

* Multi-Agent Architecture using CrewAI
* AI-generated search queries
* Product search using Tavily Search API
* AI-powered web scraping using ScrapeGraphAI
* Product comparison across multiple e-commerce websites
* Automatic product ranking and recommendations
* HTML procurement report generation
* Knowledge integration using CrewAI Knowledge Sources
* Structured outputs using Pydantic models
* Compatible with Google Colab

---

## Workflow

```
User Request
      │
      ▼
Search Query Recommendation Agent
      │
      ▼
Search Engine Agent
      │
      ▼
Web Scraping Agent
      │
      ▼
Procurement Report Agent
      │
      ▼
Professional HTML Report
```

---

## Agents

### Search Queries Recommendation Agent

Generates optimized search queries based on:

* Product name
* Country
* Preferred websites
* Target language

---

### Search Engine Agent

Searches multiple search queries using Tavily Search and filters irrelevant or low-confidence results.

---

### Web Scraping Agent

Visits each product page and extracts:

* Product title
* Product image
* Product URL
* Current price
* Original price
* Discount percentage
* Specifications
* Recommendation score
* Recommendation notes

using ScrapeGraphAI.

---

### Procurement Report Author Agent

Generates a professional procurement report including:

* Executive Summary
* Introduction
* Methodology
* Product Comparison
* Analysis
* Recommendations
* Conclusion
* Appendices

The report is generated as a Bootstrap-powered HTML page.

---

## Technologies

* Python
* CrewAI
* CrewAI Tools
* Tavily Search API
* ScrapeGraphAI
* Pydantic
* Sentence Transformers
* HuggingFace Embeddings
* AgentOps
* Bootstrap

---

## Project Structure

```
.
├── ai_agent_101.py
├── ai-agent-output
│   ├── step_1_suggested_search_queries.json
│   ├── step_2_search_results.json
│   ├── step_3_search_results.json
│   └── step_4_procurement_report.html
├── README.md
└── .gitignore
```

---

## Installation

```bash
pip install -U crewai crewai-tools agentops sentence-transformers
pip install tavily-python scrapegraph-py
```

---

## Environment Variables

Create the following environment variables or configure them using Google Colab Secrets.

```
OPENAI_API_KEY

OPENROUTER_API_KEY

GROQ_API_KEY

XAI_API_KEY

HF_TOKEN

TAVILY_API_KEY

SCRAPEGRAPH_API_KEY

AGENTOPS_API_KEY
```

---

## Example Usage

```python
crew_results = await rankyx_crew.kickoff_async(
    inputs={
        "product_name": "coffee machine for the office",
        "websites_list": [
            "www.amazon.eg",
            "www.jumia.com.eg",
            "www.noon.com/egypt-en"
        ],
        "country_name": "Egypt",
        "no_keywords": 10,
        "language": ["English", "Arabic"],
        "score_th": 0.10,
        "top_recommendations_no": 10
    }
)
```

---

## Output

The system generates:

* Suggested search queries
* Search results
* Structured product information
* Final procurement report in HTML

---

## Future Improvements

* Support additional search providers
* Price history tracking
* Product review analysis
* RAG-based company procurement policies
* Vendor scoring
* Multi-currency support
* Cost optimization algorithms
* Interactive dashboard

---

## License

This project is released under the MIT License.
