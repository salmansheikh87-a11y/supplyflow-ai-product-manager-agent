# SupplyFlow – AI Product Manager Agent

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/salmansheikh87-a11y/supplyflow-ai-product-manager-agent/blob/main/SupplyFlow_AI_Product_Manager_Agent.ipynb)

An AI-powered Product Management workflow that transforms customer feedback into structured product insights, prioritised opportunities, and a Product Requirements Document (PRD).


# SupplyFlow — AI Product Manager Agent

An AI-powered Product Management agent that transforms customer feedback into actionable product insights, prioritised opportunities, and a structured Product Requirements Document (PRD).

## Project Overview

SupplyFlow is a fictional B2B SaaS platform for apparel supplier and production management.

This project demonstrates how AI can support a Product Manager in turning unstructured customer feedback into structured product decisions and documentation.

## Workflow

1. **Customer Feedback Analysis** — Identifies common themes, customer pain points, and underlying problems.
2. **Feature Prioritisation** — Evaluates product opportunities using customer impact, business impact, feedback frequency, and estimated implementation effort.
3. **PRD Generation** — Generates a structured Product Requirements Document for the selected opportunity.

## Technology Stack

- Python
- Google Colab
- smolagents
- Groq API
- Large Language Models (LLMs)

## Running the Demo

The notebook includes two execution modes:

- **Demo Mode:** Loads saved AI-generated results from `demo_outputs.json`. No API key is required.
- **Live AI Mode:** Runs the workflow using the Groq API. Users must provide their own Groq API key through Google Colab Secrets.

Set `DEMO_MODE = True` for the ready-to-run demonstration.

For Live AI Mode, set `DEMO_MODE = False` and add a secret named `GROQ_API_KEY` in Google Colab.

## Project Files

| File | Description |
|---|---|
| `SupplyFlow_AI_Product_Manager_Agent.ipynb` | Main project notebook |
| `demo_outputs.json` | Saved results for Demo Mode |
| `README.md` | Project documentation |

## Notes

- Customer feedback is fictional and created for demonstration purposes.
- AI-generated prioritisation scores are preliminary estimates and require Product Manager review.
- This project demonstrates AI-assisted Product Management workflows, not autonomous product decision-making.
