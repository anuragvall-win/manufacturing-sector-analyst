# Manufacturing Sector AI Analyst

An AI-powered command-line tool that generates structured manufacturing sector analysis reports for the Indian market. Built with Python and the Claude API (Anthropic).

Enter a manufacturing sector, your budget, and timeline — the tool produces a comprehensive report covering market overview, cost structure, competitive landscape, risks, and AI automation opportunities, tailored to your specific constraints.

## Why I Built This

I am a passionate about starting my own business in manufacturing industry in India. I needed a direction to get started towards and I wanted to build a tool using AI to generate reports regarding different sectors in the manufacturing industry. I added features such as budget feasibility, risks, barriers to entry etc which make it easier to assess a sector. There's an option to download the reports in a document format which will be useful for someone looking to explore this industry.

## What It Does

- Takes three inputs: manufacturing sector, budget (INR), and timeline (months)
- Sends a structured prompt to Claude API with detailed analysis instructions
- Generates a report with 8 sections: Market Overview, Supply Chain Structure, Cost Analysis, Competitive Landscape, Timeline Assessment, Risks, AI Opportunities, and Verdict
- Saves the report as a timestamped text file
- Allows multiple analyses in one session

## Example Output

**Input:**
- Sector: Textile Manufacturing
- Budget: ₹50,00,000
- Timeline: 12 months

**Sample output:** See [examples/sample_report.txt](examples/sample_report.txt)

## Tech Stack

- **Python** — core application logic
- **Anthropic Claude API** — AI-powered analysis engine
- **python-dotenv** — secure API key management

## How to Run

1. Clone this repository:
```bash
   git clone https://github.com/YOUR_USERNAME/manufacturing-sector-analyst.git
   cd manufacturing-sector-analyst
```

2. Install dependencies:
```bash
   pip install -r requirements.txt
```

3. Create a `.env` file with your Anthropic API key:
4. Run the tool:
```bash
   python sector_analyst.py
```

## Architecture
The system prompt defines 8 analysis sections and instructs Claude to tailor its response to the user's specific budget and timeline. This structured prompt engineering ensures consistent, decision-grade output across different sectors.

## Key Design Decisions

- **Structured system prompt over free-form questions** — ensures every report follows the same format, making them comparable across sectors
- **Budget and timeline as inputs** — forces the AI to give specific, contextual advice rather than generic overviews
- **File output** — reports are saved with timestamps so users can compare multiple sectors
- **Defensive input handling** — strips non-numeric characters from timeline input

## What I Learned

I learnt that the system prompt we design enables us to get a relavant and superior output which enables us to derive key insights which are actionable in the real world.

## Future Improvements

- Add comparison mode to analyze two sectors side by side
- Export reports as PDF
- Add cost estimation using real-time commodity prices
- Build a web interface using Streamlit
- Add follow-up question capability for deeper analysis on specific sections

## About

Built as part of an AI engineering learning curriculum. I'm an MBA student at SP Jain School of Global Management, building technical skills to bridge business strategy and AI implementation in manufacturing.