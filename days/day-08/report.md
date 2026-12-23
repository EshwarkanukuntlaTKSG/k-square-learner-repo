# Day 8 field report: Meridian's systems

## 1. Summary for the COO (4 to 6 lines)

Today a handler looks in four systems to check one claim. Our program now collects everything on one page. At the end it says OK or STOP, and gives the reason. I tested it on six claims. The most important thing to know before we build: two systems can show different start dates for the same policy, and the wrong date can make us pay a wrong claim. The program does not check waiting periods or covered family members yet, so handlers must still check these.

## 2. The four systems, in one line each

(From the IT guide, and from the claims I pulled.)

- **ClaimDesk:** all the claims and their status.
- **CustomerHub:** customer details, like name and phone number.
- **PolicyMaster:** the policies: start date, cover, members and waiting periods.
- **Finance file:** the premiums received. It is made every night, so it can be one day old.

## 3. The three mismatches, and why they matter for claims

1. **Premium amount.** The guide says rupees, but the file uses paise (100 paise is 1 rupee). For claim C-1204 the file shows 1845000, which means Rs 18,450. If we read it as rupees, we show Rs 18,45,000, which is 100 times too big. I saw this by searching the finance file.
2. **Policy start date.** The guide says CustomerHub and PolicyMaster always show the same date. For claim C-1208, CustomerHub shows 1 October 2021 and PolicyMaster shows 1 October 2026. I saw this by running our program on C-1208.
3. **Call limit.** A call is one request from our program to a system. The guide says PolicyMaster allows 60 calls a minute. I tested it two times, and it answered 10 and refused the rest. If 25 handlers each check a claim in the same minute, 15 get no answer. Branch offices can be blocked too.

## 4. Trusted sources

I trust PolicyMaster for the policy start date. It is the original record, and the guide names it as the trusted source for policies. CustomerHub only has a copy.

Claim C-1208 is a knee replacement for Rs 3,40,000. This policy has a 2-year waiting period for it. With the 2021 date, the waiting period looks finished, so a handler would approve the claim. With the correct 2026 date, it finishes on 1 October 2028. Meridian would pay Rs 3,40,000 by mistake. Our program also says OK for this claim now, so the waiting period is the next check to add.

## 5. What we still need from IT

- Farhan to confirm the three mismatches and update the guide.
- The correct call limit for PolicyMaster.
- The reason CustomerHub has a wrong date, and whether other customers have the same problem.
- Read-only access for two weeks, and a test copy of PolicyMaster if there is one.
