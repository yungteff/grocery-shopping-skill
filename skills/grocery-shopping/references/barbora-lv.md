# Barbora Latvia

Use this guide when the user selects Barbora Latvia. It provides store-specific guidance for an agent that already has an authorized browser or suitable connector; it does not supply either tool. Reinspect the current website because controls, offers, and availability can change.

## Establish the shopping context

- Start at https://barbora.lv/ and inspect the basket at https://barbora.lv/cart . Follow redirects and the live site's navigation if those routes change.
- Use the user's selected delivery area and session when available. Resolve an address or delivery-area requirement through the host's supported flow, without copying private address or account details into this skill or reports.
- Read the current interface language and derive controls from the live page. Translate shopping terms for catalogue searches, but retain the user's original list wording.
- Treat this as the Latvia guide. Do not assume another Barbora country's catalogue, loyalty rules, prices, or controls are identical.
- Read only relevant shopping pages. Use the host's documented sign-in or takeover flow if access is blocked; do not request passwords, cookies, or session tokens in chat.

## Inspect before adding

1. Read all existing basket lines and quantities. Allocate suitable existing quantities to outstanding list entries before calculating additions.
2. Keep unrelated pre-existing products and the user's existing choices unless their removal or replacement is authorized.
3. Keep store annotations such as `(Rimi)` or `(Lidl)` assigned to that store unless the user asks to compare or move them.
4. Track `requested amount -> existing allocated amount -> shortfall -> proposed addition`. Do not count one unit twice across distinct requirements.

## Compare suitable products

- Search the live catalogue using Latvian product terms. Confirm product form, package size, stock, price, offer conditions, and the available basket action on the site.
- Treat web-search snippets as discovery only. Use current retailer evidence for stock, price, and promotions.
- Compare equivalent products by €/kg, €/L, €/item, or €/wash. Use drained or usable quantity when relevant; do not equate gross tin weight with drained contents.
- Preserve supplied dietary constraints, ingredients to avoid, product forms, cuts, fat levels, and preferred quantities. A cheaper unsuitable item is not a substitute.
- Verify eligibility for loyalty prices, multi-buy thresholds, and minimum quantities. If eligibility is unknown, do not budget on the conditional discount.
- Treat `(promo)` as a preference unless the user says promo-only. Clearly label a selected regular-price alternative. Leave promo-only items pending when no suitable qualifying offer is found.
- Respect exact quantities. If pack sizes cannot supply an exact amount, report the mismatch and ask before adding an excess unless rounding was authorized. When quantities are omitted, use the main skill's stated default and disclose it.
- Keep requested promotional extras separate in the cost summary and within the authorized budget. Do not use a promotion as permission to add an unrequested product.

## Add and verify

1. Use supported browser or connector actions to add only the calculated shortfall.
2. Inspect the resulting basket line and quantity after every meaningful change. An add-to-cart click alone is not proof of success.
3. If an action times out or returns an uncertain result, inspect the current basket before retrying. Do not repeat an add blindly.
4. Keep one owner for basket changes when research is delegated. Reconcile from the final visible basket, not the combined intentions of several agents.
5. Account for weighted-product estimates and any displayed quantity limits. State when the final weight or charge remains uncertain.

## Reconcile the basket

- Show item subtotal, applied discounts, deposits, packing, and displayed delivery charges without subtracting a discount twice.
- Include unrelated pre-existing items when describing the whole basket total; identify their contribution separately when relevant to the requested list or budget.
- State whether a delivery slot is selected and which charges remain unknown. Do not claim an all-in budget is met while required fees are unpriced.
- Separate existing coverage, new additions, partial quantities, unavailable products, unresolved specifications, and other-store items.
- Link to the basket and useful product pages. Describe prices as observed during this run, not permanent or guaranteed lowest prices.
- Stop at basket review unless the user separately authorized checkout and the host permits the transaction. A prepared basket is not evidence of a purchase or delivery.
