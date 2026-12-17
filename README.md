# NovaWrite AI – Intelligent SEO Content Automation

An AI-powered content automation workflow built with Make.com to streamline SEO research, competitor analysis, AI article generation, and HTML quality review.

## Project Overview

NovaWrite AI automates the blogging workflow from topic research to article generation and quality review through an eight-module automation system.

## Workflow Architecture

### 01. Topic Trigger
Google Sheets detects new blog topics and starts the automation.

### 02. Google SERP Research
SerpAPI collects Google search results for the selected topic.

### 03. Competitor Iterator
Processes competitor URLs individually.

### 04. Competitor Page Reader
Jina Reader extracts content from competitor webpages.

### 05. Competitor Content Aggregator
Combines extracted competitor content into a consolidated research dataset.

### 06. SEO GEO AEO Research
OpenAI performs structured keyword, search-intent, competitor, SEO, GEO, and AEO research.

### 07. SEO Article Writer
OpenAI generates a structured HTML article based on the research output.

### 08. HTML Quality & SEO Reviewer
Reviews the generated article's structure, SEO elements, and content quality.

## Technology Stack

- Make.com
- OpenAI
- Google Sheets
- SerpAPI
- Jina Reader
- HTML5

## Key Features

- Automated Google SERP research
- Competitor content extraction and analysis
- SEO, GEO, and AEO research
- AI-powered article generation
- Structured HTML output
- Automated content quality review
- End-to-end workflow orchestration

## Example Output

**Sample Article:** Italy at Christmas: Where to Go, What to See and How to Plan

The workflow generated a structured HTML travel article featuring headings, a table of contents, tables, itinerary sections, and FAQs.

## Project Presentation

[View NovaWrite AI Portfolio Presentation](https://docs.google.com/presentation/d/1XrCFF6buD07HXvr-BcFBL1523eoEF9yVBjiItzecp4w/edit?usp=sharing)

## My Contribution

- Designed the eight-module automation architecture.
- Configured Make.com integrations.
- Developed AI research and writing prompts.
- Implemented article generation and quality review.
- Tested the end-to-end workflow.

## Project Status

Initial implementation and workflow testing completed. Further content validation and quality improvements are ongoing.
