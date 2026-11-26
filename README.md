# How SalesCitation counts AI requests

I'm Tom Acklam, founder of SalesCitation (SignalMoat Holdings LLC). On November 18, 2026 I launched a brand new site and started logging every request it gets. The live numbers are at https://salescitation.com/experiment/

This page is the method behind those numbers, so anyone can check it or argue with it.

## What gets counted

- A request is one line in the site's server log. It is not a person and it is not a citation.
- Only successful requests for listed pages count. Asset files, robots.txt and sitemaps never count as pages.
- The page list is fixed. Requests for addresses the site no longer serves are not counted.
- Counts are shown, never percentages. Percentages of small numbers look bigger than they are.

## The four classes

Each request for an answer page that looks like it came from an AI tool goes into one of four separate lines. The lines are never added together.

1. Confirmed. The request named an AI tool and came from that tool's published addresses.
2. Named, not confirmed. It named an AI tool but came from an address outside the list we checked.
3. Named, not checked. It named an AI tool and we had no way to check where it came from.
4. No name. It matched the traffic pattern we associate with Grok. This one is our inference.

## What we can't see

- Who asked, or whether a person was asking at all.
- Whether an assistant used the page in its answer. From the server side we see reads, not citations.
- Our own tests before November 24, 2026. From that date we log them. Earlier requests may include them and can't be separated.

## Rules we hold ourselves to

- "Not checked" is never treated as a no.
- If a figure can't be read, the page says "Unavailable right now" instead of showing zero.
- We don't store visitors' internet addresses, only a scrambled code that lets us count different connections.
- Our own visits are left out.
- Figures are recalculated about every 30 minutes. Times are US Eastern (UTC-5).
- Corrections are published at https://salescitation.com/corrections/

Counting rules version: e01-r1-2026-11-24.
