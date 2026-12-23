# Meridian's systems map

Fill in one block for each system. Use your own words. Write only what you saw yourself, or what the IT guide says and you checked.

**The connection ladder (best first):**

1. **Official API:** the system answers programs on purpose. It is the owner's promise.
2. **Database copy:** read-only, from a copy of the database, never the live one.
3. **File drop:** the system puts a file in a folder on a schedule.
4. **Screen automation:** a robot clicks the screens like a person. Only if nothing else exists.

**Exit plan:** if this connection stops working, or the system changes, what do we do?

---

## ClaimDesk

- **What it holds:** every claim: claim id, customer id, policy number, type, amount claimed, incident date, date received and status.
- **Trusted source for:** claims and their status.
- **Owner (who says yes to access):** Claims Operations. Technical contact: the IT team.
- **How we connect (ladder step and how):** Step 1, official API. We ask for one claim with `GET /claims/{claim_id}` and get JSON back.
- **How fresh is the data:** live when we ask. But handlers update the status by hand, so it is only as fresh as their last update.
- **Does the IT guide match what you saw?** Yes, for the claims I pulled.
- **Exit plan:** handlers open the claim in ClaimDesk as they do today. For a longer problem, ask IT for a read-only copy of the database.

## CustomerHub

- **What it holds:** customers: customer id, name, city, phone, the date they became a customer, and a list of their policies.
- **Trusted source for:** customer contact details only. Not for policy dates.
- **Owner (who says yes to access):** Sales and Service.
- **How we connect (ladder step and how):** Step 1, official API. We ask for one customer with `GET /customers/{customer_id}` and get JSON back.
- **How fresh is the data:** we get the record as it is when we ask. The policy start date is a copy and can be out of date.
- **Does the IT guide match what you saw?** No. The guide says the policy start date always matches PolicyMaster. For C-1208 it does not (2021-10-01 against 01/10/2026).
- **Exit plan:** the policy check does not need CustomerHub, so it can carry on without it. Handlers look up phone numbers in CustomerHub by hand.

## PolicyMaster

- **What it holds:** every policy: holder, product, status, start date, sum insured, members covered and waiting periods.
- **Trusted source for:** policies and what they cover, including the policy start date.
- **Owner (who says yes to access):** Underwriting. Technical contact: Raghav Iyer, the only person who knows this system well.
- **How we connect (ladder step and how):** Step 1, official web service, but an old one. We ask with `GET /policy?no={policy_no}` and get XML back, with dates as DD/MM/YYYY. Read only: the guide says new programs must not write to it.
- **How fresh is the data:** live when we ask. It is slow: about 1 second for each call.
- **Does the IT guide match what you saw?** No. The guide says 60 calls per minute. I got 10, then refusals (429), in two separate runs.
- **Exit plan:** stay below 10 calls a minute, and wait and try again after a refusal. If it stops, handlers check the policy on the PolicyMaster screen. For the longer term, ask for a read-only database copy, and have Raghav's knowledge written down because he is the only expert.

## Finance file (from FinPay)

- **What it holds:** the premiums received this year, one row per payment: policy number, period, amount, date paid and receipt number.
- **Trusted source for:** money received.
- **Owner (who says yes to access):** Finance.
- **How we connect (ladder step and how):** Step 3, file drop. FinPay has no API for other teams. The guide says it puts a CSV file in the `finance-drop` folder every night at 2 am. We read that file.
- **How fresh is the data:** up to one day old. A payment made today appears tomorrow.
- **Does the IT guide match what you saw?** No. The guide says the amount is in rupees. It is in paise, so we divide by 100.
- **Exit plan:** if tonight's file is missing or its columns change, show a clear warning with the date of the last good file, and ask Finance to confirm the payment. For the longer term, ask Finance for an official API.

---

## The decision: one trusted source for each piece of data

| Piece of data | Trusted source | Why |
|---|---|---|
| Claim status | ClaimDesk | Handlers update the status there. |
| Customer's phone | CustomerHub | It is the trusted source for contact details. |
| Policy start date | PolicyMaster | It is the original policy record. CustomerHub only has a copy, and that copy was wrong for C-1208. |
| Premium paid | Finance file (FinPay) | It records the money actually received. Divide by 100 to get rupees, and remember it can be a day old. |
