# Wivy AI vs CAST AI: What's Actually Being Compared, What Wivy Costs per Plan, and What a 10-Second Clip Really Runs (Plus the Claude/ChatGPT MCP Setup)

Wivy AI and CAST AI are not two versions of the same tool, so there is no meaningful feature-for-feature "wivy ai vs cast ai" comparison. CAST AI automates Kubernetes clusters and cloud compute costs for enterprises. Wivy AI sells generative video, image and voice models through one account, one balance and one API. There is also a separate company spelled Wiv.ai, a FinOps platform with demo-only pricing, which likely causes some of the confusion.

Wivy's real head-to-head competitors are fal, kie.ai and Higgsfield. If price is your reason for looking, those are the names to line up against it. For Wivy itself: **pay-as-you-go costs $15 for 2,000 credits** with no subscription, and plans start at **$39/month, or $21/month billed yearly**. Credits reportedly never expire, every payment is final, there is no free trial, and the advertised "from $0.04 per second" only holds at 480p.

## Quick take: which Wivy plan fits, and what to check before paying

- Most people comparing APIs should start with the **$15 pay-as-you-go pack**. There is no subscription, so you can generate the exact kind of clip you plan to make and work out your real cost per usable output.
- If you publish video every month, the **Create plan at $21/month billed yearly** gives 3,000 credits a month, which Wivy's own table converts to about 11 complete 10-second Seedance 2.5 clips at 720p, 24 Kling 4.0 clips at 720p, or 18 Veo 3.1 clips at 1080p.
- Teams running several projects at once, or anyone doing paid client work with higher concurrency needs, should look at Pro. Enterprise is a sales conversation.

👉 [Start with the $15 pay-as-you-go pack and check current model rates](https://wivy.ai/?ref=likk)

## All Wivy plans at a glance

Wivy's pricing page showed four options in December 2026. The credits column is per month for subscription plans.

| Plan | Credits | Price | Billing | Get started |
| --- | --- | --- | --- | --- |
| Pay as you go | 2,000 | $15 | One-off top-up, no subscription | [Buy the $15 credit pack](https://wivy.ai/?ref=likk) |
| Create | 3,000/month | $39/month, or $21/month billed yearly | Monthly or yearly | [Open Create](https://wivy.ai/?ref=likk) |
| Pro | 20,000/month plus 133 bonus credits | $149/month, or $82/month billed yearly | Monthly or yearly | [Open Pro](https://wivy.ai/?ref=likk) |
| Enterprise | Custom | Custom | Annual contract | [Ask about Enterprise](https://wivy.ai/?ref=likk) |

Cost per 1,000 credits, calculated from those prices: **$7.50 on pay-as-you-go**, **$13 on monthly Create or $7 on yearly Create**, and roughly **$7.45 on monthly Pro or $4.10 on yearly Pro**. Plans also add extra seats and more simultaneous generations.

One number on that table needs a warning attached. Wivy's plan card says $15 for 2,000 credits, while the pricing FAQ describes top-ups at **$19 per 1,000 credits**. The difference changes the answer to "which is cheaper." At $15 per 2,000, pay-as-you-go beats monthly Create on cost per credit. At $19 per 1,000, monthly Create wins. Check the amount shown at checkout before you decide. Separately, a single top-up above $200 comes with $50 in bonus credits.

## What "from $0.04 per second" actually buys

The headline rate is real, but only at the lowest resolution. On Wivy's own credit table, $0.04 per second for Seedance 2.5 corresponds to 480p at the $15 pack price. Here is what one clip costs at each setting, converted at both published pay-as-you-go rates.

| Clip | Credits | At $15 per 2,000 | At $19 per 1,000 |
| --- | --- | --- | --- |
| Seedance 2.5, 480p, 10 sec | 54 | $0.41 | $1.03 |
| Seedance 2.5, 720p, 10 sec | 255 | $1.91 | $4.85 |
| Seedance 2.5, 1080p, 10 sec | 644 | $4.83 | $12.24 |
| Kling 4.0, 720p, 10 sec | 121 | $0.91 | $2.30 |
| Kling 4.0, 1080p, 10 sec | 268 | $2.01 | $5.09 |
| Veo 3.1, 1080p, 8 sec | 159.2 | $1.19 | $3.02 |

The gap between 480p and 1080p on Seedance is roughly twelvefold: $0.41 against $4.83 for the same ten seconds. Budget from the resolution you will actually deliver at, not from the rate in the ad. And count your discarded renders. A ten-second clip that takes three attempts costs three times the table figure.

The credit allowance on Create looks different once you apply these rates. Wivy's own table puts 3,000 monthly credits at 117 seconds of Seedance 2.5 at 720p, 247 seconds of Kling 4.0 at 720p, or 150 seconds of Veo 3.1 at 1080p. That is a reasonable month for a solo creator posting short-form video, and thin for anyone producing long-form content or running multiple client accounts.

## How Wivy's credits and billing actually work

Everything in the web app runs on credits. Each model has a fixed credit cost per second of video or per image, and the price per credit depends on how you bought them. Wivy says credits from plans and top-ups never expire. Its terms say credits last for the period shown when you buy. Those two statements do not match, so confirm what checkout tells you.

> Before you top up for API or MCP work, open Billing in your Wivy dashboard. The FAQ and the API documentation describe a separate Developer USD wallet charged at API rates, while the homepage says the same credit balance covers the app, the API and MCP. Both cannot be right, and the difference affects how much you need to fund.

There is a third inconsistency worth knowing. Wivy's FAQ and docs quote API rates separately: Seedance 2.5 from $0.04 per second, Kling 4.0 from $0.09 per second, Veo 3.1 from $0.1484 per second, GPT Image 2 from $0.0058 per image, ElevenLabs at $0.068 per 1,000 characters. The API page says there is no subscription and no minimum. Whether those dollars come out of credits or a wallet is the part to verify.

## Can you trust the "lowest price in the world" claim?

Not as stated. Wivy's homepage calls itself the lowest price in the world and backs it with a comparison table against fal, Higgsfield and kie.ai, using competitor prices it says were checked on November 17, 2026. These are Wivy's own figures.

| Model | Wivy | Competitors, per Wivy |
| --- | --- | --- |
| Seedance 2.5 | $0.04 | fal $0.215, Higgsfield $0.206, kie.ai $0.14 |
| Kling 4.0 | $0.09 | fal $0.157, Higgsfield $0.157, kie.ai $0.1425 |
| GPT Image 2 | $0.0058 | fal $0.006, kie.ai $0.03 |
| Nano Banana 2.1 | $0.0192 | kie.ai $0.02 |
| OmniHuman 2 | $0.0893 | kie.ai $0.07 |

Two problems. Even inside Wivy's own table, kie.ai is cheaper on OmniHuman 2 at $0.07 against $0.0893. And the table does not state resolution, clip length or mode for any row, while Wivy's own rates start "from" the lowest setting. Comparing a 480p Wivy rate against a competitor's higher-resolution rate is not like for like.

The honest conclusion: Wivy's listed rates are low and worth checking, but "cheapest on every model" is unproven. Pick the two or three models you will actually use, fix the resolution and clip length, and compare that one configuration on each provider's live pricing page.

## Using Wivy inside Claude, ChatGPT or Cursor

This is the part CAST AI has no equivalent for, and it is the strongest reason to pick Wivy if you already plan content in a chat window. Wivy runs an MCP server at `https://wivy.ai/api/mcp`, which lets an AI chat app send generation jobs to Wivy and bring the results back.

Setup depends on your client:

1. **Claude:** open Customize, then Connectors, add a custom connector, paste the server address, sign in with your Wivy account, and switch Wivy on in a new chat.
2. **ChatGPT:** add a custom MCP server with the same address and sign in with your Wivy account.
3. **Codex, Cursor and similar tools:** create a scoped API key in your Wivy dashboard and add it as a Bearer token.

Every generation goes through a quote, your approval, then submission. The quote shows a maximum price in US dollars before anything is charged, and a workspace owner can set daily and monthly spending limits. Set those limits before you connect an agent to a funded balance. Uploads are capped at 100 MiB per file and kept for 90 days. For custom builds, the API uses one scoped Bearer key, a quote-then-submit flow, and background polling for video jobs, with TypeScript and Python SDKs, auto top-up and low-balance alerts.

👉 [Connect Wivy to Claude or ChatGPT through MCP](https://wivy.ai/?ref=likk)

One security note from Wivy's terms: API keys and MCP connections carry the full authority of your account. Create a separate limited key for each tool rather than reusing one everywhere.

## Who should not buy Wivy

- **Anyone who needs a refund.** Wivy's refund policy makes every payment final and non-refundable, apart from rights the law gives you. Test with the smallest pack.
- **Anyone who wants to try before paying.** There is no free plan, trial or free credits that I could find. The $15 pack is the entry point.
- **Anyone planning one large batch.** Credits are consumed whether or not you keep the output, so cost the whole batch at your target resolution first.
- **Anyone who only needs one model.** Going direct to that model maker can be simpler, at the cost of juggling more accounts later.
- **Anyone whose main job is UGC product ads.** Wivy's sister product MakeUGC, from the same company, is built around that single task, with plans from $59/month and a $1 start.

Two more limits apply to commercial work. Wivy assigns you whatever rights it holds in your outputs, but does not promise they are unique or copyrightable, and each model maker's usage rules also apply. Cloning a real person's face or voice requires documented consent, and AI content must be labelled where a platform or the law requires it. The model list changes often, with Seedance, Kling, Veo, WAN, Grok Imagine, OmniHuman, GPT Image, Nano Banana, Seedream and ElevenLabs all appearing at various points, so do not build a long-term workflow around one model without checking it is still there.

## Wivy AI vs MakeUGC: same company, different job

Both products belong to Cinnamon Technology Limited, registered in England and Wales under company number 15351712, and their features overlap: Wivy's agent can cast AI actors and assemble full ads too.

|  | Wivy | MakeUGC |
| --- | --- | --- |
| What it is | Many video, image and voice models, an ad agent, an API and MCP | A UGC ad creator built around a library of AI actors |
| Best for | Flexible pay-per-use generation and automation | UGC-style product ads |
| Pricing | Pay as you go from $15, plans from $39/month | Plans from $59/month, $1 start |

Pick Wivy when you want model choice, pay-per-use pricing, or to work from inside Claude or ChatGPT. Pick MakeUGC when UGC product ads are the whole job.

## FAQ

**Is CAST AI the same company as Wivy AI?** No. CAST AI is a Kubernetes automation and cloud cost platform aimed at enterprises. Wivy AI is a generative media API platform. The similar name in the FinOps space is Wiv.ai, a separate company again, and neither is affiliated with Wivy AI.

**Is Wivy really the cheapest AI video API?** Unproven. Its rates are low, but its own comparison table shows kie.ai cheaper on OmniHuman 2, and the table does not fix resolution or clip length. Compare your exact configuration.

**Does Wivy have a free trial?** No free plan or trial credits were visible. The cheapest way in is the $15 pay-as-you-go pack.

**Can I use Wivy in Claude?** Yes. Add `https://wivy.ai/api/mcp` as a custom connector in Claude, sign in with your Wivy account, and enable it in a new chat.

## What to do next

Match the plan to your monthly output rather than to the headline rate:

- Occasional clips, under 3,000 credits a month: pay-as-you-go, $15 for 2,000 credits, no subscription and no expiry according to the pricing page.
- Steady monthly publishing: yearly Create at $21/month for 3,000 credits.
- Multiple people, client work or higher concurrency: yearly Pro at $82/month for 20,000 credits plus bonus credits.
- Custom seats and volume: Enterprise, by quote.

Before you enter card details, confirm two things on the checkout screen: the actual pay-as-you-go price, since $15 per 2,000 and $19 per 1,000 both appear on Wivy's own pages, and whether your credits expire and which balance covers API or MCP usage. Then generate one clip at the settings you will really use and divide what you spent by the clips you kept. That number decides whether Wivy is cheap for you.

👉 [Check Wivy's live pricing and start with the smallest pack](https://wivy.ai/?ref=likk)
