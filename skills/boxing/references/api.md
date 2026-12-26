# Boxerbook data access: the MCP tools

Contents: 1. The server and its tools. 2. Fields and how to read them. 3. Gotchas.

## 1. The server and its tools

Read-only, no account, 300 calls a minute per address. Every tool takes
lang (en, es, ru, ja): pass the language of the user so the links in the answer are localized.
Every answer carries cite (a ready source line) and url.

| Tool | Arguments | Use it for |
|---|---|---|
| search | query (a boxer, "A vs B", a division) | anything, when unsure which tool; returns document ids + urls |
| the document tool (its name is the usual word for getting something) | the document id from a search hit | the full document behind a search hit, as Markdown |
| search_boxers | q | name ambiguity: up to 20 boxers sharing a name or spelling, with country, division, record |
| boxer | query (name, slug or id) | a boxer's card: record (W-L-D, KOs), division, stance, height, reach, birth year, nickname, next fight, last result, rating, record as favourite or underdog; other_matches when the name is shared |
| next_fight | query | the next scheduled bout (date, start_utc, opponent, venue, broadcasters, forecast, market); with none, the last result instead |
| bout | id, or query "Surname vs Surname" | one bout in full: records going in, result (winner, method, round, time), venue, card, broadcasters, sources, weigh-in, fight-week notes, forecast + signals, market. By names: their scheduled bout else their latest, plus head_to_head (all meetings, or "never fought" with both records and last fights) |
| boxing_schedule | when: today or tonight or weekend or 30d; country (two-letter code); division; from_date, skip (paging) | "what boxing is on", fight night, cards with start times and broadcasters |
| boxing_results | days 1–14 (default 2 means last night + today); country; division; before_date, skip | "who won last night", results this weekend |
| rankings | division (code or name); publisher: boxerbook (default) or wbc or wba or ibf or wbo or ring or tbrb | top 15 of a division |
| where_to_watch | bout_id or event_id or platform ("DAZN") | broadcasters by region; what is on a platform |

Paging: schedule and results return at most 60 bouts, whole days first. When
next_arguments is present, call again with those arguments for the rest.

Fight history: the MCP boxer card has only last_result; for the last N
fights use bout with "A vs B", or search and then the document tool.

## 2. Fields and how to read them

- record on a boxer card: wins, losses, draws and knockouts: the current pro record. On a bout
  (the record of a side, record, opponent_record) it is the W-L-D **going into** that
  bout, not today's record. An empty record means unknown (often a debutant or an
  unlisted boxer), never "0-0".
- record_source: bouts (counted from Boxerbook's bout list) or wikidata.
  bouts_without_result above 0 means some completed bouts lack a result yet:
  say the record may be incomplete.
- winner: a, b, draw or no contest. result on a boxer's
  bouts list: W, L, D or no contest from that boxer's side.
- method: KO, TKO, RTD (corner retirement), UD, SD, MD (unanimous, split or
  majority decision), TD (technical decision), DQ, no contest, PTS (points, older or
  single-referee bouts). round: the round it ended; for decisions the last
  scheduled round. Time: clock time in the round when known.
- Judges' individual scorecards are **not** in Boxerbook. Never invent them.
- display: the order to name the two boxers in (the better-known first);
  a, b, winner, p_a in the forecast, p_a in the market block keep their side-a meaning.
- start_utc: the start of the whole card in UTC (e.g. 31 October 2026, 21:00 UTC),
  not of the main event. Main events usually start 2–4 hours later; say so.
  The date is the local date of the card.
- status: scheduled, completed, cancelled, postponed … confirmation says
  how the result or listing is confirmed: official (commission or sanctioning
  body), reciprocal (several independent sources agree), single_source
  (one source only: say so if it matters). A provisional result is not yet
  confirmed.
- p_a in the forecast: Boxerbook model probability that side a wins (draws not
  modelled separately). p_a in the market block: no-vig bookmaker consensus for side a
  (books: number of bookmakers, via The Odds API), opening: first line.
  Side b has the rest. Both are information, never betting advice.
- mu and rd: the Boxerbook rating (Glicko-style: mu means strength, rd means
  uncertainty; higher mu means stronger), division_rank, confidence 0–1.
- market_record: wins or losses as betting favourite and underdog,
  upsets_caused, upsets_suffered.
- weighin: official weights in lb per side (missed: missed weight).
- fight_week: notes read from fight-week videos (injury, replacement,
  weight, camp, layoff, background) with a quote and a timestamped YouTube link.
- sources: where the result or listing came from (commissions, sanctioning
  bodies, broadcasters, press). Mention them for disputed or fresh results.
- division codes: see the divisions file (other: not classified).
- country: ISO 3166-1 alpha-2.
- as_of: when the answer was generated (UTC). Use it for "as of" lines.

## 3. Gotchas

- Name search is fuzzy and ranks by prominence: "Smith" returns Sugar Ray
  Robinson (born Walker Smith Jr.) first. When the user gives a common name or
  only a surname, check other_matches / search_boxers before answering.
- Two different boxers can share a name (e.g. Charlo twins are distinct, but
  so are many "Jose Lopez"). Disambiguate by country, division, record, years.
- A boxer missing from Boxerbook is not proof they do not exist: say Boxerbook
  has no match and suggest a spelling, never fabricate a card.
- Rankings: in publisher lists position 0 is the champion; the Boxerbook rating list starts at 1. Publisher lists have a list_date;
  quote it. TBRB and The Ring rank one champion per division; the four
  sanctioning bodies each have their own champion (see the belts file).
- The today window keeps last night's cards that started under 6 hours ago.
- Schedule windows: weekend: Fri–Sun, 30d: next 30 days (largest).
- Small-hall cards list many debutants with an empty record; lead with
  title fights and main events.
