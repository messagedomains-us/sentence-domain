---
name: rent-address
description: Rents a sentence address such as library.enriches.us from Message Domains and sets it up. It checks that the address is free, says the price and terms, prepares the checkout for the person to pay, and points the address at their site or designs its one-page site. Use when someone has picked a {subject}.{verb}.us address, wants to lease one, or wants to change where one goes or what its page shows.
license: MIT
compatibility: Needs the Message Domains MCP server (https://messagedomains.us/mcp) and a Message Domains account. Looking is free; leases are paid by the person on messagedomains.us.
metadata:
  author: messagedomains.us
  version: "1.0.0"
---

# Rent an address

## 0. Check the connector

If `prepare_checkout` is not among your tools, Message Domains has not been added. Tell the person in a few lines, then stop:

- In Claude: add a custom connector named Message Domains at `https://messagedomains.us/mcp`, then sign in on its page (Google, a link sent by email, or a passkey).
- In another app that takes a remote MCP server: the same address.
- Or without any connector: choose and pay at https://messagedomains.us.

## 1. Say what renting means, first

In a few lines, before the checkout:

- **It is a lease.** The person has the address for the term they pay for, and never owns it. Some of the verb domains belong to other owners; if one leaves, the lease runs to the end of the paid term and does not renew after it. For something meant to last, a domain of their own costs far less.
- **Prices**, with a page of its own in brackets: a day $9.90 ($11.80), a week $39 ($48.90), a month $99 ($114), a quarter $279 ($318), a year $999 ($1,149), two years $1,799 ($2,069). Sales tax may be added. `check_address` gives today's price; if it differs, use that one.
- **Renewal:** a month and a quarter renew by themselves until cancelled under Account, Billing. The other terms are paid once and end.
- **Start:** a day or a week starts when the address goes live after payment. It can't be booked for a later date, so for an event the person pays shortly before.
- **Refunds:** in full if the site or page fails the check and the person asks before the address goes live. None for ending a lease early or cancelling.
- **A real person's name** costs three times as much, for a year or two only, with an ID check. It has to be a public figure or the buyer's own legal name.
- The person must be 18 or older.

## 2. Check and choose

Run `check_address`. If it is taken, offer the same subject on other verbs with `search_addresses`. If the person wants to wait for it, `notify_when_free` emails them when it comes free; everyone waiting hears at once, and the first to pay gets it.

Then settle two things:

- **The term.** Suggest the shortest one that covers what they need.
- **Where it goes.** To a site they have (redirect), or to a page of its own (hosted). If they have a page already, a redirect is cheaper.

## 3. Prepare the checkout

Ask these, and use only their answers:

1. Who is buying: a person, an organization or business, or a political committee?
2. Will the page or the site sell goods?
3. Is it about a candidate, an officeholder or a ballot measure? If so, the lease is listed in a [public registry](https://messagedomains.us/registry) for at least five years, with the buyer's name, city and state and the amount paid, and there is no opting out. Someone who is neither a US citizen nor a lawful permanent resident, or who acts for a foreign entity, may not use an address for a US election, candidate, officeholder or ballot measure.

Repeat the address, the term, the price and where it goes, in one line. Wait for a yes, then call `prepare_checkout` and give the person its link.

Say plainly: "Nothing is held until you pay, and paying is yours to do." On that page the person checks the order, makes the statements it asks for, and pays through Stripe. You can't do either for them. If they change their mind, `cancel_order` drops the checkout, and nothing was paid.

After they say that they have paid, `order_status` tells when the address is live, usually within a few minutes. If the check refuses it, give the rule it names and what they can change.

## 4. The page, if it has one

Read `page_guide` first. Ask its few questions, and use only what the person gives you: no invented facts, numbers, quotes or photos.

`preview_page` gives a private link that lasts 24 hours. Change it as often as they like. Call `publish_page` only after the person has seen the preview and said yes: it goes public once it passes the content check.

## 5. Later

- `set_redirect` sends the address to another site. The new site is checked first, and the present one stays up meanwhile.
- `list_addresses` shows what they rent and when each lease ends.
- To renew one that was paid once, `prepare_renewal` makes the link, from 30 days before the end.

## Rules

- Never say that an address is reserved, held or theirs before `order_status` says that it is paid.
- Never answer the checkout's questions for the person.
- Don't suggest whom to name, and don't take a side: the message is the person's.
- One address at a time, unless they ask for more.
