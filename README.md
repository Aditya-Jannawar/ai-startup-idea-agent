# AI Startup Idea Agent

This project is an AI-powered workflow that discovers startup opportunities automatically by analyzing real user pain points.

The system collects problems from Reddit, checks existing solutions on Product Hunt, and uses Google Gemini to identify market gaps and generate startup ideas.

## Workflow

Reddit → Pain Points
Product Hunt → Competitor Search
Gemini → Market Gap Analysis

## Example Output

The AI agent identifies:

* Problems already solved (skip)
* Unsolved market gaps
* Suggested startup idea
* Revenue model
* Difficulty level

Example:

Product Idea: AgentShift
Problem: AI replacing support jobs
Solution: Reskilling + job transition platform

## Tech Stack

* n8n (workflow automation)
* TinyFish Web Agent
* Google Gemini API
* Docker

## Use Cases

* Startup idea discovery
* Market research automation
* AI business analysis
* founder tools

## How to Run

1. Run n8n using Docker
2. Import the workflow JSON
3. Add TinyFish API key
4. Add Gemini API key
5. Execute workflow

## Future Improvements

* Add Twitter validation
* Add HackerNews analysis
* Add automated MVP generation
* Add market scoring

---

Built while experimenting with AI agents and automation workflows.
