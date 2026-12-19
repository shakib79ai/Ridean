# Ride now (on demand) — flow, trip changes and NYC fees

Design boards: `RideNowMap`, `RideNowPlan` (app/PWA), `RideNowChoose`, `RideNowMatching`,
`RideNowArriving`, `RideNowOnTrip`, `RideNowRate`, `RideNowRules` in the website, PWA and app
design canvases. Ride → **Now** opens `RideNowMap`; **Schedule** keeps the scheduled form.

Rules follow how Uber and Lyft work and NYC TLC rules for high-volume for-hire rides.
Amounts marked *config* live in admin settings, not in code.

## Flow

1. **Where to?** Full-screen map. Pickup is filled from GPS; the user types the drop-off or taps
   a recent/saved place. `+` opens Plan your ride (stops).
2. **Choose a ride.** Route on the map, the 6 ride-now classes (`RIDE_CLASSES`) with ETA,
   drop-off time, seats, bags and the upfront price (NYC fees included). Payment, promo,
   "For me / someone else", fare details.
3. **Finding your chauffeur.** Dispatch to Ridean Direct / partners. Cancel is free.
4. **Chauffeur on the way.** ETA, 4-digit PIN, name, rating, car, plate. Call (masked number),
   message, share trip, safety toolkit (share status, trusted contacts, report, 911). Edit trip.
5. **On trip.** Remaining route and time, share status, change drop-off / add stop, safety.
6. **Rate and tip.** 1–5 stars, compliments (4–5 stars), tip (none/10/15/20%/$5), receipt.

## Pickup

- On open, ask for location permission and use GPS. Show the accuracy.
- If permission is denied or accuracy is worse than **50 m** (*config*), don't trust GPS:
  ask the user to type the pickup or set the pin on the map.
- The user can always change the pickup before booking: type an address (autocomplete),
  pick a saved place, use current location, or drag the pin.
- Suggest nearby pickup spots (building entrance, safe curb).
- Airports (JFK, LGA, EWR): send the user to the airport's rideshare pickup zone, not the
  terminal curb.

## Changes after booking

| Change | When allowed | Rule |
|---|---|---|
| Pickup | Before the chauffeur arrives | Once per ride, within **0.3 mi** (*config*) of the original pickup. Reprice and confirm. Further away → cancel and request again. Locked after arrival or trip start. |
| Drop-off | Before or during the trip | In the app only. Show the new upfront price; the rider confirms it. |
| Stops | Before or during the trip | Up to **3** (*config*), visited in the listed order; reorder and remove. Reprice and confirm. |
| Verbal change with the chauffeur | — | Fare switches from upfront to time and distance (as Uber does). |

Repricing: recalculate the upfront price for the new route with the same rate card plus NYC
fees, show "New upfront price · was $X", and only apply it after the rider confirms. Send the
new route to the chauffeur / dispatch partner.

## Waiting and cancelling

- Wait at pickup: **2 min** free, then **$0.50/min** (*config*).
- After **5 min** waiting the chauffeur may cancel as a no-show: **$5** fee (*config*).
- Each stop: **3 min** free, then the same per-minute rate.
- Rider cancel: free within **2 min** of booking, or when the chauffeur is more than 5 min
  late against the ETA; otherwise **$5** (*config*), paid to the chauffeur.

## NYC fees (inside every upfront price, itemised on the receipt)

| Fee | Amount | Applies to |
|---|---|---|
| NY Black Car Fund | 3% of the fare | Trips starting in New York State |
| NY sales tax | 8.875% | Taxable for-hire rides |
| NYS congestion surcharge | $2.75 | Trips that start, end or pass Manhattan south of 96th St |
| MTA Congestion Relief Zone | $1.50 | Trips in Manhattan south of 60th St |
| Airport access fee | $2.50 | Pickups and drop-offs at JFK, LGA, EWR |
| Tolls | At cost | Bridges and tunnels on the route |

All amounts are *config*. Check them against current TLC / NYS / Port Authority notices
before launch; they change.

Example (Ride, 768 5th Ave → Penn Station): fare $12.65 + Black Car Fund $0.38 +
sales tax $1.12 + congestion surcharge $2.75 + CRZ $1.50 = **$18.40** upfront.

## Rider rights (show in the app)

- Price shown before the request; tips optional and 100% to the chauffeur.
- Every fee itemised on the receipt.
- Complaints: Ridean support, or NYC TLC through 311.
