# Formatting, punctuation, and numbers

This reference condenses the punctuation, number, and formatting pages of the [Google developer documentation style guide](https://developers.google.com/style).

## Punctuation

- **Serial comma**: use a comma before the last item in a series of three or more: "logs, metrics, and traces".
- **Colons**: the text before a list colon must be a complete sentence. After a colon in a sentence, start with a lowercase letter.
- **Em dashes**: use them without spaces—like this. Don't use a hyphen or a spaced dash to separate a term from its description; use a colon.
- **Semicolons**: avoid them. Two short sentences are clearer.
- **Parentheses**: keep them short, and don't put essential information in them.
- **Slashes**: don't use them to mean "or". Write "read or write", not "read/write". Avoid "and/or".
- **Ellipses**: don't use them for trailing thoughts. To show omitted code, use a comment in the code's language.
- **Exclamation marks**: don't use them.
- **Quotation marks**: use straight quotes. Put commas and periods inside closing quotes, except after a literal string the reader types.
- **Ampersands**: write "and", not "&", except in code or UI labels.
- **Plural abbreviations**: write "APIs", not "API's". Don't use "(s)" for optional plurals; pick one form or write "one or more".
- **Contractions**: common contractions are fine and make negatives harder to miss: "don't", "isn't", "can't".

## Numbers

- Spell out zero through nine in prose. Use numerals for 10 and higher.
- Always use numerals for versions, technical quantities, sizes, counts with units, steps, prices, and percentages: "3 GB", "version 2", "5%".
- Don't start a sentence with a numeral. Rephrase the sentence.
- Use commas in numbers of four or more digits: "1,500".
- Spell out ordinals: "first", not "1st".
- Write ranges with a hyphen and no spaces: "5-10 minutes". With units, use "to": "-40 °C to 85 °C".
- Put a space between a number and its unit: "64 GB", not "64GB". Don't pluralize unit abbreviations: "64 GB", not "64 GBs".
- Write "10 times faster", not "10x faster".
- Use "per" for rates in prose: "requests per second", not "requests/second".
- When the currency is ambiguous, name it: "US$10".

## Dates and times

- Write dates with the month spelled out: "January 19, 2027". In dense contexts, use ISO format: "2027-01-19".
- Never write numeric dates such as "04/05/27"; readers in different regions read them differently.
- Write times in the form "3:45 PM" or "3 PM". Give a time zone when one matters, spelled out with its UTC offset.
- Don't refer to seasons. Use the month or quarter.
- Prefer absolute dates over relative words such as "yesterday", "last week", or "recently".

## Text formatting

- **Bold**: use for UI element names ("click **Save**") and run-in headings. Don't use bold for general emphasis.
- **Italics**: use sparingly, for a new term at the point where you define it, or for a word discussed as a word.
- **Code font**: use for file names, paths, commands, code, field names, values, error text, and anything typed verbatim. Add a noun after a file name: "the `config.yaml` file".
- **Headings**: use sentence case, no end period, and no links. Task headings start with a verb ("Configure the proxy"), and concept headings use a noun phrase ("Proxy configuration"). Don't start headings with an "-ing" word.
- **Optional steps**: start with "Optional:".
- **Menu paths**: use ">": **File > Save as**.
- **Images**: don't use an image to show text, code, or terminal output. Paste the text instead.

## Lists and tables

- Introduce each list or table with a complete sentence that ends with a colon.
- Don't make a list with one item.
- Capitalize each list item. End items that are sentences with periods. Items that are single words or short phrases get no period.
- Use a table only for data with two dimensions. A table with one column is a list.
- Don't merge table cells. Use sentence case for column headings.

## Links

- Make link text describe the target, and make it understandable out of context.
- Don't use "here", "this link", or a bare URL as link text.
- Introduce a cross-reference with "For more information, see ...".
- Say when a link downloads a file or opens something unexpected.

## Examples and placeholders

- Use `example.com`, `example.org`, or `example.net` for domains.
- Use the IP address ranges 192.0.2.0/24, 198.51.100.0/24, and 203.0.113.0/24 for IPv4, and 2001:db8::/32 for IPv6.
- Use phone numbers from 800-555-0100 through 800-555-0199.
- Use diverse given names such as Alex, Dana, Kai, Quinn, Sasha, and Taylor.
- Write placeholders in uppercase with underscores: `PROJECT_ID`. Don't use names like `MY_PROJECT` or `foo`. After the code, explain each placeholder: "Replace `PROJECT_ID` with ...".
