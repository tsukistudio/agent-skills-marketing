# Google Ads

Setup and diagnostics for Google Ads conversions: forms and bookings, phone calls, statuses, the gclid chain, and what breaks. The agent usually cannot log into the user's ad account, so account steps say exactly where to click and what to report back; website and GTM steps the agent may do directly. Full step-by-step walkthroughs and the failure catalog are in the detail files at the end — open them when guiding a setup or chasing a specific failure.

## Invariants (every setup)

- **One Primary action per real-world action.** Two tags for one form, a hardcoded gtag plus a GTM tag, or a website tag plus an imported GA4 key event both at Primary double-counts and bidding optimizes on fiction. Demote the duplicate to Secondary or remove it.
- **Pre-check before installing.** Fetch the page source and look for an existing `AW-` ID, a `gtag('event', 'conversion'` call, an existing Ads tag in the GTM container, `phone_conversion_number` snippets, and third-party number-swap scripts. Fix or replace an existing setup for the same action rather than stacking a second one.
- **Pick one install path.** A `GTM-` container in the page source means Path A (GTM); none means Path B (code in `<head>`). Never both.
- **Auto-tagging must be on** (Admin > Account settings > Auto-tagging, "Tag the URL that people click through from my ad"). Without it there is no `gclid`, so conversions cannot be credited and offline imports cannot match. If it is on but landing URLs have no `gclid`, redirects are stripping parameters.
- **Count leads as One**, not Every, so reloads and repeat submits do not recount.
- **Browser-side loss is environmental.** Even a perfect setup misses typically 10–30% (depending on audience) to ad blockers, Safari cookie limits, and cross-device journeys. That gap is not a bug; see `discrepancies.md`.

How the pieces fit: detection code watches the form and pushes a dataLayer event on a real submission; the Ads conversion tag hears it and reports with the Conversion ID and Label; the Conversion Linker (GTM) or Google tag (no GTM) stores the `gclid` auto-tagging appended to the ad URL; Google matches the conversion to that click and credits the campaign.

## Forms and bookings: setup from zero

Detection recipes cover 22 form and booking tools — Acuity Scheduling, Cal.com, Calendly, Contact Form 7, Divi Forms, Elementor Forms, Fluent Forms, Formidable Forms, Forminator, Framer Forms, Gravity Forms, HubSpot Forms, Jotform, Ninja Forms, Squarespace Forms, Tally, Typeform, Webflow Forms, Wix Forms, Wix Bookings, WPForms, WS Form — plus 4 universal patterns (phone clicks, file downloads, thank-you pages, generic AJAX forms). Canonical dataLayer event names (e.g. Gravity Forms pushes `gravity_form_submitted`) live in `../assets/gtm-recipes/event-map.json`; detectors in `../assets/snippets/README.md`.

Collect from the user as you go: the Conversion ID and Label, whether auto-tagging is on, and the action's Status reading whenever verification is in question.

1. **Create the action** (user, in Ads): Goals > Conversions > Summary > + Create conversion action (older accounts: + New conversion action) > Website. If Google scans the site, skip "Automatically without code" and add manually — the automatic route counts page loads by URL, not submissions. Category Submit lead form (Book appointment for Acuity, Cal.com, Calendly, Wix Bookings), a clear name like "Lead form submitted", value off or one value per conversion, count One, save. Status "Unverified" is normal now. No Goals menu means Smart Mode; switch to expert mode first.
2. **Get the ID and Label**: click the action's name, scroll to Tag setup, "Use Google Tag Manager" (or "Install the tag yourself" — same values, after `AW-` and after the slash in `send_to`). ID is all digits; label is a short mixed-case string. No Tag setup section means a URL-based or imported action with no label — recreate it manually. Strip any `AW-` prefix.
3. **Path A (GTM, recommended)**: build one import file bundling detection tag, Ads conversion tag, and Conversion Linker:
   `python3 ../scripts/build_recipe.py --tool {tool} --send google-ads --conversion-id {id} --conversion-label {label} -o import-me.json`
   (standard library only, runs from any folder). Import via GTM Admin > Import Container: existing workspace, **Merge**, rename conflicting items, review (~3 tags, 1 trigger, no deletions — deletions mean Overwrite was chosen; stop), Confirm. If a Conversion Linker already existed, keep one and delete the renamed duplicate. Then Preview, submit a test entry (ask first on a production site), confirm the tool event appears exactly once in Tag Assistant and the "Google Ads Conversion" tag fired on it, then Submit > Publish.
4. **Path B (no GTM)**: paste `../assets/snippets/{tool}.js` in a `<script>` tag in `<head>` via the platform's custom code setting, then the Google tag (`gtag.js` for `AW-{id}`) plus a dataLayer listener that fires `gtag('event', 'conversion', {'send_to': 'AW-{id}/{label}'})` when the canonical event is pushed. Exact code is in the form-setup detail file. Verify with `window.dataLayer.filter(e => e.event)` (event exactly once) and a Network request to `googleadservices.com` or `google.com` containing `/pagead/conversion/`. No request usually means a placeholder (`XXXXXXXXX`) left unreplaced or an event-name mismatch; a 400-style response often means a wrong label.
5. **Acuity only, either path**: also paste `../assets/snippets/acuity-scheduling-field.html` into Acuity's Integrations > Custom Conversion Tracking field with the site's own address in `SITES`, or no booking reaches the page. That field also runs for package and gift-certificate purchases, so count only events where `acuity_type` is `appointment`.

Failure tells during setup: detection event never appears = form in a cross-origin iframe or wrong tool guessed (recheck `../assets/snippets/README.md`); event twice = snippet installed twice, remove one; nothing in the dataLayer on Path B = snippet not on the form page or wrong tool.

**Enhanced conversions** are not in the base setup: it records the conversion without the lead's email. The free next step is browser-side — enable enhanced conversions on the action and supply user-provided data in GTM (automatic detection, CSS selector, or dataLayer variable) or the Google tag — but it rides the same blocker and cookie losses. Server-side paths (uploader, managed tool, own backend) are the alternative where blockers or iframes keep the browser from seeing the email; see `server-side.md` if match quality matters.

## Phone calls: choose the path first

Five distinct options; be explicit about what each measures:

- **`tel:` click (`phone_click`)** — taps on `tel:` links. Free, browser-side, every country. Call *intent*, not answered calls: desktop clicks often never dial, mobile taps get cancelled. Baseline or Secondary signal only. `../assets/snippets/phone-click.js` via `build_recipe.py --tool phone-click --send google-ads ...` or the form paths above. Drop `phone_number`/`link_text` from the push if the page shows visitor-specific rep numbers (PII rule in `../assets/snippets/README.md`).
- **Calls from ads** — Google forwarding numbers on call assets, location assets, and call ads; counts calls meeting a minimum length. Free, eligible countries only, Ads traffic only, no website code. Always enable when running call/location assets.
- **Website call conversions** — a Google forwarding number dynamically swapped onto the site after an ad click; counts calls meeting a minimum length. Free, eligible countries, Ads only, plain-text numbers only. The default free answered-call path for Ads-only local businesses.
- **Third-party call tracker** (CallRail, CallTrackingMetrics, Invoca, WhatConverts) — answered calls, recordings, duration, qualification across all channels via dynamic number insertion. Paid plan plus usage. Use when cross-channel attribution, recordings, IVR/whisper, or a country without Google forwarding numbers matters.
- **Offline import of answered/booked calls** — qualified calls or booked jobs from a CRM/call log, $0 via the Data Manager API (or paid sync tools in `server-side.md`); needs `gclid` or normalized lead phone/email. Google's own Calls via uploads matches on caller number + call start time instead (needs forwarding numbers, no `gclid`, unavailable in the Phone call lead category). Use when bidding should optimize on booked/qualified calls, or alongside a tracker.

Rules: never run two number-swap scripts on the same displayed number — one swap owner per number. As soon as real answered-call tracking (Website call conversions, tracker, offline imports) is live for a number, remove its `tel:` click action or demote it to Secondary. Calls from ads and Website call conversions layer cleanly; they cover different surfaces.

Setup essentials (full steps in the call detail file): beyond the pre-check above, look for existing Phone calls / Primary `tel:` actions, confirm forwarding-number country eligibility, and collect the exact displayed number text (header, footer, hero, contact). Turn on Admin > Account settings > Call reporting. Create actions under Goals > Conversions > Summary > + Create > Conversions from phone calls: category Phone call lead (or Contact), count One, call length default 60s (30s only if quick bookings finish faster; 90–120s for noisy categories), Primary only if bidding optimizes on calls. Edit an existing default Calls from ads action rather than duplicating it, and confirm campaigns with call/location assets include the goal. Website call conversions additionally need a call asset linked at account/campaign/ad-group level, Phone and Destination numbers matching the site, and the tag installed via GTM (Google Ads Calls from Website Conversion tag, trigger All Pages, Conversion Linker also on All Pages) or `gtag.js` (`phone_conversion_number` config; never paste a second base Google tag). The displayed number in the tag must match the page character-for-character in national format without a leading `+` (or use `phone_conversion_css_class`); the default tag tracks one number per page — several numbers need one config per number, and the CSS class only marks elements, it does not add numbers. The swap only happens on ad-click visits (`gclid`/`_gcl_aw`), and the default snippet swaps visible text only: mobile `tel:` hrefs need a `phone_conversion_callback` or taps dial the business number uncounted. Test with `#google-wcc-debug` appended to the URL (incognito, blockers off), click **Force**, and confirm every instance — header, footer, body, sticky bar, and each `tel:` href — swaps to the placeholder.

## Diagnostics: check in this order

1. **Status column** (Goals > Conversions > Summary) — the highest-value signal; table below. Note last-detected dates.
2. **Date correlation** — flatline date vs deploys, GTM publishes, CMP installs, plugin updates.
3. **Page source** — `AW-`/`GTM-` on landing and thank-you pages; duplicates; consent defaults.
4. **Live walk** — `?gclid=TEST123` survives redirects, `_gcl_aw` cookie holds it, submit, conversion ping fires (check its `gcs` value); Tag Assistant.
5. **Attribution back-end** — GA4 link/import, CRM `gclid` capture, upload errors, enhanced-conversions diagnostics.
6. Only then conclude "tracking is fine, the campaign just isn't converting."

Other account surfaces: the Troubleshoot link on hovering Unverified/Tag inactive/Needs attention launches Tag Assistant; Goals > Summary > Diagnostics grades enhanced conversions (Excellent / Good / Needs attention / No recent data / Urgent) with alerts for missing `user_data`, formatting, low match — Tag Diagnostics separately grades tags excellent/good/needs attention/urgent, and there are three enhanced-conversions reports (web tag, web API, leads), so ask which screen the user means. "Maintain your Google tag" surfaces "Website redirects are losing click data." Check action settings (count, click window default 30d, attribution model, Primary/Secondary), segment campaign tables by Conversion action to see which action produced the numbers, and use "by conv. time" columns since conversions otherwise report against click date.

| Status | Meaning |
|---|---|
| **Unverified** | Tag never seen firing. Normal a few hours, up to 48h after setup; persisting for days = never installed, wrong ID/label, or fires on an unvisited page |
| **Recording conversions** | Tag seen, conversions in last 7 days. Healthy |
| **No recent conversions** | Tag detected, zero conversions in 7 days. Tag works; low/no volume or unreachable snippet page — not necessarily broken |
| **Awaiting conversions** | None in 7 days, expected if created <48h ago, campaigns paused, or traffic too low. Check campaigns are running before diagnosing the tag |
| **Tag inactive / Inactive** | Tag no longer seen and no conversions in 7 days; UI shows last-detected and last-conversion dates. The last-detected date dates the breakage — ask what changed on the site/GTM/plugins then |
| **Misconfigured** | Conversions stopped entirely from a setup error or broken tag. Most urgent; unlike Unverified (never seen), it worked and now does not |
| **Needs attention** | Active with errors, commonly enhanced-conversions data. Open Diagnostics |
| **Removed** | Disabled, or deleted/archived — the latter is manual, possibly a previous agency; ask before recreating |

## Tag anatomy and the gclid chain

IDs: `AW-` Ads, `G-` GA4, `GTM-` container, `DC-` Floodlight. A page with only `G-`/`GTM-` can still work if Ads conversions run through GTM — check container contents before declaring the tag missing. The event snippet is `gtag('event', 'conversion', {'send_to': 'AW-{ID}/{LABEL}', 'value': 0.0, 'currency': 'USD'})`, in page-load (thank-you page) or click (`gtag_report_conversion(url)`) variants. In GTM (container snippet in `<head>` plus noscript iframe): Ads Conversion Tracking tag (ID + Label) plus Conversion Linker on All Pages.

Proof a conversion fired, in the Network tab: classic ping `googleadservices.com/pagead/conversion/{ID}/?...label={LABEL}`; consent-aware paths `google.com/pagead/1p-conversion/...` and `.../ccm/collect`. `gcs` encodes consent (`G111` granted, `G100` denied), `gcd` is Consent Mode v2 state; `gcs=G100` means modeled at best, not recorded.

gclid lifecycle: auto-tagging appends `?gclid=` at click (iOS/privacy contexts use `gbraid`/`wbraid`); it must survive every redirect to the tagged page; the Google tag/Linker stores it in first-party cookies (`_gcl_aw` gclid, `_gcl_gb` wbraid/gbraid, `_gcl_dc` dclid) — Linker must fire on all pages, before conversion tags; the event snippet reads the cookie and sends it with the ping. Google keeps a `gclid` 90 days (older offline imports fail), and the conversion must land inside the action's click window (default 30d).

## Verification and timing rules

- Tag Assistant (tagassistant.google.com): connect, submit a test, confirm the Ads tag fires on the detection event.
- Status moves Unverified → Recording conversions within 48h, occasionally 72. "No recent conversions" after that still means healthy, just quiet.
- Website conversions only count after an ad click. A bare test submission proves the tag fires but never appears as a conversion; click a live ad, submit, check the next day.
- **3-day rule**: never judge a reporting window ending less than 3 days ago. Conversions post against click date and keep arriving late, so recent totals grow retroactively.
- Duplicate scan: exactly 1 Primary action for the real-world action in the Summary table.

When something is wrong after setup — stuck Unverified, Tag inactive dates, double counting, consent mode killing conversions, gclid stripping, phone numbers not swapping — work the failure catalog (Categories A–H) in the detail file. Most common first: tag/trigger never fires for the real form flow, tag removed or GTM unpublished after site changes, Secondary-vs-Primary misreading, Consent Mode misconfiguration, broken gclid chain.

## Detail Files

- `google-ads-form-setup.md` — full walkthrough: Path A (GTM) and Path B (no GTM) steps with exact clicks, expected results, error tells, and the Path B `gtag.js` listener code. Open with `muse.read` when guiding a form/booking setup step by step or a setup step errors.
- `google-ads-call-conversions.md` — full call setup: the five-option comparison, `phone-click.js` rules, Calls from ads and Website call conversions steps, number-swap tag options, and the `#google-wcc-debug` verification. Open with `muse.read` when choosing a call path or wiring/testing forwarding numbers.
- `google-ads-failures.md` — failure catalog Categories A–H (tag missing, missed conversion moment, click-ID chain, consent, account config, GA4 imports, offline/enhanced conversions, phone calls), ranked prevalence, and sources. Open with `muse.read` when conversions are missing, double, or wrong after setup.
