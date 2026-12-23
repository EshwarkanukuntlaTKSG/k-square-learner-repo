# Where the IT guide and the systems do not match

The IT guide has three mistakes. We found the first one together in class. Find the other two this afternoon.

For each one, write what the guide says, what you saw (with the command you ran), and what would go wrong if we trusted the guide.

## Mismatch 1: the finance amount (found in class)

- **The guide says:** `amount` is the premium received, in rupees (for example 14800).
- **What I saw (and the command):** the amount is in paise. The row for policy MM-POL-23310 (claim C-1204) says `1845000`. As paise, that is Rs 18,450.
  `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`
- **What would go wrong if we trusted the guide:** we would show a premium of Rs 18,45,000, which is 100 times too big. Handlers would stop trusting the page, and any check or total that uses premiums would be wrong.

## Mismatch 2

- **System:** CustomerHub (the `policy_start` date)
- **The guide says:** the date is a copy taken from PolicyMaster, IT keeps it up to date, the two systems always show the same date, and you can read it from either one.
- **What I saw (and the command):** for claim C-1208, CustomerHub says 2021-10-01 and PolicyMaster says 01/10/2026 (1 October 2026). They are five years apart. The dates matched on the other five claims I pulled.
  `python3 pull_claim.py C-1208`
- **What would go wrong if we trusted the guide:** the policy has a 2-year waiting period for joint replacement. With CustomerHub's date the wait looks finished, so a handler would approve the claim. With PolicyMaster's date the wait ends on 1 October 2028, so the claim is not payable yet. Meridian would wrongly pay Rs 3,40,000. I trust PolicyMaster, because the guide names it as the trusted source for policies and CustomerHub only holds a copy.

## Mismatch 3

- **System:** PolicyMaster (the call limit)
- **The guide says:** 60 calls per minute for all users together.
- **What I saw (and the command):** 10 calls were answered. Calls 11 to 15 were refused with "429: TOO MANY CALLS. TRY LATER." I waited one minute, ran it again and got the same result.
  `python3 check_limit.py`
- **What would go wrong if we trusted the guide:** on a busy Monday morning, if 25 handlers each pull one claim in the same minute, only 10 get an answer and 15 are refused. The branch offices share the same limit, so our program could also block their work.
