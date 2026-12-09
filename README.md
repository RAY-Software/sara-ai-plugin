# Local Business Grader

A checkup for any local business in the United States on Google Maps: salons, spas, med spas, clinics, dentists, studios, gyms, restaurants, stores and other local businesses.

You give the business name and city. The plugin looks up that single business on Google Maps and returns a score for its Google Business Profile, reputation, local competitors, website, contact and online booking signals. For businesses that take appointments it also estimates a range of missed bookings with the assumptions shown. The estimate is a planning figure, not a measurement.

## What it connects to

One remote MCP server, `https://mcp.holasara.ai/mcp`, operated by BotBit Inc. It needs no account to use and every tool is read only. Nothing in this plugin runs code on your machine, uses hooks, or reads your environment.

## Tools

- `find_business`: finds up to five candidates by name and city.
- `scan_business`: scans one business and returns the score, gaps, reviews, competitors and booking signals.
- `compare_competitors`: compares the scanned business with nearby competitors.
- `estimate_missed_bookings`: recalculates the missed bookings range with your own assumptions.
- `get_sara_info_link`: returns an informational link about Sara, a booking assistant, for the scan you just ran.

## Skills

Eleven skills guide the checkup: local business checkup, missed bookings audit, Google profile checkup, review health and reply drafts, local competitor snapshot, online booking and website check, after hours coverage, med spa treatment visibility, cosmetic surgery consult funnel, new location scout and weekly monitor info.

## Data and privacy

The plugin uses only public information from Google Maps and the business website. Please do not enter patient or customer data. Scan results are cached for up to seven days, searches for 24 hours, and technical logs are kept up to 30 days. Details: https://holasara.ai/en/privacy#plugin

## Support

Questions or requests: hola@holasara.ai. Terms: https://holasara.ai/en/terms#plugin. More information: https://holasara.ai/en/chatgpt
