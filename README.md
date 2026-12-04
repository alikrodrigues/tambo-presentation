# Tambo — Generative UI for React (tech talk, 15–20 min)

Plain HTML, no build step, no internet needed.

| File | What it is |
|---|---|
| `index.html` | The slide deck (17 slides). The live demo is embedded on slide 10. |
| `demo.html` | The POC: a "Bar Assistant" chat that answers with charts, KPIs and tables. |

## Presenting

Open `index.html` in a browser (double-click works), or serve the folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. With GitHub Pages turned on for the repo, it works from any laptop.

| Key | Action |
|---|---|
| → / Space / PageDown | Next slide |
| ← / PageUp | Previous slide |
| N | Show/hide speaker notes |
| F | Fullscreen |

On the demo slide, click inside the frame to type. Click outside it, then press → to move on.
`demo.html?q=How many beers sold yesterday?` opens the demo and asks right away.

## About the POC

Tambo Cloud stopped answering after Oct 31, 2026, so the demo runs fully in the browser:

- **Registry**: five components (`KpiGroup`, `BarChart`, `LineChart`, `DataTable`, `StockAlert`), each with a name, description and props schema. This is the same shape as Tambo's `components` prop.
- **Tool call**: each answer shows the data tool it "called" (`getSales`, `getStock`, `getPayments`).
- **Agent**: a scripted intent matcher (English and Portuguese) stands in for the LLM.
- **Streaming**: props arrive piece by piece and the component re-renders, like Tambo's props streaming.
- **Data**: generated demo data for a fictional bar, seeded by date, so "yesterday" always means yesterday.

Questions to try: "How many beers sold yesterday?", "Show sales by hour", "Revenue over the last 7 days",
"Top products this week", "What is low in stock?", "Payment methods yesterday", "Quantas cervejas vendemos ontem?".
