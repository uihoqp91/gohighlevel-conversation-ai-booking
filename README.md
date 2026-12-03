# GoHighLevel Conversation AI booking bot: how to build one, what the three workflow outcomes really mean, and when CloseBot earns its bill

Yes, GoHighLevel can book appointments inside the chat. Conversation AI checks the calendar you connect, offers the open slots, closes the booking in the conversation and fires your reminder workflow afterwards. HighLevel says you can have a working chatbot the same day, and for a business with one calendar and one service that is close to accurate.

What the marketing pages skip is where the built-in bot stops: which calendar types it refuses to touch, which bot types can route across multiple calendars, and why a conversation can end without a booking even when everything looks configured. Those details decide whether you build inside HighLevel or pay a third-party tool on top of it.

> **Quick pick.** One calendar, one service, already paying for HighLevel: build the bot with the built-in Appointment Booking Conversation AI workflow action and skip the extra subscription. An agency reselling AI receptionists to clients, or running several calendars on a flow-based bot: CloseBot Business is $97/mo, or $81/mo billed yearly, with a 7-day trial on paid plans.
> 👉 [Start a CloseBot trial and check current plan pricing](https://app.closebot.com/a?fpr=li87)

## Two routes into the same calendar

GoHighLevel ships its own AI. Conversation AI is the product doing the thinking; the chatbot is what your customer sees in the widget or the SMS thread. It can answer from a knowledge base, qualify a lead and book a slot without a human touching the thread.

CloseBot is a separate subscription that connects to HighLevel through a native integration, and it does the same core job with a different emphasis: an agency-facing portal, white-labeling and per-message re-billing. It handles text channels only, so if you need the AI answering phone calls, neither CloseBot nor a chat widget solves that.

The build steps below apply to the HighLevel bot. The cost section covers both.

## What each route costs before you build anything

HighLevel charges twice. The plan gets you the account: Starter is $97/mo for up to three clients, Unlimited $297/mo, and the top tier $497/mo. Then AI usage sits on top. The AI Employee Growth add-on is listed at $50/mo per sub-account for 1,000 responses, with an Unlimited version at $97/mo per sub-account. Phone numbers, SMS and email are metered separately.

CloseBot's structure is flatter for a single business and more flexible for an agency:

| Plan | Who it fits | What you get | Price | Trial and refund | Start |
| --- | --- | --- | --- | --- | --- |
| Free | Testing the builder on real leads | Up to 100 AI replies a month | $0 | — | [Open a free CloseBot account](https://app.closebot.com/a?fpr=li87) |
| Business | One business or a small agency | Message costs included up to your limit, wallet-based overage protection | $97/mo, or $81/mo billed yearly | 7-day trial on paid plans; no refunds | [Start the CloseBot Business trial](https://app.closebot.com/a?fpr=li87) |
| Agency | Agencies reselling to clients | White-label client portal, re-billing at your own markup, unlimited seats, unlimited training uploads, up to 100k AI replies, $0.012 per message billable to clients | Plan fee shown at checkout | 7-day trial on paid plans; no refunds | [Start the CloseBot Agency trial](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Two warnings on that table. CloseBot's own pages have disagreed about the entry price, and plans plus message rates changed twice during 2026, so read the number at checkout rather than trusting any review, this one included. There are also no refunds outside what the law requires, which makes the 7-day trial the only cheap way to find out whether the builder suits you.

## Three ways to build the bot, and which one to pick

Inside HighLevel, go to AI Agents. You get three entry points.

**Bot builder** (AI Agents → Conversation AI → Create bot) gives you full control. Choose prompt-based or the visual flow builder, then pick a goal: General Q&A, Appointment booking, Marketplace templates, or Start from scratch. Pick Appointment booking if the bot's job is filling a calendar.

**AI builder** (AI Agents → Getting started) is a chat window that asks what the agent should do and generates the receptionist for you. Faster, less control over the fine print.

**Agent templates** (AI Agents → Agent Templates) is the shortest path. Some templates are paid, some free, so check before installing.

The official five-step version is even simpler: create or edit the bot, set the goal to appointment booking, connect a calendar, configure post-booking actions (send the booking link only after qualification, trigger a confirmation workflow, hand off to a human after scheduling), then save and launch.

Before you switch it live, decide the mode. **Suggestive** drafts replies for a human to approve. **Auto-pilot** sends on its own. **Off** disables it. Run Suggestive for a week on real traffic if the business has never had a bot answering leads; you will find the ten questions the knowledge base cannot answer, and those are the ones that lose bookings.

On channels, HighLevel's product page lists SMS, WhatsApp, Facebook Messenger and Instagram DMs, and its blog adds live chat and website chat widgets. Email shows up in third-party tutorials but not in HighLevel's own documentation, so treat it as unconfirmed.

## Single calendar, multiple calendars, or a services calendar

One calendar is the fastest path to launch. Every booking request lands in the same place, and there is nothing to misroute. Use it when you sell one thing, or when a single front desk handles everything.

Multiple calendars are for multi-service or multi-department setups. Each calendar needs a clear description and trigger keywords, and you can nominate a fallback calendar to catch requests that match nothing. There is one hard limit here: **multiple calendar booking is currently available only for prompt-based Conversation AI bots.** If you built on the visual flow builder, the routing simply is not available to you.

Services Calendar (v2) is the third option. Select Services in the setup and pick the public-facing services the AI should handle, and it can book using staff selection, add-ons and variations. Two exclusions: private services are not supported, and the bot does not collect online payment during the booking flow. If you take deposits at booking time, that happens outside the conversation.

Cancellations and reschedules are supported when you enable them, and the Flow Builder includes a Book Appointment AI action alongside the cancel and reschedule options.

## The workflow action, and the three outcomes that trip people up

This is the most controllable way to put a booking bot in front of live traffic, because it lives inside a workflow and hands off cleanly to whatever comes next.

Add **Appointment Booking Conversation AI Bot** as an action after your trigger, pick the calendar, and set the conversation rules. The action generates three outcome branches automatically. You do not build them by hand:

- **Timeout**
- **Appointment Was Booked**
- **Appointment Was Not Booked**

Timeout and Not Booked are different results, and mixing them up breaks the automation downstream. **Timeout** fires when the contact stops replying inside the window you set. **Appointment Was Not Booked** fires when the AI hits its message cap without closing the booking. A contact who ghosts you and a contact who argues about times for twenty messages need different follow-up, which is why the two branches exist separately.

The message cap runs from **5 to 25 messages**. Set it too low and a chatty lead gets cut off mid-negotiation; too high and the bot keeps pushing after the conversation has clearly died. Timeout units can be minutes, hours or days.

Three more settings worth knowing:

**Recurring calendars are not supported by this action** and will not appear in the calendar dropdown. If your business runs on repeating appointments, this action is not the tool for it, and you will find that out halfway through configuration if you have not checked first.

**The confirmation message toggle.** Turn off "Don't let the bot send confirmation message" and the bot stays quiet after booking. That means you have to add your own confirmation step to the Appointment Was Booked branch, or the customer hears nothing.

**Response wait time.** A short delay lets the AI merge several rapid-fire messages into one reply. Someone who sends "Hi" and then "I want to book a consultation" three seconds later should get one answer, not two.

Personality and Additional Instructions are separate fields. Personality sets the tone and how the AI represents the business. Additional Instructions carry the rules specific to this workflow, such as what the bot must confirm before offering a slot.

## Why the bot stops one message short of a booking

Most failed setups come down to one of these:

**The calendar description is doing work it cannot do.** Descriptions help the bot pick the right calendar. Anything the customer needs to hear, including hours, service details, availability expectations and how booking works, belongs in the main prompt or the training content. HighLevel wrote a FAQ entry specifically because people get this wrong.

**The date got read against the wrong day.** Conversation AI resolves "tomorrow" and weekday names against the timestamp of the contact's original message, not the moment they reply. A lead who writes at 11pm and answers the next afternoon still gets tomorrow counted from the first message. It is the right behaviour, and it surprises people who test by replying hours later.

**A private service or a recurring calendar was selected.** Neither will complete a booking in the flows described above.

**The prompt never told the bot to book.** A bot trained only on marketing copy will answer questions happily and never ask for a time. Set the goal to appointment booking and give it explicit instructions about when to offer slots.

## Where CloseBot earns the extra bill, and where it does not

CloseBot's pitch is aimed at agencies, not at the chiropractor with one calendar. The Agency plan carries a white-label client portal, re-billing at your own markup, unlimited team seats and unlimited training uploads, with messages at a flat $0.012 that you pass to clients. If you manage ten sub-accounts and want the AI line item to be a revenue line rather than a cost, that structure is the reason to pay twice for the same function.

The Business plan is the simpler case: message costs are included up to your limit, with wallet-based overage protection when you exceed it, at $97/mo or $81/mo billed yearly. Compare that against $50/mo per sub-account for 1,000 HighLevel AI responses and do the arithmetic on your actual conversation volume, not the demo volume.

What CloseBot does not fix: it is text-only, so no voice agent. Reviewers on G2 flag a learning curve, and one Trustpilot reviewer described it as "too complicated and features are constantly changing" in December 2025. Treat the 7-day trial as the real evaluation, and run your ten most common customer questions through it before you pay.

👉 [Compare CloseBot plans and start the 7-day trial](https://app.closebot.com/a?fpr=li87)

## The decision, in one pass

One calendar, one service, already inside HighLevel: use the built-in Appointment Booking Conversation AI workflow action. Set the message cap around 10 to start, set a timeout in hours rather than days, and put your service details in the prompt instead of the calendar description.

Several calendars and a flow-based bot: either rebuild as a prompt-based bot so multi-calendar routing becomes available, or move the booking layer to CloseBot.

An agency reselling to clients with white-label and message markup: CloseBot Agency, once you have confirmed the plan fee at checkout.

Before you enter a card number anywhere, confirm three things. The plan price on the checkout screen, because CloseBot's published numbers moved twice in 2026. The refund position, because there isn't one. And whether your bookings repeat, because recurring calendars are not supported in HighLevel's booking action and no amount of prompt tuning changes that.

👉 [Check current CloseBot pricing and start free](https://app.closebot.com/a?fpr=li87)
