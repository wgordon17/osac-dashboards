# OSAC Dashboards

GitHub Pages dashboards for OSAC working groups, published at
https://wgordon17.github.io/osac-dashboards/.

## Dashboards

- **OSAC PR Dashboard:** `/pr-dashboard/`
- **Storage WG PR Dashboard:** `/storage-pr-dashboard/`
- **Connectivity & Fabric WG PR Dashboard:** `/connectivity-pr-dashboard/`
- **Storage PR Kanban (pilot):** `/storage-pr-kanban/`

## Local verification

```bash
python3 -m unittest discover -s tools/pr-notify -p 'test_*.py'
python3 tools/test_generate_site_index.py
node tools/test_pr_dashboard.js
```
