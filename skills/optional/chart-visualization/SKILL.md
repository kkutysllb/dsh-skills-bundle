---
name: chart-visualization
description: Create chart images from data with 26 chart types and a guided chart-selection workflow. Use for trend, comparison, part-to-whole, distribution, relationship, flow, hierarchy, map, or tabular visualizations when the user asks for a chart, graph, infographic, or dashboard asset.
license: MIT
---

# Chart Visualization

Turn structured data into a chart image by selecting an appropriate chart type, mapping the data to the documented arguments, and running the bundled generator script. Do not hand-code a chart when a documented chart type fits.

## Workflow

### 1. Choose the chart type

Use the data's job, not the user's guessed chart name:

- **Time series**: `generate_line_chart` for trends, `generate_area_chart` for accumulated trends, `generate_dual_axes_chart` for two scales.
- **Comparisons**: `generate_bar_chart` (categorical) or `generate_column_chart`; use `generate_histogram_chart` for frequency distributions.
- **Part-to-whole**: `generate_pie_chart` or `generate_treemap_chart` (hierarchy).
- **Relationships and flow**: `generate_scatter_chart` (correlation), `generate_sankey_chart` (flow), `generate_venn_chart` (overlap), `generate_network_graph` (node-edge relationships).
- **Maps**: `generate_district_map` (regions), `generate_pin_map` (points), `generate_path_map` (routes).
- **Hierarchies**: `generate_organization_chart` or `generate_mind_map`.
- **Specialized**: `generate_radar_chart` (multi-dimensional comparison), `generate_funnel_chart` (stages), `generate_liquid_chart` (percentage), `generate_word_cloud_chart` (text frequency), `generate_boxplot_chart` or `generate_violin_chart` (distribution), `generate_fishbone_diagram` (cause-effect), `generate_flow_diagram` (process), `generate_spreadsheet` (structured tables and cross-tabulation).

### 2. Read the chart specification

Read the matching file under `references/` before building arguments — for example `references/generate_line_chart.md`. Use only documented fields. Common required fields:

| Tool | Required data fields |
|------|----------------------|
| `generate_line_chart`, `generate_area_chart` | `data[].time`, `data[].value` |
| `generate_bar_chart`, `generate_column_chart`, `generate_funnel_chart` | `data[].category`, `data[].value` |
| `generate_radar_chart` | `data[].name`, `data[].value` (plus `group` when required by the reference) |
| `generate_scatter_chart` | `data[].x`, `data[].y` |
| `generate_sankey_chart` | `data[].source`, `data[].target`, `data[].value` |
| `generate_dual_axes_chart` | `categories`, `series[].type`, `series[].data` |
| `generate_histogram_chart` | `data[]` as numbers |
| `generate_liquid_chart` | `percent` in `[0, 1]` |

Never rename fields into business-specific names the reference does not define, and never invent data or successful chart URLs.

### 3. Generate the chart

Pass one JSON object (or an array of objects) to the bundled script:

```json
{
  "tool": "generate_line_chart",
  "args": {
    "data": [{ "time": "2026-07-20", "value": 50 }],
    "title": "Trend",
    "theme": "default"
  }
}
```

```bash
node <skill-dir>/scripts/generate.js '<payload_json>'
```

`<skill-dir>` is the directory containing this `SKILL.md`. The script accepts inline JSON or a JSON file path and prints the generated chart URL.

### 4. Return the result

Return the image URL or saved image path, the exact `args` used, and any assumptions about missing data. If the generator fails, report the error and the attempted payload; do not claim a chart was produced.

## Runtime requirements

- Node.js 18+ with built-in `fetch`.
- The script posts to the AntV GPT-Vis service (`https://antv-studio.alipay.com/api/gpt-vis`) by default. Set `VIS_REQUEST_SERVER` to use a compatible self-hosted endpoint.
- Map chart tools also require `SERVICE_ID` when using the hosted service that needs a service identifier.
- Network access may be unavailable in a user environment. When it is blocked, say so and either use an already available local plotting environment or return the validated chart spec instead of fabricating an image URL.

## Reference material

Detailed schemas for each chart type live in `references/`. Consult the specific file before acting; the summary above is only a selection guide.

## License

Adapted from [antvis/chart-visualization-skills](https://github.com/antvis/chart-visualization-skills), licensed under the MIT License.
