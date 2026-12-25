# Understand a Business

Go from knowing nothing about a company to being ready for an intelligent conversation with its founder.

![A puzzled reader at a laptop investigates a business with an AI assistant, then sits down with the founder.](stories/conversation.png)

Give Codex a company URL. It puts you in a customer’s shoes and asks what you’d do. Your answer shapes the next question.

[Try it in Codex](#try-it)

## What it feels like

I tried the skill on four companies, playing the buyer in each scenario. These are shortened versions of those practice conversations, followed by the questions I’d take to the founders.

### [OneGC](https://onegc.com/)

OneGC gives startups access to lawyers for a monthly fee.

![A $24,000 deal, a contract with 14 edits, then another monthly bill.](stories/onegc.svg)

An agency wants to pay my startup $24,000 a year. I’d write the contract with ChatGPT. Then the customer’s lawyers send back 14 edits. They want my startup on the hook for a data breach, and the call is tomorrow.

Okay, I’d pay OneGC $1,000 to handle that. Actually, can I pay just once? I’d probably cancel as soon as we signed.

> **What I’d ask**<br>
> Think of a founder who came to you for one contract and stayed. What did they need you for next?

### [Fyxed](https://fyxed.com/)

Fyxed helps property managers pay owners on time when tenants are late.

![An owner expects rent on the 10th, calls the manager and may have enough savings to wait.](stories/fyxed.svg)

The owner expects the money on the 10th. The tenant says they’ll pay on the 15th. Codex asked why that was my problem as the property manager.

“I am being paid to make sure the owner has no reason to call me.”

Would I rather work with an owner who has savings or one who needs the rent to cover the mortgage? I picked the one with savings. That’s also the person who can afford to wait.

> **What I’d ask**<br>
> Has an owner who could afford to wait ever paid extra to get their rent on time? What made it worth it?

### [GreyTail Advisory](https://greytailadvisory.com/)

GreyTail helps developers finance projects like wind farms.

![A wind farm needs another £25 million. A phone number gets you a call. An introduction carries trust.](stories/greytail.svg)

I need to borrow £70 million to build a wind farm. The bank will lend me £45 million. I’d keep looking for investors.

Codex asked me to imagine I had the phone number of someone who could lend me the other £25 million. Would I still hire a GreyTail adviser?

Yeah, of course. The lender trusts the adviser. He has no idea who I am. Then I realized I’d want somebody to vouch for the adviser, too.

> **What I’d ask**<br>
> How did your last client meet you? Did someone put in a good word for you?

### [Mezzi](https://www.mezzi.com/)

Mezzi helps people manage investments across accounts.

![Seven investment accounts, a free connection and a closer look at a reviewer’s disclosure.](stories/mezzi.svg)

In this one I had seven investment accounts. I could already see them together for free. Couldn’t I set up the alerts myself, too?

We found a glowing review. I wasn’t sure I could trust it. The author [disclosed that he was an investor and affiliate](https://www.financialsamurai.com/mezzi-review/). I still wanted to know who was paying for Mezzi and why.

> **What I’d ask**<br>
> Where did your last few paying customers come from? What made them upgrade?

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
