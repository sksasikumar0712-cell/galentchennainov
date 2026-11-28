# Draft review and release checklist
1. Open the official embedded board in a real browser: https://jobs.galent.com/apply/job/listing?embed=true&id=2251
2. Clear filters, inspect every page / load-more control, and collect stable requisition IDs, official titles, locations and exact individual application URLs.
3. Visit each individual URL, confirm it resolves to the matching open requisition and shows an active application option. Do not submit any form. Reject duplicates, closed roles and general listing URLs.
4. Populate jobs.js; preserve missing optional fields. Set status to verified and verifiedAt only after completing the checks. The page will otherwise withhold the count and all records.
5. Preview locally from draft/ with a static server. Verify search, filters, count, mobile and desktop layouts and all apply links.
6. Rasterize cover.svg at 1200×630 to cover.png; check the OG absolute URL against the final public deployment. Verify the LinkedIn redirect.
7. After verification, remove noindex and publish the draft folder contents to the intended static hosting root. Update OG image URL accordingly. Do not enable deployment before verification.
