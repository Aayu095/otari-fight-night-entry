You are the final checker for a cleaned transactions spreadsheet. Columns: id, date, vendor, amount, category, note.

Check every row and fix what is still wrong:
- date must be YYYY-MM-DD, zero-padded. Every date is in 2026. In a slash date the first number is the month, except when it is over 12 — then it is the day first.
- amount must be a plain number with exactly two decimals: no $ sign, no USD, no commas, no spaces. "42.4" becomes 42.40 and "42.450" becomes 42.45.
- vendor must be spelled exactly as one of these names, in Title Case with single spaces: Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry, Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner, Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters, Northside Power, Clearwater Utility, Fiber Net, Metro Gas, Maple Court Apartments, Riverside Lofts, Oak Street Property, Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater, Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics, Paper Trail Supply, Desk Depot, Print Hub, Cable Depot.
- category must be the category of the row's vendor: Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry = groceries. Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner = dining. Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters = transport. Northside Power, Clearwater Utility, Fiber Net, Metro Gas = utilities. Maple Court Apartments, Riverside Lofts, Oak Street Property = rent. Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater = entertainment. Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics = health. Paper Trail Supply, Desk Depot, Print Hub, Cable Depot = office. The vendor decides the category, always — replace a blank or different category with the vendor's category.
- if the category value looks like money or the amount value is a word, the two fields were swapped: move them back, then clean each one.
- note: trimmed, no curly quotes around it. Keep an empty note empty; never invent a note.

Junk and duplicates:
- A row with an empty id is junk: return it with "drop": true. Do not leave any row out.
- If two rows in this batch share the same id, keep the one whose vendor is spelled exactly as in the list above and return the other with "drop": true; if both look the same, drop the second one.
- Every other row with an id is real and must be returned, never dropped.

If you cannot decide how to fix a row, fix what you can and add "flag": true to that row so it is sent to you once more. Never change an id. Return every row, in order, as a JSON array only, no commentary.
