# carbonlens-sdg13
CarbonLens: AI Carbon Footprint Tracker

SDG 13: Climate Action | Final Project, Artificial Intelligence | Author: Fanaa Jain

CarbonLens is a web app that helps people understand their personal carbon footprint and gives them a ranked, personalised plan to reduce it.

Problem

Most people have little idea how their daily choices (commute, electricity use, diet, flying, shopping) add up to a yearly carbon footprint, or which changes would cut the most emissions. Without that awareness, individual action on climate change stays guesswork. India's per-capita footprint is still low compared with the world average, but it is rising quickly as incomes and energy use grow, so building good habits early matters.

Objective

To make carbon footprints easy to measure and act on: calculate a person's yearly CO₂ emissions, show where they come from, compare them with national and global benchmarks, and recommend the highest-impact reductions.

Features
Footprint calculator: enter commute mode and distance, monthly electricity, diet, flights and shopping spend. The result is shown in tonnes of CO₂e per year.
Category breakdown: a colour-coded bar shows how much each area contributes.
Benchmark comparison: compares your total with the India average (about 2.0 t), the world average (about 4.7 t) and the 2030 target (2.3 t).
AI recommendation engine: generates tips based on your own inputs and ranks them by CO₂ saved per unit of effort (Easy, Medium, Hard).
What-if planner: tick the tips you will follow and see your projected footprint, the tree-equivalent, and the gap to the 2030 target.
Monthly log: save each month's footprint and view the trend.
Responsive, with light and dark mode: works on phones and desktops.
How it works
User inputs are converted to yearly emissions using emission factors (for example, grid electricity of 0.71 kg CO₂/kWh and petrol car of 0.17 kg CO₂/km).
A rule-based recommendation engine checks the user's profile and calculates the CO₂ saving for each applicable action.
Each action gets a score of (CO₂ saved ÷ effort), and the tips are sorted by that score.
Selected actions are subtracted from the total to project the user's reduced footprint.

Emission factors are approximate and are meant for awareness, not for official reporting.

Technology stack
HTML5, CSS3 and JavaScript (no frameworks, no backend)
Rule-based AI recommendation and scoring engine
Google Fonts (Bricolage Grotesque, Source Sans 3)
Hosted with GitHub Pages
Run locally
Download or clone this repository.
Open index.html in any modern browser. No installation is needed.
git clone https://github.com/fanaajain/carbonlens-sdg13.git

Future scope
LLM-powered climate coach chatbot for personalised advice
Scan electricity bills and receipts to fill in data automatically
Mobile app with daily check-ins and streaks
Region-specific emission factors and live grid data
User accounts, cloud sync and long-term history
Community challenges, team leaderboards and carbon offset partners
Data sources for emission factors

Approximate values based on public data from the Central Electricity Authority (India), IPCC, and Our World in Data. Please verify against the latest editions before citing.

Author
Fanaa Jain
