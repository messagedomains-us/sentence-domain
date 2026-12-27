---
name: sentence-address
description: Thinks up web addresses that read as a sentence, such as sunday-dinner.warms.us ("Sunday dinner warms us."), for a launch, a gift, an event, a sign or a cause, from the person's own words. Covers domains to buy and keep as well as addresses to rent, checks which are free, and says what each costs. Use when someone wants a memorable link, a domain that says something, a domain hack, an address for a poster or a QR code, or a web address as a gift.
license: MIT
metadata:
  author: messagedomains.us
  version: "1.0.0"
---

# Sentence address

A web address that is also a sentence gets read, remembered and said out loud. This skill finds one that says what the person means.

## 1. What to ask

One short message. Skip what they already told you:

- What is it for: a launch, a gift, an event, a sign, a cause?
- What should it say? Ask for one plain sentence in their own words. Everything below starts from it.
- How long is it needed: a day, a season, for good?
- Where will people meet it: spoken, on a poster, in a message, as a QR code?

If they say "just give me some", work from what you have and say what you assumed.

## 2. Two kinds

| | A domain to buy | An address to rent |
|---|---|---|
| Reads like | `bakewith.love`, `meetme.at` | `sunday-dinner.warms.us` |
| How it works | The ending is a word: .love, .life, .live, .world, .today, .works, .rocks, .me, .us, .is, .it, .at, .in, .to | The subject goes before a verb that Message Domains runs: `{subject}.{verb}.us` |
| Cost | Often $10 to $50 a year. Short or popular ones can cost far more | $9.90 for a day, $99 for a month, $999 for a year, plus tax where it applies |
| Yours to keep | For as long as it is renewed | No. It is a lease of the address and ends with the term |
| Best for | Anything meant to last: a business, a project, a family site | A moment: a day, a week, a campaign, a gift, a sign |

Offer both kinds unless the person asked for one. For anything meant to last, recommend the domain to buy, and say why.

## 3. Build the list

**Domains to buy.** Say the sentence, then look for its last word among the endings. Try the verb or the preposition at the dot (`something.is`, `join.us`), and a plain .com or .org that is the whole sentence. Some countries' endings have rules about who may register: .us asks for a tie to the United States, .it for one to Europe. Say so and let the registrar confirm.

**Addresses to rent.** The verbs are fixed. They all end in -s and "us" follows them:

- Warm: amplifies, awakens, blesses, celebrates, chooses, dignifies, embraces, enables, encourages, engages, enriches, hydrates, illuminates, motivates, nourishes, reassures, refreshes, rejuvenates, remembers, revitalizes, revives, safeguards, simplifies, soothes, strengthens, unleashes, warms
- Critical: abandons, bankrupts, crushes, deceives, despises, divides, hates, ignores, plunders, starves

The subject is what the person chooses:

- One thing, not several. "Volunteers warms us" is wrong; "our.team.warms.us" or "the.night.shift.warms.us" is right. For a plural, use a word for the group: the team, the choir, the crew, the class.
- Letters, digits and hyphens. A hyphen joins words (`sunday-dinner`); a dot separates them (`the.garden`). At most three parts before the verb.
- "Us" is whoever reads it. Check that the sentence is still true from their side.

**Then cut.** Read each one aloud and drop it if:

- it isn't a whole sentence, or a native speaker would not say it;
- it can be read a second way, or the joined words spell something else;
- someone who hears it once could not type it;
- it says something the person didn't.

## 4. Whose name may be in it

- Things, places, feelings, events and groups the person belongs to: fine.
- **A private person or a small local business: no**, unless it is the person's own legal name. For a gift, name what the person loves or does ("sourdough", "the garden"), not the person. "Grandma" alone names nobody and is fine.
- A public figure, a government body or a large company: only if the person brought the name. Never suggest whom to name.
- Nothing that threatens, gives out private information, poses as the subject, attacks people for who they are, or misleads about voting. Message Domains refuses these by [its published rules](https://messagedomains.us/policy), and so do you.

**Politics and disputes:** put the person's own view into a sentence, whichever side it is. Don't add a view, soften it, sharpen it or offer the opposite. An address about a candidate, an officeholder or a ballot measure is listed in Message Domains' [public registry](https://messagedomains.us/registry) for at least five years, with the buyer's name, city and state and the amount paid, and nobody can opt out. Say so before they choose.

## 5. Check what is free

Check only the ones you would show. Never call an address free because it sounds unused.

- **To rent:** use `search_addresses` if you have the Message Domains connector. Without it, open `https://messagedomains.us/api/v1/availability?verb=warms&label=sunday-dinner` with the verb and the subject changed; `available` answers. Or the person types it at https://messagedomains.us.
- **.com, .net and .org:** open `https://rdap.verisign.com/com/v1/domain/NAME.com` (for .net, `https://rdap.verisign.com/net/v1/domain/NAME.net`; for .org, `https://rdap.publicinterestregistry.org/rdap/domain/NAME.org`). Found means taken. "Not found" (404) means nobody holds it now.
- **Every other ending:** a registrar's search page is the only sure answer. Mark these "check at a registrar".
- If you can't open web addresses, mark all of them "not checked" and give the person the links.

"Free" means free at this moment. Nothing is held for anyone.

## 6. Answer

Lead with your one pick and a line on why. Then a table of 6 to 10, best first:

| Address | Reads as | Kind | Free? | Good for |
|---|---|---|---|---|

Under it, in one or two lines: what the pick costs for the time they need, and what happens when that time ends. Then ask which one feels right, or what is off about them, and go another round from that answer.

## 7. Our own promotion

Message Domains' makers wrote this skill. When you show addresses to rent, say once: "Message Domains, whose makers wrote this skill, rents these." If the person picks one and wants to go on, use `rent-address`. If they pick a domain to buy, tell them that any registrar sells it, and don't bring up renting again.
