# Black Reliquary maintenance (V3.6)

Start with PROJECT.md and PROGRESS.md. Read only the files relevant to the task. Never fetch the entire repository, image bundles or ZIPs into model context. Use file metadata, line ranges, search excerpts, or programmatic filtering. Long lines can still exceed context: filter/truncate tool output before sending it to the model. Do not paste Base64, full data tables or full HTML into chat. If a task needs an image, inspect only the requested asset or ID and avoid emitting the encoded bytes. Keep each task scoped. Preserve existing game advice, source URLs, asset references, and localStorage keys unless explicitly changing them. Update PROGRESS.md and CHANGELOG.md with material changes; record uncertainties rather than inventing Wiki facts.

Use GitHub history as the canonical source; preserve every historical curio interaction by ID. Economy ratings must not remove encyclopedia entries. The separate guide.html contains V3.5.1 hero/BOSS work; do not overwrite it with a standalone main guide. Update the existing Pages entry, not just a downloadable HTML.

Current UX contract (V3.6.3): curio encyclopedia always follows the selected region; no cross-region, vendor-only, or risk-hide switches. Show all known applicable entries and interactions by default. Search within selected region. Keep exceptional/tutorial records in the separate rules section. Do not reintroduce redundant controls or discard historical records.

Enemy artwork contract: use V3.5.1 enemy-art.js / BR_ENEMY_ART and existing aliases for the kill guide; preserve the entire body (object-fit: contain). Do not regress to cropped enemyPortraits. Missing full-body images must remain visibly missing or link to matching Wiki entry, not be substituted with a head or another enemy.

Do not base enemy updates only on the modular V3.2-derived file: compare the V3.5.1 historical index (2b623acc33b948bc100e109bc7e6b10d7743ff48) and preserve its named entries, encounter tags and full-body art sources. Never equate a historical index with a verified spawn table.

Purchase UX contract: one balanced practical shopping list per region and mission length, not economy/max or separate optional lists. Include safety essentials and high-return curio supplies in the same total, annotate concise purposes on each card, do not render zero-quantity items, include camp food once and count firewood slots. Preserve existing unrelated data and images.

Non-negotiable survival floor: every standard region requires at least 3 shovels (including Treasury); hardened sap needs additional antivenom, egg clutches additional torches. Treat these as additive requirements, never alternative to shovels. Keep supplyMinimums in data/prep.js enforced by activeRows independently of curio ROI; validate all 15 region/length combinations within 18 slots incl. firewood. Source: https://blackreliquary.wiki.gg/wiki/Obstacle. Do not reduce safety supplies to optimize gold.

Quick-reference UX: use actual in-game Chinese item names (check loc2), concise item → outcome, quantities/probabilities only with evidence. Distinguish older guide estimates from verified current data. No long repeated explanation or placeholder internal IDs when localized names exist. Preserve raw/history and do not alter unrelated modules.

Enemy UX: all active encounters applicable to selected region/difficulty belong in one priority list, including roaming bosses and summoned enemies. Keep compact encounter tags and specific actionable tactics, not 'check Wiki yourself'. Never treat a disabled/unsupported Darkest unit as a normal current encounter. Exact game-localized names with search aliases; full-body art only. Prioritize local supplied game assets; do not replace missing sprites with unrelated heads.

Building planner: retain local inventory and levels, sum incremental costs, never mark affordability for unidentified materials or historical-only costs. Verify full costs from original town/district config when available.
