# Canada Builds the Resources, America Builds the AI?

An interactive data-storytelling project exploring the relationship between Canada's natural-resource and energy advantages and the concentration of artificial-intelligence investment and infrastructure in the United States.

**Project type:** Scrollytelling / data visualization  
**Geographic focus:** Canada and the United States  
**Period covered:** Primarily 2015–2025, with selected 2026 reporting and forward-looking infrastructure estimates  
**Built with:** HTML, CSS, JavaScript, and Scrollama  
**Narration:** AI-generated voice-over created with ElevenLabs

---

## Project overview

Artificial intelligence may appear to be a purely digital industry, but its development depends on a physical value chain: minerals, electricity, data centres, computing infrastructure, investment, and skilled workers.

Canada has significant natural-resource and energy advantages and is closely connected to the United States through trade and electricity infrastructure. At the same time, AI investment and the scale of the technology industry are much more concentrated in the United States.

This project investigates a central question:

> **Canada has many of the resources needed to power the AI revolution. But will Canada build the AI economy—or simply supply it?**

The story follows the value chain from Canada's trade relationship with the United States, through critical minerals and electricity, to AI investment, computing capacity, and the implications for workers. It uses interactive visualizations and short narrated transitions to make the research accessible as a guided visual story.

The project is an investigation of economic relationships and the distribution of value. It does **not** claim that Canadian electricity directly powers particular American AI systems or data centres.

---

## Research question and narrative

The original brainstorming framed the story as:

**Canada → minerals → energy → infrastructure → U.S. technology companies → AI economy → where does the value actually stay?**

The intended progression was to move from Canada's established trade relationship with the United States, to the physical inputs that support digital infrastructure, and then downstream to investment and computing capacity.

The final experience presents this investigation in five chapters:

1. **Trade dependence** — How much of Canada's merchandise exports go to the United States, and how has that relationship changed?
2. **Critical minerals** — What does Canada supply, and where does it sit in the mineral value chain?
3. **Electricity** — How connected are Canada and the United States through cross-border electricity trade?
4. **AI investment** — Where is private AI investment and newly funded AI-company activity concentrated?
5. **People and the changing workforce** — What do emerging employment trends suggest about the changing entry-level path into coding-intensive work?

The project closes by asking whether Canada can turn its upstream strengths into more domestic downstream value.

---

## Key findings explored

The visual story brings together several findings from the underlying research:

- **Trade:** The U.S. share of Canadian merchandise exports was 77.2% at its 2023 peak, 75.9% in 2024, and 71.7% in 2025. The 2025 change provides a starting point for discussing trade diversification.
- **Critical minerals:** Canada's mineral sector generated approximately C$51.1 billion in sales in 2023. The project examines the difference between upstream primary products and more processed mineral products, as well as the importance of the U.S. as a destination market.
- **Electricity:** Canada exported more electricity to the United States than it imported in the years examined. The project uses this trade relationship to show that the two countries already operate within a highly connected electricity market.
- **AI investment:** The comparison highlights the substantial difference in private AI investment and newly funded AI companies between the United States and Canada.
- **Computing infrastructure:** The project contrasts Canada's developing data-centre capacity with much larger projected requirements, while distinguishing proposed projects and planning estimates from confirmed installed capacity.
- **Workers:** Employment indicators point to pressure on junior coding-related opportunities. The project treats these trends as evidence of a changing labour market, not proof that AI alone caused the changes.

Figures are presented in the context of their respective datasets and reporting periods. Currency, definitions, and measurement periods differ across sections; see **Data notes and limitations** below.

---

## Data sources and references

The following sources were identified in the project research and used to support the analysis. The links below lead to the original publishers or source pages wherever possible.

### 1. Canada–United States merchandise trade

**Statistics Canada — Table 12-10-0171-01: Canadian international merchandise trade by country and product section**

https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=1210017101

Used to examine Canada's merchandise exports by trading partner and product section. The U.S. share of Canadian exports is calculated as:

```text
U.S. share of Canadian exports =
(Exports to the United States / Exports to all countries) × 100
```

The brainstorming specified annual data for 2015–2025, using exports, the United States and all countries, and all products/product sections.

### 2. Critical minerals and mineral trade

**Natural Resources Canada — Mineral trade**

https://natural-resources.canada.ca/maps-tools-publications/publications/mineral-trade

Used to investigate Canada's mineral trade, including export values and destination markets. The research considered minerals such as copper, nickel, and aluminum, and the position of Canadian production in the wider mineral value chain.

The analysis distinguishes between primary mineral products and more processed or semi-fabricated products where the source data allows. This helps frame the question of whether Canada captures more value through processing and downstream activity.

### 3. Canada–United States electricity trade

**Canada Energy Regulator — Electricity trade summary**

https://www.cer-rec.gc.ca/en/data-analysis/energy-commodities/electricity/statistics/electricity-trade-summary/index.html

Used to compare electricity exported from Canada to the United States with electricity imported from the United States to Canada. The brainstorming proposed annual data covering 2016–2025.

The visualization is intended to show the scale and direction of cross-border electricity trade. It does not establish that specific Canadian electricity exports are consumed by U.S. AI data centres.

### 4. AI investment and AI companies

**Stanford Institute for Human-Centered Artificial Intelligence — 2026 AI Index Report, Economy chapter**

https://hai.stanford.edu/ai-index/2026-ai-index-report/economy

Used for the Canada–United States comparison of private AI investment and the number of newly funded AI companies. This section shifts the story from physical resources and energy toward the capital and companies building the AI economy.

### 5. Canadian computing infrastructure and data-centre capacity

The project also draws on Canadian reporting about data-centre capacity and proposed infrastructure projects, including reporting by **The Canadian Press / CP24 (July 2026)** on government documents.

This material is used to provide context on Canada's current and prospective computing infrastructure. Installed capacity, projected demand, and proposed projects are different measures and should not be treated as interchangeable.

### 6. Employment and the impact of generative AI

**Statistics Canada — Canadian employment trends in the era of generative AI**  
*The Daily / Statistics Canada, 2026; publication series 36-28-0001.*

This research supports the final chapter's discussion of coding-intensive employment and junior job opportunities. The visualization uses the reported trends to prompt discussion about the changing early-career labour market. It does not attribute every observed employment change to generative AI.

### Additional project context

The brainstorming document also considered OECD AI venture-capital reporting as a possible source for the AI investment comparison. The final project uses the Stanford AI Index as its principal AI investment source.

---

## Technology and implementation

| Technology | Role in the project |
|---|---|
| HTML5 | Page structure and content |
| CSS3 | Layout, typography, responsive styling, transitions, and visual presentation |
| Vanilla JavaScript | Interactions, chart updates, navigation, and narration synchronization |
| [Scrollama](https://github.com/russellgoldenberg/scrollama) 3.2.0 | Scroll-driven chapter and step activation |
| SVG | Custom charts and data visualizations |
| Intersection Observer | Scroll observation fallback and supporting viewport behaviour |
| HTML audio | Playback of the embedded narration |
| [ElevenLabs](https://elevenlabs.io/) | AI-generated voice-over |
| [Unsplash](https://unsplash.com/) | Hero/visual imagery |

The project is implemented as a standalone HTML experience. The chart visuals and interaction logic are embedded in the page rather than being generated through a separate application framework or build pipeline.

### Scrollytelling and interaction

The page uses a scrollytelling layout: as readers scroll through the narrative, Scrollama detects the active story step and JavaScript updates the corresponding visual state. This connects the written explanation and data visualization, allowing the audience to follow the argument in sequence.

The experience includes:

- Scroll-triggered chapter and visualization changes.
- Custom SVG-based charts and visual elements.
- Interactive chart details and tooltips where provided.
- A narration player with play, pause, and restart controls.
- Narration timing coordinated with the story sections.
- A visual progress indicator.
- A fallback based on browser scroll-observation functionality.

### AI-generated narration

Short voice-over segments were generated using ElevenLabs and embedded in the HTML experience. The narration is used at selected transitions rather than reading every paragraph aloud, helping guide the audience without overwhelming the visual story.

---

## Running the project locally

No package installation or build step is required.

1. Download or clone this repository.
2. Keep the HTML file and `README.md` in the same folder.
3. Open `index.html` in a modern web browser.

The page loads Scrollama from a CDN, so an internet connection is required for that external library. The narration audio is embedded in the HTML file.

---


## Data notes and limitations

- **Merchandise trade:** The export-share calculation uses merchandise exports. It should not be interpreted as a measure of all Canadian economic activity or all trade in services.
- **Trade figures and revisions:** Statistics Canada tables may be revised. Values and percentages can differ slightly between source tables, releases, and reporting dates. The visualization should be read alongside the cited source.
- **Mineral categories:** Mineral products are not all at the same stage of processing. Comparisons between primary and semi-fabricated products are intended to illustrate differences in value-chain position, not to imply that every mineral follows the same production pathway.
- **Electricity:** Net exports are calculated as exports minus imports. Electricity trade data demonstrates cross-border flows and market integration; it does not identify the final consumer of exported electricity.
- **AI investment:** Investment figures are reported in U.S. dollars in the source material. They should not be directly compared with Canadian-dollar trade and mineral figures without accounting for currency and differences in definitions.
- **Data-centre capacity:** Installed capacity, estimated future demand, and proposed projects represent different statuses. Proposed project capacity is not the same as operational capacity or a guaranteed forecast.
- **Employment:** The employment findings are descriptive trends. They do not establish that generative AI is the sole cause of changes in hiring or employment outcomes.
- **Time periods:** Not every dataset covers the same years. Some sections use annual historical data, while others use the latest available reporting or forward-looking estimates.
- **Approximate values:** Where the story uses rounded, derived, or approximate values, they are intended to make the comparison readable. Consult the original source for exact values and definitions.

---

## Research and design approach

The project began with a brainstorming exercise that developed the central value-chain question and mapped the intended story sections to datasets, visuals, and audience takeaways.

The early outline proposed a progression from trade dependence to resource exports, critical minerals, electricity, AI investment, and domestic computing capacity. The final published story brings these ideas together in a five-chapter narrative and adds a workforce perspective to explore who may benefit from, or face disruption in, the changing AI economy.

The design prioritizes a guided narrative over a dashboard of disconnected charts. Each visualization is introduced in context and contributes to the larger question of where economic value is created and retained.

---

## Disclaimer

This project was created for educational and portfolio purposes. It is an independent data-storytelling project and is not affiliated with or endorsed by the organizations whose data and research are cited. Interpretations are based on the cited sources and the analysis presented in the visualization. Readers should consult the original publications for full methodology, definitions, and updated figures.
