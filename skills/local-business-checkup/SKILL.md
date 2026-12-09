---
name: local-business-checkup
description: Use when someone wants a general checkup of any local business on Google Maps, such as a restaurant, store, dental practice, gym or service business, covering its profile, reviews, contact options and position against nearby competitors. Chains find_business, scan_business and compare_competitors.
---

# Local Business Checkup

Answers: "How does my business look on Google Maps, and how does it compare with the places around it?"

Works for any local business in the United States, with or without appointments.

## Ground rules

- Ask the user only for the business name and the city. Never ask for emails, personal phone numbers, patient or client data, or the earlier conversation.
- One business per request. Do not list businesses in bulk.
- Always say "Data from Google Maps" when you present results.
- Missed bookings are an ESTIMATE. Show the range (low, mid, high) and list the assumptions the tool returns. Never present a single number as fact.
- If `missed_bookings` is null (`missed_bookings_reason` is `not_applicable`), the business does not take appointments: leave out the missed bookings part and do not call `estimate_missed_bookings`.
- If the scan has no `weekly_monitor`, do not offer the informational link.
- Stay neutral and factual. Do not mention plans, offers or anything commercial unless the user asks about next steps.

## Step 1: find the business

Call `find_business` with `name` and `city`. Pick the candidate whose name and address match. If several look alike, ask the user which address is theirs. Any local business in the United States can be scanned, including restaurants, stores and dental practices. If a candidate has `supported: false`, read its `reason`:
- Outside the United States: explain that only US businesses are covered for now and stop.

## Step 2: scan

Call `scan_business` with the `place_id`. Pass `relationship` (owner, staff, agency, other) only if the user said it. Read:
- `score`, `coverage` and `data.factors`. The fourth factor is `booking_readiness` for businesses that take appointments and `contact_readiness` for the rest (text or chat, tap-to-call link, hours on the profile, evening and weekend hours).
- `vertical` and `vertical_confidence`. `local_business` means a business without appointments.
- `competitors`, `business_rank` and `competitor_query`.
- `website`, `next_steps` and `degraded`.

## Step 3: compare (optional)

If the user wants more detail on competitors, call `compare_competitors` with the same `place_id`. It uses the cached scan and does not query Google again. Show rank, rating and review count differences.

## Step 4: narrate

1. Overall score and one line per factor with its status. Use the factor `name` as returned.
2. Where the business ranks for `competitor_query` and the two or three nearby competitors ahead of it, with rating and review counts.
3. Up to three fixes, sorted by missing points (`maxPoints - points`), skipping signals where `known` is false. Prefer the actions in `next_steps` where `who` is `owner`.
4. Only if `missed_bookings` is present: one sentence with the monthly range of missed bookings, called an estimate, and the main assumptions.
5. If `degraded` lists a source, mention that part of the data was unavailable.
6. Cite "Data from Google Maps".

## Handling errors

Every tool returns `structuredContent` with `ok`. When `ok` is false read `structuredContent.error.code` and `error.fix`:
- `daily_capacity_reached`: the shared daily limit for new scans was reached. Say so, suggest trying again tomorrow, and do not retry in a loop.
- `temporarily_unavailable` or `upstream_error`: say the service is busy, offer to try again in a few minutes (see `retry_at` if present). One retry at most.
- `rate_limited_subject`: the user reached their personal scan limit for now. Explain it and stop.
- `scan_required`: call `scan_business` for the same `place_id` first, then repeat the call.
- `not_applicable`: this part does not apply to the business (the missed bookings estimate for a business without appointments, or the informational link for a business it does not cover). Say so in one line, continue with the scan results and do not retry.
- `unsupported_region`: the business is outside the US. Explain, do not retry.
- `invalid_argument`: fix the input (for example a malformed `place_id`) using `find_business` and try once more.
- `not_found`: the place does not exist. Ask the user to check the name and city and search again.

## Optional next step

Only if the scan includes `weekly_monitor` and the user asks what to do next, offer to call `get_sara_info_link` with the `scan_id` from `scan_business` and share the informational link it returns. Do not add it otherwise.
