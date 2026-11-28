# Changelog

## 1.5.0

- **A Quarter range.** Between Days and Months, Quarter shows the last 13 weeks. Temperature, wind, pressure and humidity are drawn as daily averages inside their daily range; sunshine, rain and lightning are totalled by week. The weeks are seven-day blocks that end today, so every week is whole and the last one is this week so far. Hover reads a day, or a week's total, and the table lists the 13 weeks with their highs, lows, averages and totals.
- **Quarter shares the daily record with Months**, so switching between the two fetches nothing new. It fills in as history accumulates: a new station shows its first days at the right of the axis.
- `range: quarter` opens the card on it.

## 1.4.1

- **The card always draws on arrival.** When Home Assistant handed the card its data before placing it on the page, it stayed blank until the next update, and a dashboard reopened from the menu could come back frozen. It now draws the moment it is placed, and restarts cleanly when a dashboard is reopened.

## 1.4.0

- **The chart is drawn on the card.** The grey wells behind the strips are gone: each strip has its gridlines and, under bars, a floor, and nothing else. A new strike lights the strip itself.
- **One rule for forecast marks.** A forecast is outlined where a measurement is filled: the rain and sunshine bars, the daily temperature ranges, and the key beside the credit.
- **The ranges are tabs.** Hours, Days, Months and Years are words with a rule under the one in force; Table and CSV keep their buttons.
- **Daylight on the axis.** A ribbon in the sun's colour marks daylight along the time axis, and night is where it stops.
- **Colour.** The wind green sits with the other colours instead of darker than all of them, and the Live dot and the dial's petals follow. In dark mode the wind line, the wet-bulb dots and the sun's amber are chosen for the dark surface rather than brightened.
- **The dial speaks for itself.** The caption under the wind readings is gone; the dial's tooltip still names each mark, and a rose still filling in says so for its first day.

## 1.3.1

- **A strike lights the strip.** When the station reports a new lightning strike, the lightning chart lights faintly, as a distant flash would, and settles over a second and a half. Once per strike, in every range, never on first paint, and off under reduced motion.

## 1.3.0

- **A change of range crossfades.** Hours to Days, or chart to table, fades the old chart out over the new one in a fifth of a second; the rest of the page, and the button that was pressed, are left where they are. A refresh of the history crossfades the same way.
- **A finger reads the chart.** On a phone or tablet, touch a plot and drag: the crosshair and the readings follow the finger, across every strip, and let go when it lifts. A drag up or down still scrolls the page.
- **Figures that change crossfade**, in tabular digits, so the temperature, the headlines and the wind and sun readings never jump or nudge their units.
- **A first-visit hint.** Until the first reading, the chip on the axis says "Hover or ← → to read" (or "Drag to read" on a touch screen), in the widest gap between the labels, on a browser's first three visits; a reading retires it for good.
- **High contrast.** Under forced colours the charts, the dial and the scales keep their own colours; a request for more contrast darkens the secondary text and the grid.

## 1.2.0

- **The sentence speaks like a person.** "Cool, dry and still tonight" instead of "Cool and dry tonight. Calm."; it stops calling the air dry while it rains; and it no longer reports a steady pressure, only one that is moving.
- **The Sun instrument names its moments.** "Dawn" and "Dusk" through civil twilight, "Golden hour" while the sun is within six degrees of the horizon, and "Sunrise in 24 min, at 6:37 AM" when the moment is within the hour.

## 1.1.1

- **The sentence knows the hour.** "Mild and sticky this afternoon", "Cool and dry tonight": the first clause places its reader in the day.
- **A gentler first paint.** The charts, the dial and the headlines fade in over a third of a second when history first arrives, instead of popping in. Off when the system asks for reduced motion.

## 1.1.0

- **Visual editor.** The card can be configured from the dashboard editor; every option has a field and a note.
- **A demo.** `demo/` runs the card against an invented station in a browser, with no Home Assistant needed. It is served at https://treehouse-00.github.io/tempest-station-card/demo/.
- **First-run states.** On install day the card no longer shows a high and low at the same minute, "0 min" of pressure history, or a 0.0 kWh/m² sun total before any sunlight has been recorded.
- **Calm wind.** The needle rests at Beaufort 0 instead of pointing with conviction.
- **CSV.** The table view can download its rows.
- **Lighter on Home Assistant.** The card recomputes only when one of its own entities, the forecast or the theme changes, not on every state change in the house.
- **Plain errors.** When the recorder's statistics can't be read, the card says so in words and keeps the live readings.
- **Printing** drops the controls and keeps the charts.
- **Fixes for other homes.** Hours line up with local hour boundaries in half-hour time zones; today's sunshine bar in Days and Months is what has been measured so far, not a full day of the morning's average; the recent-wind ring no longer empties in steady wind; "No rain" is not shown when there is no rain history yet; kPa and psi pressures get sensible decimals; missing units follow the home's unit system; the lightning alert speaks in km where the station does; the Today marker in Years lands on the right day late in the month.
- **Sturdier.** Changing the station or forecast in the editor starts clean; a failing statistics call is shown and retried after five minutes instead of on every redraw; nothing runs while the card is off the page; a forecast entity that appears later is picked up.
- The `elevation` option is gone: it never changed what was shown. Pressure is the station's own reading.
- Dead code and stale comments removed.

## 1.0.0

First release: the reading now in plain words with six scales, the wind dial and sun figure, and a meteogram over hours, days, months or years that fits a laptop screen.
