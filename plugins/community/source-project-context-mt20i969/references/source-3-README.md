# PruneFox Applied UI Kit — Cost overview

An applied, browser-reviewable interface kit that composes the real PruneFox
product **Overview** from modular role components, using the extracted design
tokens in `../../colors_and_type.css`. It is not a static screenshot mock — it
mounts through React and renders live.

## Structure

- `index.html` — the entry surface. Binds tokens (`data-surface="product"` +
  `../../colors_and_type.css`), loads React 18.3.1 / ReactDOM / Babel standalone,
  loads the role components from `components/`, and composes them in an `App`
  shell mounted with `ReactDOM.createRoot`.
- `components/Sidebar.jsx` — task-based navigation rail, workspace switch, account + logout.
- `components/ScopeBar.jsx` — answer-before-filters scope strip (provider, range, comparison, cost basis, freshness, partial toggle).
- `components/MetricGrid.jsx` — question-led summary metric tiles with delta pills.
- `components/TrendPanel.jsx` — daily net-cost trend with a Chart/Table toggle.
- `components/DriversPanel.jsx` — largest cost drivers with share-track bars.
- `components/AnomalyPanel.jsx` — anomaly summary with severity rows and one secondary CTA.

Each component file assigns `window.<Name>` so the browser entry can compose it
without a bundler.

## Usage

To reuse the kit on a new PruneFox product screen:

1. Copy `ui_kits/app/` and keep the `../../colors_and_type.css` link (or repoint it) so the tokens stay bound.
2. Import or compose the role components you need — e.g. build a new page that uses `Sidebar` for the rail and swaps the content column.
3. Add new components under `components/` following the same pattern: define the component, then assign `window.<Name>`, then load and compose it in `index.html`.
4. Keep the `App` shell as the composition example; create additional shells for other routes as needed.

## Design Notes

- Based directly on the source `overview.html` markup, classes, and the synthetic
  Northstar Labs data, so the applied UI matches the delivered prototype.
- Layout: fixed 264px forest sidebar + fluid content (max 1180px), collapsing at 860px.
- Colors and typography come entirely from the extracted tokens — forest ground,
  citrus focus/active accent, green/amber/red status trio, tabular numerics on all
  money/%/date values. Status is always color plus shape (▲/▼, ● High / ◆ Medium).
