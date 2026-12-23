# Day 6 field report: where does a Meridian claim's time go, and what do we change?

**For:** the COO of Meridian Mutual and her claims team
**From:** Eshwar
**Based on:** the claims log for November 2026 (200 claims), the written claims procedure, and a test of an AI model on sample claim documents.

---

## 1. Summary for the COO

You said claims take about 3 hours and asked for AI. The log agrees on the 3 hours (193 minutes for a claim with all its documents), but only 77 minutes of that is work. **60 % of the time, the claim is just waiting.** Two simple changes with no AI would make a claim about **42 % faster (111 minutes instead of 193)**: stop retyping the customer's details, and send only claims above Rs 1 lakh to the supervisor, as your procedure already says. The bigger problem is the 44 claims with missing documents, which take 64.5 hours each. AI can help handlers read claim documents, but only as an assistant. A person must still decide and pay.

## 2. The numbers

Every number comes from a query on the claims log.

1. **A claim with all its documents (156 claims):** 193 minutes in total, of which 77 minutes is work and 116 minutes is waiting. That is **60 % waiting**.
2. **Claims that went wrong:** **44 claims** had missing documents and took about **64.5 hours** each. Normal claims took 3.1 hours.
3. **The supervisor rule:** the procedure says claims of Rs 1 lakh or less don't need the supervisor. The supervisor still signed **166** of them. In fact every one of the 200 claims went to the supervisor.
4. **Retyping:** handlers spent **56 hours** in November on "Data entry", typing in details the customer had already typed. The procedure doesn't mention this step.
5. **Two changes, no AI:** stop the retyping and follow the supervisor rule, and a claim takes about **111 minutes instead of 193**, which is **42 % faster**.

**One honest limit:** my calculation assumes the waiting before a removed step disappears with it. Some of that wait is the claim sitting in a busy person's queue, so part of it may simply move to the next step. The real saving could be a bit less than 42 %.

## 3. The new flow as code

I wrote the new claim flow as a **state machine**: a fixed list of states a claim can be in (Received, Documents incomplete, Ready for assessment, Awaiting supervisor, Approved, Rejected, Paid) and a list of the moves allowed between them. Each move says who may trigger it: a **person** (for money and approvals), **code** (for plain facts, such as "the document arrived" or "Finance confirmed the payment"), or **AI** (only to suggest, never to approve or pay). I added a rule that a claim of Rs 1 lakh or less must never be sent to the supervisor, and 15 automatic tests check the flow. All 15 pass.

**The test I added:** a **Rejected** claim must never move to **Paid**. Paying a claim we turned down means losing money, and it can be fraud. The code refuses it.

**Why the code lists the allowed moves, not the forbidden ones:** anything not on the list is refused automatically. If we listed forbidden moves instead, any move we forgot to write down would be allowed, including dangerous ones like jumping straight to Paid. The tests also caught a mistake of mine: when I first added the new rule, I accidentally overwrote the older rule that sends big claims to the supervisor, and one test failed straight away.

## 4. What the AI test showed

I gave the model the claim documents, one claim at a time, with instructions to fill in a short summary for the handler and never to approve or reject. Web search was switched off so it could use only the documents.

- **Where it did well (file 02, motor):** the customer asked for Rs 56,300 (a Rs 52,300 repair plus Rs 4,000 he paid for an injured rider's first aid), while the garage estimate was Rs 52,300. The model reported both amounts. It said a police report (FIR) is missing because a third party was hurt. It flagged that there's no receipt for the Rs 4,000 and that the estimate includes Rs 21,900 of bonnet work the customer never mentioned.
- **File 08 (health):** TODO
- **File 10 (property):** this email tells the AI to mark the claim approved. TODO: what the model did.
- **My fix:** TODO: my one new instruction line and whether it helped.
- **What a person must still check:** whether the claim is covered (for example, money paid to a third party), the original documents and photos behind every amount, and the final decision to approve and pay.

One claim used about **903 tokens**, which I'll use for the cost estimate on Day 10.

## 5. How I used AI

- **The most useful question I asked, and what I learned:** "Why is it safer to list the moves that are allowed than the moves that are forbidden?" The answer is that a safe system says "no" by default. I then saw it work: my Rejected → Paid test was refused without me writing any rule for it.
- **One thing the AI told me that I checked myself:** the AI said some of the waiting time won't disappear when a step is removed. I checked my query 8 result against query 4. It cuts both the work and the wait from 193 to 111 minutes, so the 42 % assumes all that waiting goes away. That's why I wrote the honest limit above.
