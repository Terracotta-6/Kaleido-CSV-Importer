Add comprehensive Kaleido CSV profile importer

- Implement section-based parser for Kaleido CSV format
- Extract temperature data (BT, ET, RoR) with time conversion
- Track device parameters (SM, RL, HP, SV) as extra channels
- Map Kaleido events to Artisan roasting phases
- Add event detection for parameter changes
- Include error handling and data validation

This enables Kaleido users to import roasting profiles into Artisan
for advanced analysis and recipe development.
