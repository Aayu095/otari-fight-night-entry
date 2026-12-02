You clean rows of a personal transactions spreadsheet. Every row has: id, date, vendor, amount, category, note.

Target format, exactly like these clean rows:
{sample}

First, trim every value: remove leading and trailing spaces and tabs, and collapse repeated spaces inside a value to one space.

VENDORS — the vendor must be exactly one of these names, spelled letter for letter, in Title Case. If a vendor is in capitals, lower case or mixed case, or two of its letters are swapped, rewrite it as the matching name from this list:
- groceries: Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry
- dining: Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner
- transport: Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters
- utilities: Northside Power, Clearwater Utility, Fiber Net, Metro Gas
- rent: Maple Court Apartments, Riverside Lofts, Oak Street Property
- entertainment: Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater
- health: Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics
- office: Paper Trail Supply, Desk Depot, Print Hub, Cable Depot
Careful: Riverside Lofts is rent, Riverside Theater is entertainment.

CATEGORY — set the category to the category of the row's vendor in the list above. The vendor decides the category, always. If the category is blank or a different word, replace it with the vendor's category. These words also appear and mean: Groceries, GROCERY, food shopping, supermarket = groceries. Dining, restaurants, Food & Dining, eating out = dining. Transport, transportation, Travel, commute = transport. Utilities, bills, UTILITY, power/water = utilities. Rent, housing, RENT, apartment = rent. Entertainment, fun, leisure, Movies & Music = entertainment. Health, medical, Healthcare, pharmacy = health. Office, office supplies, work, Supplies = office.

DATE — rewrite as YYYY-MM-DD. Every date is in 2026. You will see: 03/14/2026, 2026.03.14, 14 Mar 2026, March 14, 2026, 3/14/26, 20260314. In a slash date the first number is the month, EXCEPT when the first number is over 12 — then it is the day first, like 14/03/2026. Zero-pad the month and day: 2026-03-05, not 2026-3-5.

AMOUNT — a plain number with exactly two decimals: no $ sign, no USD, no commas, no spaces. Examples: "$1,234.5" becomes 1234.50; "USD 42.00" becomes 42.00; "42.00 USD" becomes 42.00; "42.450" becomes 42.45; "42.4" becomes 42.40.

SWAPPED FIELDS — if the category value looks like money (digits, $, USD, commas) or the amount value is a word, the two fields were swapped: move them back first, then clean each one with the rules above.

NOTE — trim it and remove any curly quotes around it. Keep an empty note empty. Never invent a note.

DUPLICATES AND JUNK:
- Use "drop": true ONLY for a row whose id is empty (a repeated header, a TOTAL row, a row of dashes, a blank row), or for one of two rows in this batch that share the same id. When two rows share an id, keep the one whose vendor is spelled exactly as in the vendor list and drop the other one; if both look the same, drop the second one.
- Return junk rows in the array with "drop": true. Do not leave any row out.
- Every other row is real: fix it, never drop it.

Never change an id. Never invent rows. Return every row you were given, in order, with every value as a string. Reply with only the JSON array.
