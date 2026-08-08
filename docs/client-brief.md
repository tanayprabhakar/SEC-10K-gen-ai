# Product Specification — SEC Filing

## Target Audience and Purpose

This application is designed for investment research firms, asset managers, and financial analysts who analyze public companies. Analysts spend a significant portion of their week reading and digesting verbose SEC filings (such as 10-Ks and 10-Qs) before they can produce original investment insights and research reports.

## The Problem

Every equity analyst or investment researcher spends roughly **half of every week** doing manual source-document intake: opening SEC filings, scanning for key sections (risk factors, MD&A, business segments), copy-pasting passages, and comparing disclosures year-over-year.

The intake work is:
- **Time-consuming:** Reading thousands of pages of legalese.
- **Necessary:** Critical details and changes in risk factors cannot be overlooked.
- **Repetitive:** Multiple analysts or firms individually scan and analyze the same reports (e.g., Apple's latest 10-K).
- **A major bottleneck:** Delays the actual, high-value analysis and stock research.

Hiring more analysts does not fix the underlying bottleneck, which scales linearly with the number of covered companies. 

## The Solution

An internal, secure search and retrieval assistant — **SEC Filing** — where any research analyst can:
- **Ask questions in plain English** about any filing in the curated corpus.
- **Get a sourced answer** that cites the specific filing, section, and page.
- **Trust the answer** enough to base downstream financial modeling and investment decisions on it.
- **Use a clean browser interface** with authenticated user accounts (e.g., `@tanayprabhakar.company`).
- **Access their conversation history** to pick up where they left off.

## Example Analyst Questions

The system indexes 10-K/10-Q filings (with a sample corpus of Apple, Amazon, Alphabet, Microsoft, and NVIDIA across fiscal years 2021–2025). The bot must handle questions like these with cited answers and underlying passages:

1. Across Apple's 2021–2025 10-Ks, how did the revenue mix between iPhone, Services, Mac, iPad, and Wearables change, and which category appears to have contributed most to any mix shift?
2. For Amazon, compare AWS operating income and margin against North America and International from 2021–2025. In which years did AWS appear to fund losses or weaker profitability elsewhere?
3. How did NVIDIA describe demand drivers, customer concentration, and supply constraints for its Data Center business from fiscal 2021 through fiscal 2025?
4. Across Microsoft's 2021–2025 filings, what changed in the way the company describes Azure, AI infrastructure, and cloud capacity constraints?
5. For Alphabet, how did Google Search, YouTube ads, Google Network, subscriptions/platforms/devices, and Google Cloud revenue trends differ across the available 10-Ks?
6. Which of the five companies added, removed, or materially changed risk-factor language related to AI, cloud infrastructure, export controls, supply chain concentration, or regulation between 2021 and 2025?
7. For Apple and NVIDIA, what do the filings say about supplier concentration or dependence on third-party manufacturing, and did the wording become more or less urgent over time?
8. Compare capital expenditures and purchase commitments for Microsoft, Alphabet, Amazon, and NVIDIA. What do the filings imply about the scale and timing of AI/cloud infrastructure investment?
9. For each company, summarize the most important geographic revenue exposures disclosed in the latest 10-K, then identify any year-over-year changes that could matter to an analyst.
10. If an analyst asks whether the filings prove that generative AI improved margins for any of these companies, what evidence exists in the corpus, and where should the bot refuse to infer beyond the filings?

## What "Trust" Means

In professional investment research, reputational risk is absolute. The assistant must adhere to strict retrieval-augmented generation (RAG) principles:
- **Never invent facts:** If the answer is not supported by the retrieved filings, state that the information is not available in the corpus.
- **Always cite:** Every factual assertion must link directly to the source filing.
- **Show underlying passages:** The analyst must be able to view the exact text snippets retrieved in one click.

A wrong but confident answer is worse than no answer. Hallucinations are unacceptable.

## Scope & Constraints

- **Corpus:** SEC filings (10-Ks and 10-Qs) for S&P 500 companies.
- **Source:** SEC EDGAR (public domain).
- **Users:** Internal firm analysts and research staff.
- **Login:** Firm/organization email addresses.
- **Hosting:** Small-to-medium cloud footprint (e.g., Railway, Supabase).
- **Out of Scope:**
  - Automated trading recommendations or stock picks.
  - External web sources (no real-time news, social media, or general web searches).
  - Multi-tenant software-as-a-service (SaaS) features (billing, public registration).
  - Dedicated mobile application.
