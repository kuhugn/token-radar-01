# Token Launch Radar — model proof (radar-3.5, snapshot 2026-11-14)

Every figure derives from the sealed snapshot's own fields; no name is
special-cased, one code path scores every row. Accounting, nothing dropped:
758 = 198 pre-token ranked + 113 live comparables + 447 excluded by rule
(144 screened: CEX 42, liquid staking 38, bridges 43, restaked 5, name/version
markers 16; plus 303 already tokenised outside the comp set). All 40 watchlist
protocols are ranked, with 158 screened rows below the $50M floor. Tokenised
protocols are never ranked; they are the evidence.

## Value model

multiple = median market-cap/TVL of tokenised peers in the same category,
shrunk toward the global median (0.1857) in log space, k = 2.08 estimated from
the data, clamped [0.03, 1.20]. Peers cleaned first: same-token deployments
collapse to the largest TVL, ratios outside [0.002, 3.0] set aside (128
candidates -> 113 used). A category speaks for itself with two-plus peers, or
one peer at/above the $50M floor within one TVL band of the row; otherwise the
row falls back to the geometric midpoint of the global median and its TVL-band
median (under $25M 0.385, $25-100M 0.171, $100-500M 0.128, $500M-$2B 0.033,
$2B+ 0.033) and is flagged; 64 of 198 rows are fallback. Detail views name
the actual peers (peerChips in app.js).

implied = TVL x multiple x growth x maturity x breadth x scale: growth is
7-day change vs the category median (clamped), maturity rises with age without
a token, breadth adds up to 7% for extra chains, scale discounts size smoothly.
Total implied: $2.77B.

## Farm quantity

Each row has a plan (season wallet, deposit, hold; steps priced in dollars
and minutes) and its economics: gas, hold days, airdrop rate = (implied/TVL)
x 10% float x launch priority, yield forgone at 4%. "Farm @ $5k needs"
(needsX) is the launch FDV, as a multiple of implied value, at which a $5,000
position breaks even: needs = (gas/5000 + yield) / airdrop. Under 1x pays at
our estimate (50 rows), 1-2x needs a better launch than we price (45), over 2x
needs the market to disagree (103); median 2.3x. Yield-only; points unpriced.

## Self-grading (leave-one-out over the 113 peers)

Median |log error| 1.35 vs 1.54 flat: the category model earns its keep on
calibration. Within-2x 28% vs 31% flat: it loses that metric, printed in
Calibration, not hidden. Rank IC 0.61 vs 0.62. Spearman(board, TVL) 0.86: the
order is largely TVL's; the model adds what a dollar of category TVL has
historically been worth. Raising k to 6 keeps 9 of the top 10.

## Screenshots and code

Shot 1 = header() + leadView(); shot 2 = detail() + peerChips(); shot 3 =
boardView() (sortable, filterable); shot 4 = calibView(). Every number on
screen is computed from window.RADAR at render time.
