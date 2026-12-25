# Understand a Business

A Codex skill that helps you get to know a company before your first call with its founder. [Try it in Codex](#try-it)

## Who would you trust to run 100 agents?

I built an agent that searched public conversations for potential customers. To demo it, I picked a company that sells legal services by subscription and hit record.

I could explain how my agent found a post. I got stuck trying to explain why the person who wrote it would pay for a lawyer every month. A hundred agents would have given me a much longer list of people I was unsure about.

**I’d spent hours giving my agent context. I needed some of that context in my own head.**

![A puzzled reader at a laptop investigates a business with an AI assistant, then sits down with the founder.](stories/conversation.png)

So I gave Codex the company’s website and asked it to put me in the customer’s shoes. A few minutes into the exercise, I was ready to pay $1,000 and already planning to cancel.

That conversation became this skill. Give Codex a URL, then tell it what you’d actually do. If you’d never pay for the product, say so. Codex follows your reasoning and checks your assumptions against public sources when it can.

## What it feels like

I’ve condensed four conversations from when I was building the skill. Each starts with a hypothetical situation.

### [OneGC](https://onegc.com/)

OneGC, the company in my demo, gives startup founders access to lawyers for a monthly fee.

![A $24,000 deal, a contract with 14 edits, then another monthly bill.](stories/onegc.svg)

In our scenario, an agency wants to pay my startup $24,000 a year. I told Codex I’d draft the contract with ChatGPT.

So Codex put me in the next scene. The agency’s lawyers have sent back 14 edits. They want me on the hook for a data breach, and we have a call tomorrow.

At that point I’d happily pay OneGC $1,000 to handle it. Then I caught myself trying to figure out how to pay just once.

Before sending my agent off to find more founders like me, I’d compare the startups that renewed with the ones that left. If the founders who stayed were hiring and negotiating several deals at once, I’d have the agent look for those signs together.

### [Fyxed](https://fyxed.com/)

Fyxed helps property managers pay owners on time when tenants are late.

![Rent arrives five days late. The owner calls. Two owners have different amounts in savings.](stories/fyxed.svg)

I’m managing a rental. The owner expects the money on the 10th. The tenant says they’ll pay on the 15th. Codex asked why that was my problem.

> I am being paid to make sure the owner has no reason to call me.

Then I got to pick my next client. One owner needed the rent to cover the mortgage. The other had plenty of savings. I picked the one with savings.

That’s also the owner who can afford to wait. If a manager loves the idea as long as the owner covers the fee, I’d want to hear how the owner reacted when they saw the price.

### [GreyTail Advisory](https://greytailadvisory.com/)

GreyTail helps developers finance projects like wind farms.

![A wind farm needs another £25 million. A developer weighs calling a lender directly against getting an introduction.](stories/greytail.svg)

I need to borrow £70 million to build a wind farm. The bank will lend me £45 million. My first instinct was to keep looking for investors.

Codex asked me to imagine I had the phone number of someone who could lend me the other £25 million. I’d still hire the adviser. The lender trusts him and has no idea who I am.

Then it hit me that I’d want somebody to vouch for the adviser, too.

If GreyTail’s last few clients came through introductions, I’d try writing something an infrastructure lawyer could forward to a client. Our wind farm gave me a topic. The two lenders are willing to put up the full £70 million, but both insist on getting paid first. I’d have the adviser walk through how to get that deal done.

### [Mezzi](https://www.mezzi.com/)

Mezzi helps people manage investments across accounts.

![Seven investment accounts, a free plan and a closer look at a reviewer’s disclosure.](stories/mezzi.svg)

In this scenario I had seven investment accounts. I could already see them together for free, and I figured I could set up my own alerts. I was having a hard time seeing why anyone would pay.

Codex pointed me to a comment under a [Financial Samurai review](https://www.financialsamurai.com/mezzi-review/). Someone said they’d subscribed after trying the free plan because they were tired of maintaining spreadsheets. Codex described them to me as a paying customer.

I was skeptical of the review, so we went back and checked. The author disclosed that he was an investor. [Mezzi also pays him to promote the product.](https://www.mezzi.com/financial-samurai/)

The commenter was a different person. We had their account of what happened, and no way to verify the purchase.

I’d keep the spreadsheet idea. Before building a campaign around it, I’d sit down with the founder and look at the last few upgrades together. I’d want to know how those people found Mezzi, what they’d been using before and what finally got them to pay.

If I were recording this conversation, **I’d pause the demo the moment Codex called that commenter a paying customer.**

## Try it

Paste this into Codex.

```text
Use $skill-installer to install https://github.com/Seryozh/understand-a-business/tree/main/skills/understand-a-business
```

Or [download the ZIP](https://github.com/Seryozh/understand-a-business/releases/latest/download/understand-a-business.zip) and unpack it into `~/.agents/skills/`.

Restart Codex and try this in a new chat with the company’s URL.

```text
Use $understand-a-business with https://example.com
```

The **interview readiness** bar is a rough guide to what you’ve figured out. You can hide it or say **“Prepare the interview”** at any point. Codex helps you decide what to ask and how the answers would change your next move.

If Codex can search your past conversations, the skill can pick up where you left off. Say **“Start fresh”** to skip that. It keeps no separate archive. Checking public claims depends on web access.
