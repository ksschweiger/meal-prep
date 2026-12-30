# Price checks and carts

**Kroger only (decided Dec 30, 2026).** Prices are just a rough number for the monthly budget, so there is no
store comparison. The app uses the Kroger price for each pack, or the Foods tab price where Kroger has none.
Old Meijer and Aldi entries in `prices` are ignored.

The app and the computer talk through two keys on the Data tab of the Meal Prep Database sheet.

## `priceJobs` (written by the app, updated by the computer)

```json
{"2026-11-11": {
  "status": "waiting",              // app sets "waiting"; computer sets "done" when prices are in
  "at": "2026-11-10T14:00:00Z", "by": "Kayla",
  "items": [{"f": "bellpep", "n": "Bell peppers", "pl": "each", "packs": 3, "cost": 3.87}],
  "cart": {"store": "Meijer", "status": "waiting", "at": "...", "by": "Kayla", "note": ""}
}}
```

- Tapping **Get Kroger prices** (later **Update Kroger prices**) snapshots the checked items into `items` with status `waiting`.
  The list is frozen only while calculating; after that it can change and be recalculated.
- Tapping **Build … cart** refreshes `items` to the currently checked items and adds `cart` with status `waiting`. The computer fills that store's cart for
  every item in `items` (store/generic brands unless the Pantry tab's "Name brand only" says otherwise),
  then sets `cart.status` to `done` and can leave a short `note` (e.g. "2 items out of stock").
- **Cancel** (while calculating) deletes the job.

## `prices` (written by the computer)

```json
{"Kroger": {"bellpep": {"p": 1.25, "at": "2026-11-12T10:00", "name": "Kroger green bell pepper, each", "id": "0000000004065"}}}
```

- `id` is the UPC used to fill the Kroger cart.

- `p` is the price for **one** of the app's packs (Foods tab `pl`, e.g. "1 lb", "each", "15.25 oz can").
  The app multiplies by `packs`.
- Reuse a price if `at` is under 7 days old; only look up missing or stale items.

## Store

- **Kroger** – Rochester Hills, 65 S Livernois (location 01800492). Official Kroger API through
  `kroger_connect.py` on Kaleb's PC: prices, stock and automatic cart filling. No browser lookups.
- The PC side is the scheduled task "Grocery price check" (hourly) running on Kaleb's PC.

## Notifications

- When a price check finishes (`status` → `done`) or a cart is built (`cart.status` → `done`), the computer
  sends a push right away through the Notification Hub's senders (ntfy for Kayla, Bark for Kaleb), to the
  person in `by`: "Grocery prices are in" / "Your Meijer cart is ready — open the app to submit".
- Sent directly from the computer, not through the hub's hourly queue, so it isn't delayed up to an hour.

## Metrics (`shopLog`, written by the app; the computer may add fields)

Each cart build appends `{trip, at, by, store, recommended, totals:{store: $}, items, cost}`.
The computer adds `actual` (receipt total) when a receipt photo comes in.
Planned uses: estimate vs. receipt accuracy and item price trends from `prices` history.
