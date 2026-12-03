# Two Way SMS AI Chatbot: What It Does That a Blast Campaign Can't, Four Questions to Settle Before You Pay, and How to Model the Real First-Year Cost

A two-way SMS AI chatbot reads each inbound text, answers in context, and keeps the thread alive until the customer books, buys, or asks for a person. The buying decision rarely comes down to which AI model sits underneath. It comes down to four practical things: whether you can keep your existing number, how long carrier registration takes, who takes over when the bot gets stuck, and what the second year costs once any introductory pricing ends. This guide works through those four in order, then shows how to price a full year of service instead of just the first month.

> **Quick answer**
> - Pick the smallest plan that covers your monthly inbound volume. In this category, pricing usually tracks conversations or message counts rather than seats.
> - Get two things confirmed in writing before you pay: your current number can be hosted as-is, and carrier registration is handled for you.
> - 👉 [See CloseBot's current plans and pricing](https://app.closebot.com/a?fpr=li87)

## What "two-way" actually buys you

The difference shows up in the second message, not the first. A blast tool sends a scheduled message to a list and stops there; when someone replies, the reply lands in an inbox nobody is watching. A conversational agent takes that reply, works out what the person wants, and continues.

Concretely, that means reading the whole sentence instead of matching a keyword, asking a follow-up when the first message is vague, checking a calendar and booking a slot inside the thread, pulling an order status or account balance from your systems, and passing the thread to a colleague with the history attached. Capacity describes the split this way on its product page: blast campaigns "push one-way messages on a schedule," while an SMS AI agent "holds an actual back-and-forth, so when someone replies it keeps the conversation going." Opsei makes the same distinction in a comparison table that puts "one-way" against "natural, automatic."

Two-way also changes your compliance surface. Every vendor in this category handles STOP, START, and HELP automatically, and most log opt-outs across all your numbers. If you send marketing blasts today, you already know why that matters.

## Four questions to settle before you pay

### Can you keep the number customers already have?

Most established tools let you port or host an existing business number. Upfirst says it can host texting on the business number you already use without changing your phone service. Opsei lets you bring your own SMS-enabled number or use one it provides, and the same number can run voice and text.

Check the number type. Upfirst supports local US and Canadian numbers only, and states plainly that toll-free numbers can't text. If your main business line is toll-free, budget for a new local number and a reprint of anything that carries the old one.

### How long until you can actually send?

Carrier registration is the bottleneck, not the bot. Capacity, whose page is dated August 2026, writes that standard 10DLC registration "takes a few weeks and short codes can take longer, so it isn't a same-day setup." That's one vendor's account, but the underlying constraint is carrier-side and applies broadly. If you need texts going out this week, plan around a trial number or a manual inbox in the interim.

### Who takes over when the bot stalls?

Ask specifically whether a human can jump into a live thread and whether the bot steps aside. Opsei offers one-click handover with delivery and read receipts in a unified inbox. Capacity lets staff watch active sessions and take over at any point. Voizee's documentation says that when a person replies in the thread, the assistant steps aside automatically. All three are workable; what you don't want is a tool where handover means closing one window and opening another.

### Can you take card details or health information over text?

Capacity answers this directly: SMS isn't a secured channel, so payment or health data should move to a secure web form, and the agent's job is to guide the customer there. Treat that as the default for the category. If your booking flow needs a deposit, the bot should send a payment link, not collect the card number in the thread.

## The limits that rarely make the sales page

These are the constraints that turn up in FAQs and documentation rather than the headline. The examples below come from published vendor pages, which is where you should look for the equivalent on whichever tool you pick.

- **Number type.** Local numbers only in some cases; toll-free can't send texts on Upfirst.
- **Content type.** Upfirst sends text only, with no pictures. If your product needs an image to make sense, that rules it out.
- **Outbound marketing.** Upfirst replies to people who contact you first and explicitly doesn't send broadcasts, promo codes, or cold outreach. Several tools in this category are built for inbound conversations, not list campaigns.
- **Opt-out behavior.** On Upfirst, a STOP unsubscribes the contact immediately, and neither you nor the AI can text them again unless they reply START. That's stricter than some marketing tools, where a manual override exists.
- **Registration lead time.** Weeks, not hours, per Capacity's stated timeline.

## What a year actually costs

Monthly sticker price is the smallest line item. Build the number from five parts:

1. Monthly platform fee × 12
2. Number rental, if the number isn't yours
3. Per-message or per-conversation overage above the plan allowance
4. Carrier registration fees, if not bundled
5. Setup labor, meaning the hours spent loading your knowledge base and testing flows

Then run it again for year two without any first-year discount.

Only one vendor in this comparison publishes a price at all. Upfirst lists plans starting at $24.95 a month, with unlimited texting on every paid plan, and a 14-day free trial that includes 25 texts and requires no credit card. At that rate the platform fee is $299.40 for a year before number rental or overage. Opsei, Capacity, and Voizee publish no pricing on their product pages, which means a quote request and a written confirmation of what the quote covers.

Don't read $24.95 as the market rate. It's one vendor's entry price, and it sits at the low end of what business SMS AI tends to cost once registration and message volume are included.

👉 [Check what CloseBot charges for the plan size you need](https://app.closebot.com/a?fpr=li87)

## Who shouldn't buy this

**You need promotional blasts.** Conversational SMS tools are built for inbound. If your quarter depends on a 5,000-message promo push, keep your marketing platform and add a conversational agent for replies.

**You need to send images.** Text-only is a real constraint on Upfirst and worth confirming everywhere else. Product catalogs, diagrams, and before/after photos don't survive.

**You need numbers outside the US and Canada.** Upfirst is explicit about its coverage. Confirm country support before you build anything.

**You need to be live this week.** Carrier registration makes that unlikely.

There is a fifth path if you have engineering time: build it. AWS publishes an open-source sample (MIT-0 licensed) that wires Pinpoint to SNS, triggers a Lambda function, and passes the sender's number and message to Lex, which uses the phone number to hold conversation context and replies through Pinpoint. It's the same architecture the SaaS tools wrap in an interface. The sample's own README warns that if the number also sends outbound notifications, you must handle STOP requests before going to production. That warning is the whole reason most teams buy instead of build.

## FAQ

**How much does a two-way SMS AI chatbot cost?**
Published entry pricing in this category starts around $24.95 a month with unlimited texting (Upfirst). Most vendors don't publish prices and quote per deal. Budget for number rental and registration on top of the platform fee.

**Is there a free trial?**
Upfirst offers 14 days with 25 texts included and no credit card required. Ask any other vendor for trial terms in writing, including whether texts sent during the trial are billed.

**Can I use my existing business number?**
Usually yes, if it's an SMS-capable local number in a supported country. Toll-free numbers are the common exception.

**Can a human take over mid-conversation?**
On the tools that document it, yes. Opsei, Capacity, and Voizee all describe live takeover with the conversation history intact.

**Which countries are supported?**
Coverage varies by vendor and is usually limited to North America at the entry tier. Confirm before you commit, because a number you can't register is a plan you can't use.

## Picking your plan

Match the tier to what you actually ask the bot to do, not to how impressive the feature list looks.

- **Answering questions and capturing leads only** → the entry plan. You need message volume and a knowledge base, nothing more.
- **Booking appointments inside the thread** → the tier that includes calendar integration. This is the single feature most worth paying for, because it removes a click from the customer's path.
- **Multiple numbers or locations** → the tier that covers additional numbers, and confirm registration is included per number.
- **API access, white-label, or data residency** → enterprise. Opsei, for example, reserves US data residency for enterprise plans.

Two things to confirm before you enter a card: the overage rate once you exceed the plan's message allowance, and whether registration fees are one-time or recurring. Both change the year-two number more than the monthly fee does.

👉 [Start with CloseBot's plan list and match a tier to your workload](https://app.closebot.com/a?fpr=li87)
