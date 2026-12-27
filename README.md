# Sentence Domain

Web addresses that read as a sentence: `sunday-dinner.warms.us` says "Sunday dinner warms us." Two skills for your AI assistant:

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

Adding this plugin also adds the Message Domains connector, which rent-address uses. You sign in to it on Message Domains' own page. sentence-address works without it.

For other AI apps, see the [setup steps on GitHub](https://github.com/messagedomains-us/sentence-domain).

## Buy or rent

| | A domain to buy | An address to rent |
|---|---|---|
| Example | `bakewith.love` | `sunday-dinner.warms.us` |
| Sold by | Any registrar | Message Domains |
| Cost | Often $10 to $50 a year, sometimes far more | See below |
| Good for | Anything meant to last | A day, a week, a campaign, a gift, a sign |

For anything meant to last, the skill recommends a domain to buy.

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
- An address that names a real person costs three times the first price (a page of its own is added on top), for one or two years only, after an ID check. It has to be a public figure or your own legal name.
- You must be 18 or older.

## What your assistant can do with the Message Domains connector

| | |
|---|---|
| **Look** | See the verbs, search addresses and check one with its price. See your own leases, checkouts and pages |
| **Prepare** | Make a checkout or renewal link, or one link for several addresses if you are an organization on Message Domains' organization plan ($99 a month or $990 a year, separate from the leases). Cancel a checkout that you haven't paid |
| **Pay** | Nothing. You open the link, make the statements it asks for, and pay on Message Domains' page |
| **Change** | Send an address you rent to another site |
| **Publish** | Put up the page of an address you rent. The skill shows you a private preview first, a link that works for 24 hours, and asks for your yes |
| **Store** | Pictures you give it for your page, your request to hear by email when a taken address comes free (it can take that back too), and your vote for a verb that isn't offered yet |

Message Domains checks every address, page and target site against its [content policy](https://messagedomains.us/content-policy), and can refuse them.

## Names and politics

- The message is yours. The skill works from your words and never suggests whom to name.
- It won't put a private person's name in an address, unless it is your own legal name.
- A lease about a candidate, an officeholder or a ballot measure goes on a [public registry](https://messagedomains.us/registry) for at least five years, with the buyer's name, city and state and the amount paid. You can't opt out.
- Someone who is neither a US citizen nor a lawful permanent resident, or who acts for a foreign entity, may not use an address for a US election.

## What is received and kept

- **When it checks whether an address is free:** the name goes to Message Domains, or to the public registry that runs the ending: Verisign for .com and .net, Public Interest Registry for .org. No account is needed for that.
- **From your assistant:** only what it sends to Message Domains' tools, not your conversation.
- **When you rent:** your email address, your state and your answers at checkout, the address, the site or page and its pictures, and your lease and billing history. Card numbers go only to Stripe.
- **If an ID check is needed:** Stripe does it. Message Domains keeps the result and the name on the ID, and never receives the ID pictures or the selfie.
- **Checks:** addresses, page text, pictures and target sites go to AI models from Anthropic, OpenAI, Google and xAI, with your buyer type and state, and without your name, email or payment details.
- **How long:** your statements, page versions and check results for at least 5 years after the lease ends, and payment records for 7 years. A request to hear when an address comes free is deleted once the email is sent.
- **Visitors to a leased address** get no cookies. Message Domains counts visits and never stores an IP address in readable form.
- Message Domains doesn't sell personal information or train models on it.
- You can download your data or ask to delete your account on your account page, or write to privacy@messagedomains.us.

Read before using it: [privacy notice](https://messagedomains.us/privacy), [terms](https://messagedomains.us/terms), [content policy](https://messagedomains.us/content-policy).

## Our own promotion in answers

Message Domains' makers wrote these skills. When sentence-address shows addresses to rent, it says so once, beside domains that any registrar sells. rent-address works only with Message Domains.

## Support

support@messagedomains.us, or open an issue here.

MIT license. Made by OSHER MEVIN, INC.
