# AWIP Production Calculator

A single-file web app for running the economy and tank production of the nation RP *A World In Peril*: countries, civilian and military factories, tank designs, specs by era, debt, mobilization, turn reports for Discord, and saving to Google Sheets.

**Current version: v6.17**

## Getting it

- **Latest:** download [`index.html`](index.html) (on its page, press the download button) and open it in your browser.
- **A specific version:** every release is kept in [`versions/`](versions/) as `AWIP-Production-vX.Y.html`. Each version is also tagged (`v6.17` and so on).

Open the file from your computer, not from a website preview: Discord webhooks and Google Sheets only work from a copy you run yourself (or from GitHub Pages, below).

## Saving your campaign

- **In the browser:** the app saves itself as you work, in the browser you're using. A different browser or computer starts empty.
- **Google Sheet (recommended):** press **Google Sheet** at the top and follow the steps. You paste a small script into your own Google Sheet once; after that the app saves there automatically after every End turn, with readable tabs (Countries, Tanks, Eras, Turn log) and a full copy that **Load from sheet** brings back on any computer. The window also has the **Key**: use the same key on every computer that saves to the sheet.
- **JSON files:** **Export JSON** / **Open JSON** still work as a manual backup.

Campaign files, webhooks and the Google Sheet key are never stored in this repository.

## Discord

- Each country can have its own channel webhook (Countries → **Discord webhooks…**). **Send to Discord** posts that country's turn report; **Send everyone** posts them all; **Remind not done…** nudges player countries that haven't ticked their turn done.
- Era base specs have their own webhook on the Specs tab, and are posted automatically when End turn starts a new era.

## GitHub Pages (optional)

If this repository is public, **Settings → Pages → Build and deployment → Deploy from a branch → `main` / (root) → Save** gives the app a web address (`https://lusciousluchs.github.io/awipcalculator/`) you can open from any device. Each device keeps its own browser save, so use the Google Sheet to share one campaign between them.

## Changelog

### v6.17 · Google Sheet key box
*2026-11-30*

- The Google Sheet window shows the key and lets you type one in, so a sheet set up elsewhere (or a second computer) can use the same key.

### v6.16 · More than one Google Sheet
*2026-11-30*

- Keep a list of Google Sheets and switch which one the app saves to and loads from. Each is named after the sheet when you press Test.

### v6.15 · Google Sheet saves, turn reminders
*2026-11-30*

- Save the campaign to your own Google Sheet: readable Summary, Countries, Tanks, Eras, Turn log and Saves tabs, plus a full copy that Load from sheet reads back. Saves automatically after End turn and a minute after changes.
- Remind not done… on the Overview posts a reminder to each player country that hasn't ticked its turn done, with a message you can edit.

### v6.14 · Safer End turn, focus bonus
*2026-11-28*

- End turn asks for a second click and then locks for a moment, so a double click or the Enter key can't end two turns. The button says which turn it ends.
- Discord reports start with the results of the turn just played (income, deliveries, factories), so reports sent after End turn show what happened.
- Focus now adds as well as subtracts: the focused side gets a bonus (default +5 mm) and the other side the penalty (−5 mm). Both are set on the Specs tab.

### v6.13 · Clearer spec labels
*2026-11-24*

- Reports and era posts say Penetration max and Maximum gun size instead of Guns and Max guns.
- Fixed the spec boxes on the Country tab cutting off the number.

### v6.12 · Paste specs fixed
*2026-11-23*

- Paste specs… no longer tries to read max bore or caliber, which was mixing them up with penetration. It reads penetration, armor and vehicle classes; set max bore and caliber in the Guns table.

### v6.11 · Easier gun and armor specs
*2026-11-19*

- Light, medium and heavy guns each have their own max bore and max caliber (L/##), next to their penetration.
- The Specs tab lists the eras at the top; Edit opens one era below with a Guns table (penetration, max bore, max caliber, barrel length) and an Armor table.
- A max gun set for a whole era in 6.9 or 6.10 moves onto its heavy class.

### v6.10 · Era specs webhook
*2026-11-19*

- Era specs have their own Discord webhook, set on the Specs tab, and are only posted there (no longer to every country's channel). A Test button checks it.

### v6.9 · Era specs for Discord, max gun, vehicle classes
*2026-11-19*

- Vehicle classes for each era with minimum and maximum crew, weight (t), fuel (L) and ammo (rounds). Add and remove your own classifications, and copy one or all of them to other eras.
- Each era has a maximum gun: bore in mm and caliber as L/## (barrel length in bore diameters).
- Specs tab: Copy for Discord, Paste specs… and Send to Discord for any era's base specs.
- An optional announcements webhook for era specs; without one they go to every country's channel.
- When End turn starts a new era, its base specs are posted to Discord automatically (can be turned off).
- Country reports and the Country tab show the era's max gun.

### v6.8 · Webhooks that stay saved
*2026-11-19*

- Webhooks are saved in Export JSON files, and Open JSON brings them back, so they survive a new copy of the app or a different browser. A tick box in Discord webhooks… leaves them out of files you share.
- Webhooks also match countries by name, so they still work after a country is removed and added again or imported from the map.
- Webhook URLs with an API version or thread id are accepted, and the app says when the browser won't save them.

### v6.7 · Factory counts in Discord reports
*2026-11-19*

- Reports now list military and civilian factories against their limits, factories being built, off-map factories and the land-area limit.

### v6.6 · Tank storage
*2026-11-17*

- Store tanks from service: stored tanks cost no upkeep.
- Reactivate… brings them back into service after a number of turns the GM sets for each order (default in Date & settings, 0 = straight away). Orders can be cancelled.
- Stored tanks can be sent to another country, salvaged or removed. Sent tanks can arrive in service or in storage.
- Storage shows on the Production tab, the country card, the Discord report and the turn log.

### v6.5 · Production caps
*2026-11-17*

- Cap a turn: the most of a design that can be made each turn, free and bought together. Set it on Production or in the design editor.
- Max in service: production of a design stops once the country has that many in service.
- Capped lines are marked on Production, in the Discord report and in the turn log.

### v6.4 · Version number and changelog
*2026-11-17*

- The version is shown under the title, and What's new lists every change since the first release.

### v6.3 · Mobilization, infrastructure and debt controls
*2026-11-17*

- Five levels of economy mobilization (Peace Time 5% to Total War 85% of GDP to the treasury) and five infrastructure levels (+5% each), plus each country's own ± adjustment, capped at 100%.
- Drafts: higher mobilization slows civilian output (up to −30%) and military factories (up to −15%). All levels are adjustable.
- Per-country extra interest on loans and per-country borrowing limit, for punishing factory spam.
- Existing countries keep their old income through the adjustment.

### v6.2 · Land limit and factory upgrades
*2026-11-17*

- Land area caps factories: one per 50,000 km² by default. Import from map can fill areas in from each country's territory.
- Land areas are typed in km² any way you like (357,022 · 1.2M · 850k), one at a time or in the Land areas list for every country.
- Factory upgrades on the Country tab: military +10% output (or −10% tank cost) per level up to 50%; civilian +5% GDP per level up to 100%.

### v6.1 · Per-country factories, tank transfers, off-map factories
*2026-11-16*

- Each country can have its own military and civilian factory prices, military factory limit and civilian factory limit.
- Factories get dearer the more a country has: +2% of the price per factory already owned.
- Send… gives tanks to another country without the design (no production licence).
- Off-map factories (military and civilian) that can't be closed or removed and don't take a slot.
- Cloud save with your Claude account on the claude.ai link (does nothing in the copy on your computer).

### v6.0 · Discord webhooks
*2026-11-13*

- Send to Discord posts a country's report straight to its own channel; Send everyone to Discord posts them all.
- Discord webhooks list for every country, with paste-many. Webhooks stay in your browser, never in exported files.
- Reports start with an @here ping (can be turned off); long reports split and Discord slow-downs are waited out.
- Export JSON downloads a real file in the copy on your computer.

### v5.4 · Turn checklist and removing factories
*2026-11-05*

- Tick each country's turn as done; Overview shows how many are done, filters To do / Done, and jumps to the next one. Ticks clear at End turn.
- Remove any number of military or civilian factories at once.

### v5.3 · Eras fixed, export fixed
*2026-11-04*

- Fixed: eras could all collapse into copies of one, so deleting one deleted them all.
- A permanent Great War base era with minimum WW1 tech that can't be deleted.
- + Add era asks for a name and start year and says when it takes effect.
- Export JSON asks to save every time and says why if it can't.

### v5.2 · Sorting
*2026-11-02*

- Sort countries by name, GDP, treasury, surplus next turn or order added, either way round. The order is shared by every list and the ◂ ▸ arrows.

### v5.1 · Designs and specs per country
*2026-11-02*

- Tank designs belong to one country; Copy to country… gives others their own copy.
- The Economy tab became the Country tab and holds each country's specs; the Specs tab only sets base specs.
- Removing a country asks to confirm; no more double-tap zoom on buttons.

### v5.0 · One country at a time, NPCs, map players
*2026-10-30*

- Pick a country from one searchable box with ◂ ▸; Overview is one card plus a table of every country.
- Countries menu to add, add several, import or remove countries from any tab.
- NPC flag with All / Players / NPCs filters.
- Import from map brings in only the player countries the map flags, NPCs optional.

### v4.4 · Guide and tutorial
*2026-10-27*

- A Guide tab written in plain words, and an interactive step-by-step tutorial.

### v4.3 · Discord reports and factory prices
*2026-10-27*

- Copy for Discord: a formatted report of a country's money, tanks, upkeep, production and specs.
- Factory prices set to $250K military and $1M civilian, editable next to the Build buttons.

### v4.2 · Casualties and salvage
*2026-10-27*

- Remove tanks as casualties, or salvage them for 50% of their cost.

### v4.1 · Buying extra tanks and upkeep
*2026-10-27*

- Buy extra tanks beyond the free output, paid from the treasury, even into debt.
- Upkeep: 10% of a design's cost per tank per turn.

### v4.0 · Free, pooled production
*2026-10-27*

- Tank designs are just a name and a production cost.
- Military factories produce for free: up to $1M a turn each, pooled across factories on the same design. Leftovers are lost.

### v3.6 · Guide
*2026-10-27*

- First Guide tab.

### v3.5 · National debt
*2026-10-27*

- Borrowing, repaying, interest that rises with debt, emergency loans and a borrowing limit.

### v3.4 · Money between countries and map import
*2026-10-27*

- Send money between countries, gamemaster add/remove money, and import countries from an RP World Map Maker file.

### v3.3 · Eras and focus
*2026-10-26*

- Base specs by era shared by every country; gun or armor focus.

### v3.2 · Start year
*2026-10-26*

- Choose the start year when starting a campaign.

### v3.1 · Simple specs
*2026-10-26*

- Specs simplified to gun penetration (light, medium, heavy) and maximum armor (tankette to super heavy), with +5 mm upgrades and copy/paste.

### v3.0 · Specs and searching
*2026-10-26*

- First spec tracker, nation search, and adding several countries at once.

### v2.2 · Instant building
*2026-10-26*

- Factories build and retool instantly; turns cover a whole period.

### v2.1 · Four-month turns
*2026-10-26*

- Turns last 4 months, three a year, and show which months they cover.

### v2.0 · Military and civilian factories
*2026-10-26*

- HOI4-style economy: military factories are production lines, civilian factories make GDP, with an output multiplier.
- Previous turn, saved with the campaign.

### v1.1 · Factories with one design each
*2026-10-26*

- Each factory builds one design, up to 10 per country, with retooling.

### v1.0 · First release
*2026-10-26*

- Tank production, turns with a date, economy per turn, and saving to and opening JSON files.
