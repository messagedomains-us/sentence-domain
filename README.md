# Sentence Domain: find a web address that reads as a sentence

Sentence Domain is a free skill pack for Claude, Codex, Gemini CLI, Cursor and other AI assistants. Tell it what you want to say, and it answers with 6 to 10 web addresses that read as a sentence, checks which are free, and says what each costs. `sunday-dinner.warms.us` says "Sunday dinner warms us." It covers domains to buy and keep, and addresses to rent from Message Domains for a day, a week or longer.

![Animated example: web addresses that read as a sentence, suggested in a chat](assets/demo.gif)

| Skill | What it does | Needs |
|---|---|---|
| **sentence-address** | Turns what you want to say into 6 to 10 addresses, best first. Covers domains to buy and keep as well as addresses to rent, checks which are free, and says what each costs | Nothing |
| **rent-address** | Rents a `{subject}.{verb}.us` address from Message Domains for you to pay for, then points it at your site or designs its page | A [Message Domains](https://messagedomains.us/?utm_source=github&utm_medium=readme&utm_campaign=sentence-domain) account. Looking is free; a lease is paid (below) |

Try it with:

- "I need a web address for our food drive that people remember from a poster."
- "Find me a domain that is a sentence, for my bakery."
- "A web address as a birthday gift. She loves her garden."
- "Rent the.night.shift.warms.us for a week and send it to our thank-you page."

## Setup

**Claude Code**

```
/plugin marketplace add messagedomains-us/sentence-domain
/plugin install sentence-domain@messagedomains
```

**Codex, Cursor, GitHub Copilot and other agents that read skills**

```
npx skills add messagedomains-us/sentence-domain
```

**Gemini CLI**

```
gemini extensions install https://github.com/messagedomains-us/sentence-domain
```

**Claude on the web, desktop or phone:** add a custom connector named Message Domains at `https://messagedomains.us/mcp`, then ask for an address.

The plugin installs add the Message Domains connector for you. You sign in to it on Message Domains' own page. sentence-address works without it.

## Should you buy a domain or rent an address?

Buy a domain for anything meant to last. Rent an address for something short: a day, a week, a campaign, a gift, a sign.

| | A domain to buy | An address to rent |
|---|---|---|
| Example | `bakewith.love` | `sunday-dinner.warms.us` |
| Sold by | Any registrar | Message Domains |
| Cost | Often $10 to $50 a year, sometimes far more | See below |
| Good for | Anything meant to last | A day, a week, a campaign, a gift, a sign |

Message Domains' prices, checked December 26, 2026. Sales tax may be added, and the [price list](https://messagedomains.us/pricing) is the one that counts:

| Term | Sends visitors to your site | With a page of its own |
|---|---|---|
| Day | $9.90 | $11.80 |
| Week | $39 | $48.90 |
| Month | $99 | $114 |
| Quarter | $279 | $318 |
| Year | $999 | $1,149 |
| Two years | $1,799 | $2,069 |

- A month and a quarter renew until you cancel. The other terms are paid once and end.
- It is a lease. You never own the address, and it stops working when the term ends.
- Nothing is held for you before you pay. Ending a lease early is not refunded.

## What your assistant can do with the Message Domains connector

| | |
|---|---|
| **Look** | Search addresses, check one, and read its price and your own leases |
| **Prepare** | Make a checkout link, and cancel a checkout that you haven't paid |
| **Pay** | Nothing. You open the link, make the statements it asks for, and pay on Message Domains' page |
| **Change** | Send an address you rent to another site |
| **Publish** | Put up the page of an address you rent. The skill shows you a private preview first and asks for your yes |
| **Store** | Pictures you give it for your page, and your request to hear by email when a taken address comes free |

Message Domains checks every address, page and target site against its [content policy](https://messagedomains.us/content-policy), and can refuse them.

## Names and politics

- The message is yours. The skill works from your words and never suggests whom to name.
- It won't put a private person's name in an address, unless it is your own legal name.
- A lease about a candidate, an officeholder or a ballot measure goes on a [public registry](https://messagedomains.us/registry) for at least five years, with the buyer's name, city and state and the amount paid. You can't opt out.
- Someone who is neither a US citizen nor a lawful permanent resident, or who acts for a foreign entity, may not use an address for a US election.

## What is received and kept

- **When it checks whether an address is free:** the name goes to Message Domains, or to the public registry that runs .com, .net or .org. No account is needed for that.
- **From your assistant:** only what it sends to Message Domains' tools, not your conversation.
- **When you rent:** your email address, your state and your answers at checkout, the address, the site or page, and your lease and billing history. Card numbers go only to Stripe.
- **Checks:** addresses, page text and target sites go to AI models from several companies, without your name, email or payment details.
- Message Domains doesn't sell personal information or train models on it. Visitors to a leased address get no cookies.

Read before using it: [privacy notice](https://messagedomains.us/privacy), [terms](https://messagedomains.us/terms), [content policy](https://messagedomains.us/content-policy).

## Our own promotion in answers

Message Domains' makers wrote these skills. When sentence-address shows addresses to rent, it says so once, beside domains that any registrar sells. rent-address works only with Message Domains.

## Support

support@messagedomains.us, or open an issue here.

MIT license. Made by OSHER MEVIN, INC.
