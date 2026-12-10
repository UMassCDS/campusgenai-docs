---
title: Getting Started with KeyMaker
description: How to get a KeyMaker API key — as a team sponsor, a team member, or with a free trial key.
---

KeyMaker lets a faculty or staff **Sponsor** pay for their team's campusGenAI usage from
their own funding source, such as a grant, department, or course budget. Sponsors can fund
**extra chat**, **API access** for tools like Claude Code and Codex, or both. See the
[KeyMaker overview](/keymaker/overview/) for more.

:::caution[You may not have access yet]
KeyMaker is in beta and access is being rolled out gradually. If you don't see KeyMaker in your profile menu, your account isn't enabled yet — contact your institutional administrator to ask about access. This applies to team members as well as sponsors: your
sponsor being set up doesn't automatically enable your account.
:::

## Which path am I?

| Your situation | Path | What's involved |
| --- | --- | --- |
| I want to try the API before committing any funds | [Trial key](#path-c--free-trial-key) | A few minutes — no approval needed |
| My lab, course, or department will fund my usage | [Team member](#path-b--join-your-sponsors-team) | A short form, then sponsor approval |
| I just want more chat credit, no API needed | [Team member](#path-b--join-your-sponsors-team) | Same as above. Your sponsor allocates a chat balance |
| I hold the budget and will fund others | [Team sponsor](#path-a--register-as-a-team-sponsor) | Registration, then approval |

## Path A — Register as a team sponsor

Choose this path if you're authorized to charge a funding account, such as a grant, department account, or course budget, and others will bill against it. If that's not you, forward this page to whoever handles funding for your group.

1. Sign in to campusGenAI and click the **key icon** in the left side menu. Then select **Sponsor Access** → **Register as Sponsor**.
2. Fill in the form. Use a **billing code** you're authorized to charge (the label may differ at your institution, for example **Cost Center**). Your budget doesn't need to be exact: you can request a top-up later.
3. Select **Submit Registration**. You'll get an email once your registration is approved.
4. Once approved, open KeyMaker and select **Get My API Key**. Do this even if you only plan to fund extra chat and won't use an API key: it's the final step before your account is created.
5. When members request to join, you'll get an email. Approve them on the **Team Requests** tab.
6. To fund members: your whole budget starts allocated to you, so first lower your own with **Edit Budget** on the **Team Members** tab. Then use **Fund API key** or **Fund chat** on each member's row. Read [Billing & budgets](/keymaker/billing/) first: a chat balance can't be moved back once it's funded.

Next: [Billing & budgets](/keymaker/billing/) · [Portal tour](/keymaker/portal/)

## Path B — Join your sponsor's team

Your sponsor must [register](#path-a--register-as-a-team-sponsor) first, or you won't find them in the search.

1. Sign in to campusGenAI and click the **key icon** in the left side menu. Then select **Sponsor Access** → **Request to Join**.
2. Search for your sponsor by name or email, pick their team, and say what you'll use it for.
3. Select **Submit Request**. You'll get an email when your sponsor approves or denies it. If it's denied, you'll see their reason and can resubmit.
4. Once approved, open KeyMaker again and copy your **API key** and **API Endpoint**.
5. Follow a setup guide:
   [Claude Code](/keymaker/claude-code/) ·
   [Codex](/keymaker/codex/) ·
   [Microsoft Office](/keymaker/microsoft-office/) ·
   [Python](/keymaker/python/)

:::caution[Treat your key like a password]
Your key bills against your sponsor's funding account. Never share it or paste it into documents, email, or chat. If it may have been exposed, use **Regenerate Key** immediately. See [security best practices](/keymaker/usage/#security-best-practices).
:::

Next: [Portal tour](/keymaker/portal/) · [Using your key](/keymaker/usage/)

## Path C — Free trial key

A trial key is the low-commitment way to find out what your work actually costs before
anyone allocates a budget.

1. Open KeyMaker and go to the **Trial Key** tab.
2. Select **Get Free Key**.
3. Copy your key and endpoint, then follow a setup guide:
   [API usage](/keymaker/python/) ·
   [Connect to Claude Code](/keymaker/claude-code/) ·
   [Connect to Codex](/keymaker/codex/) ·
   [Connect to Microsoft Office](/keymaker/microsoft-office/)

What you get:

- A small amount of usage for a limited time — for example, $5 for 7 days. The amount
  and duration are set by your institution and shown on the **Trial Key** tab.
- No renewal
- No approval step
- Access to all available models

When the trial expires or the funds run out, your next step is **Sponsor Access** — either
[join a sponsor's team](#path-b--join-your-sponsors-team) or
[register as a sponsor](#path-a--register-as-a-team-sponsor).

:::tip[Use the trial to size your budget]
Run a representative piece of your real workload on the trial key, then check your spend.
That number is the best input you have for the allocation conversation with your sponsor.
See [Billing & budgets](/keymaker/billing/) for guidance on how much to allocate.
:::

<!-- TODO: plan flags "trial key is probably API-only" as unconfirmed — do not add a chat claim until verified -->

## Teams and roles

You can belong to **more than one team**, and a Sponsor can sponsor more than one team.
Roles apply per team, not to your account as a whole, so you can sponsor one team and be a
member of another at the same time.

- **One key per team.** You have a separate API key for each team you belong to, so usage
  and cost are tracked per team and attributed to the right funding source, for example a
  specific grant.
- **Team cards.** If you belong to more than one team, **Your Teams** on the **Sponsor
  Access** tab shows a card for each team. With only one team, you won't see any cards:
  KeyMaker shows that team directly. Purple cards are teams you sponsor (marked **PI**, which KeyMaker uses
  interchangeably with Sponsor) and green cards are teams you're a member of (marked
  **Member**). Each card also shows the team's status.
- **Switching teams.** Select a team card to see that team's key, budget, and members.
  Everything below the cards applies to the selected team only.

If you used KeyMaker before multi-team support, your existing team and key carried over
automatically. No action is needed.

## Find your API endpoint

Alongside your key, the KeyMaker portal shows an **API Endpoint** box containing the base
URL your tools should point at. Each institution's deployment has its own endpoint, so copy
the value shown in your own portal rather than one you've seen elsewhere.

You'll need it when you set up [Claude Code](/keymaker/claude-code/),
[Codex](/keymaker/codex/), or [Python](/keymaker/python/) — each of those guides marks the
spot with `YOUR_KEYMAKER_URL`.

## After you have a key

- **Check your spend** — your own usage appears in KeyMaker; sponsors and administrators
  see team and institutional usage in the admin portal.
- **Use valid model names** — copy them from **Available Models** rather than hardcoding
  from examples.
- **Know your rate limits** — requests-per-minute and tokens-per-minute limits are shown
  on your **Rate Limits** card. Check yours there rather than assuming a number.
- **Chat vs. API** — your default balance (shown as **Balance**) covers chat
  in campusGenAI. A team chat balance is separate and is funded by your sponsor. See
  [Credits & tokens](/platform/credits-and-tokens/).
- **Billing** — API usage is pay-as-you-go and billed monthly to the billing code on file.

## Getting help

- KeyMaker is in active development. Use **Report an issue** or **Give feedback** in the
  footer for bugs and suggestions — including during beta, when this is the fastest route.
- Allocation, budget, and billing-code questions go to your sponsor first, then your
  institutional administrator.
- Anything your administrator can't resolve escalates to the campusGenAI expert team.

---

## Need help?

- **Get help:** [Contact us](/get-help/)
- **About campusGenAI:** [Main site](https://campusgenai.org)

Your interface may look slightly different depending on your institution's deployment.
