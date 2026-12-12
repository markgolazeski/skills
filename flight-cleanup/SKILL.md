---
name: flight-cleanup
description: On explicit request, turn pasted booking emails and unstructured travel details into a compact itinerary with airport-local times.
---

Return only one plain-text code block. Use three lines per flight leg, with a blank line between entries.

```text
Oct 20 - Oct 21
SEA - PHL
11:01PM PT - 7:00AM ET

Oct 27
PHL - SEA
6:40PM ET - 10:01PM PT
```

- Follow trip order. Keep each connection separate. Collapse repeated copies of the same leg and use the latest clearly confirmed schedule.
- Show the local departure date once when both dates match. Otherwise show both local dates in travel order, honoring next-day markers such as `+1`. Include years for trips spanning calendar years. Clock times alone cannot establish a date change across zones.
- Use uppercase three-letter airport codes. Keep each airport's local clock time and infer its zone from the airport. Prefer broad labels such as PT, MT, CT and ET year-round. Elsewhere use a familiar local abbreviation or a date-correct UTC offset if ambiguous. Convert explicitly UTC times to local dates and times.
- Use a 12-hour clock with two-digit minutes and uppercase AM/PM. Omit airlines, flight numbers, durations, booking references, passenger details and email boilerplate.
- Include stays, hotels, trains and rental cars only when supplied. Insert concise dated lines in trip order, grouping adjacent non-flight items together. Never infer a stay from a gap between flights.

```text
Aug 7 - Aug 9 - Barcelona, Spain
Aug 9 - Train from Barcelona to Madrid
Aug 9 - Aug 11 - Madrid, Spain
```

Use `?` for a missing or unresolved date, airport, time or zone. Preserve a supplied city name if the specific airport is unclear. Avoid guessing or looking up live schedules.
