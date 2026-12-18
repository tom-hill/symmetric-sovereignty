---
type: publication
kind: practice
status: published
created: 2026-12-17
question: How do I grow without investors?
description: Do you really have to have investors to grow your company? You're right to question it, and you can grow without it. Here we take a look at how, and when investment is still the right choice.
image:
image_alt:
image_caption:
destination: reyor.co.uk
drafted-by: Tom
from:
tags:
  - published
---
# How do I grow without investors?

The eternal question of all founders as they try to build something. It comes from two places; Finding funding is hard, so even when you start out wanting it, you start to wonder how you grow without it; You want to grow your business, but growing it without a big pot of money is hard work, and you wonder if getting investment is the only choice.

The TLDR; You do it through efficient, effective process, and utilising the profits that brings you.

There is a common theme in both the scenarios I described above … no matter what way you set out to grow your business. Growing a business is hard work, really hard work.

I'll caveat up front here. I lead Product and Engineering teams, which is often one of, if not the, most expensive functions in a business. I'm not a financial adviser, or an accountant, so I will name options, but please seek professional advice from someone who is qualified before acting on anything relating to the financing of your company.

So back to the question at hand "How do I grow without investors?"

## Is it normal not to raise?

Let's start by addressing the inevitable question for both sides mentioned above. Despite what social media, and even mainstream media might make you think, it is actually the most common way to grow a business, even a software business.

In fact, [British Business Bank data](https://www.british-business-bank.co.uk/our-impact/research-and-publications/small-business-equity-tracker-2026/factsheet) shows UK smaller businesses closed 2,002 equity deals in 2025. At the time, [GOV.UK data](https://www.gov.uk/government/statistics/business-population-estimates-2025/business-population-estimates-for-the-uk-and-regions-2025-statistical-release) shows there were 5.69M private businesses. Of those, [195K were software and IT businesses, and only 52K had employees](https://assets.publishing.service.gov.uk/media/68dbccc9c487360cc70c9f4e/BPE_2025_detailed_tables.xlsx). So even if we wrongly assume every deal went to that narrow pool of 52K, fewer than 4% raised equity. Across all 195K software and IT businesses, it’s about 1%.

Not raising is not only normal, raising money is a rare exception.

## Will we grow slower?

A reasonable next question. Maybe you even already knew that raising was the exception, not the norm. But the more surprising answer is: not by as much as you'd think. The same data also points to an advantage beyond growth for not seeking investment.

According to [SaaS Capital’s 2026 survey of private SaaS companies](https://www.saas-capital.com/research/private-saas-company-growth-rate-benchmarks/), bootstrapped companies grew 20% vs 25% for equity-backed companies. And now for the good news: within that same survey, [83% of the bootstrapped companies were profitable or close to break-even, compared with only 52% of equity-backed companies](https://www.saas-capital.com/blog-posts/spending-benchmarks-for-private-b2b-saas-companies/). (SaaS Capital lends to companies like these, so bear that in mind.)

So, you may grow a little slower, but you're far more likely to be profitable as you grow. Which, as a founder, is surely music to your ears right now?

And if you want the cherry on top, here are some companies that have gone this route and still become names you’ll likely recognise.

[Mailchimp never took outside funding and was sold to Intuit for $12 billion](https://www.axios.com/2021/09/16/intuit-buy-mailchimp-billionaire-ben-chestnut), the richest sale ever of a private bootstrapped company.

[Zoho (the CRM) has surpassed $1bn in revenue and 100M users without ever taking external funding](https://www.zoho.com/news/zoho-celebrates-100-milliion-users.html).

37signals, who make Basecamp, has [been profitable every year for 27 years, is 100% funded by customer revenue and generates tens of millions in annual profit](https://podcasts.apple.com/podcast/id1701718200?i=1000760002816).

So it’s not simply that small companies are profitable and stay small, while the big names are funded. You can still be a big name and never take funding.

## Where does the money for growth come from then?

I think the 37signals example above says it best. It comes from revenue, which means finding and keeping paying customers. There are of course other models of funding beyond equity financing, which I'll come to in a bit.

What I just wrote probably makes you think a bit of a "duh, thanks, I completely didn't realise that making money gave me money to grow" moment. You already know that, hopefully everyone does, that's not really the problem that led you here. You have a company that is making money, but the margins are thin, and growth is hard because you don't have enough capital to invest … this is what led you to the question of "can I grow without investors" in the first place (at least for one half of the original two personas I described in the intro).

Don't worry though, I don't just want to throw some data at you and call it done. That wouldn't be much help.

So now let's start to resolve it a bit.

## Where is our money going today?

Let’s start at the top. I’m a big fan of value stream mapping. This is a process of looking at the journey that ideas take through your business, from inception through to the delivery of that idea to your customer, in a way that creates value for them and cash for you.

At a high level, it looks like this:

1. **Pick one journey and agree where it starts and ends.** For example, from “a customer asks for something” to “the customer is using it and paying for it”. Many software guides, [including DORA’s](https://dora.dev/guides/value-stream-management/), start at code commit. Start earlier, because that’s usually where the longest waits hide.

2. **Get someone from every step in the room.** That means sales, product, engineering, QA, ops and support. [DORA suggests no more than ten people](https://dora.dev/guides/value-stream-management/), and that you map how work really flows, not how the process document says it should.

3. **Draw each step in order.** Keep it to roughly 5 to 15 boxes on a whiteboard or digital canvas.

4. **For each step, write down three numbers.** Process time is how long the work takes if someone does it without interruption. Lead time is how long it actually takes, waiting included. Percent complete and accurate is how often the work arrives ready to use without being sent back ([AWS guide](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-devops-value-stream-mapping/create-value-stream-map.html)).

5. **Add it all up.** Compare the total time spent working with the total time from start to finish. The gap is where your money is sitting idle. The steps with the [biggest gap between lead time and process time are your speed constraints](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-devops-value-stream-mapping/create-value-stream-map.html), and the steps with the lowest percent complete and accurate are your rework problems.

6. **Fix the biggest constraint first, then map again.** [DORA’s guidance](https://dora.dev/capabilities/continuous-delivery/) is to draw how you want the stream to look in six months and set aside team capacity to get there.

If you want a deeper, more thorough walkthrough with a worked example, then AWS has a free resource available for you; [AWS’s guide to development value stream mapping](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-devops-value-stream-mapping/create-value-stream-map.html).

![[value-stream-map · wide 1200 1.png]]

It’s also worth taking a look at where your engineers are spending time. Although they are very likely working very hard and doing everything they can, it’s not uncommon to discover that a larger and larger portion of their time gets spent on Business as Usual type activity, rather than on the work that drives the revenue. This tends to grow as a company gets older and bigger. Lehman’s laws of software evolution note that software [gets more complex as it evolves unless work is done to reduce it](https://www.cs.kent.edu/~jmaletic/cs63902/Papers/Lehman96.pdf), and [developers on larger teams spend more time on code maintenance than those on smaller teams](https://www.sonarsource.com/professional-open-source-key-insights-survey-report.pdf).

- [IDC found that application development accounted for just 16% of developers’ time in 2024](https://www.infoworld.com/article/3831759/developers-spend-most-of-their-time-not-coding-idc-report.html). The majority went on operational and supporting tasks such as CI/CD, monitoring and security.
- [Stripe’s Developer Coefficient study](https://stripe.com/files/reports/the-developer-coefficient.pdf) found the average developer spends more than 17 hours a week dealing with maintenance issues, such as debugging and refactoring. That is around 40% of their working week.
- In [Atlassian’s 2026 report](https://www.atlassian.com/blog/development/developer-experience-report-2026), the biggest sources of friction were finding information, meetings, context switching, technical debt and unclear requirements. None of those are things a customer pays for.

I have written some other pieces on [growing what each engineer delivers](https://www.reyor.co.uk/desk/how-do-i-scale-engineering-without-funding/), and resolving [problems with work that is waiting](https://www.reyor.co.uk/desk/why-are-my-developers-slow-to-ship/), that can help alleviate some of the problems these activities cause. And it works.

I once came into a company that had a team of engineers built from mergers and acquisitions, where the team’s [delivery reliability](https://www.reyor.co.uk/desk/why-do-our-deadlines-keep-slipping/) was only 50% (meaning only half of the things they said they’d do got done roughly on time). This was leading to increasing customer churn. By applying some of the techniques outlined in the pieces above, and getting the team closer to the customers, [we increased reliability to over 90%, and managed to save a $300K account from churning.](https://www.reyor.co.uk/work/)

Keeping cash is just as important as bringing in new cash when you are trying to invest in your own growth.

## What about loans, grants, and other funding methods?

Ok, I sold you on your ability to grow without equity investment. But what about using other ways of generating capital to invest? A reasonable question, and something that can be a natural follow on to doing the work to fund your own growth efficiently.

There are plenty of options out there; Start Up Loans, The Growth Guarantee Scheme, Revenue Based Financing, Traditional Bank Loans, and more sector/niche specific Grants than you can shake a stick at. They all have their place, and they are all fantastic ways of getting some cash into your business.

I will offer you now the things I say to anyone when they ask about funding of any type. You need to have a plan for growing your business that has no external funding of any type. Make sure your business is sound, and self-sustaining. Then funding, no matter what type you do go for, can be used as a way to compress the growth in that plan, meaning where you could be self-sustained in 24 months, becomes achievable in 12 (or less). Funding should be an accelerant to your growth plan, not your growth plan itself.

Now let’s take a look at a few examples of different types of funding, and what they mean to your business and its cash flow;

**_Again, just to state, I am NOT a financial adviser, accountant, or funding expert. Please seek professional advice before pursuing and signing any type of funding. Rates, limits and eligibility rules change often. The figures below were correct at the time of publishing (December 2026), so check the latest terms with the provider before applying. Most figures come from official government sources, but some, such as those for revenue-based financing, come from companies that sell these products and have a vested interest in them._**

### Start Up Loans

A government-backed, unsecured personal loan of [£500 to £25,000 at a fixed 7.5% interest rate, repaid over 1 to 5 years, with 12 months of free mentoring](https://www.startuploans.co.uk/). Each founder can apply, up to [£100,000 per business](https://www.startuploans.co.uk/support-and-guidance/accessible-and-translated-resources/en-a-brief-guide-template). You're only eligible if your business is 5 years old or younger.

What it means for cash flow: a fixed monthly repayment from day one. Because it’s a personal loan, you owe it yourself, even if the business fails.

### The Growth Guarantee Scheme

Not a loan itself. It’s a government scheme that gives accredited lenders a [70% guarantee so they can lend up to £2m to smaller businesses](https://www.british-business-bank.co.uk/businesses/grow-your-business/growth-guarantee-scheme) they might otherwise turn down. It covers term loans, overdrafts, asset finance and invoice finance, and since November 2026 it’s open to businesses with [turnover up to £54m](https://www.british-business-bank.co.uk/news-and-events/news/more-firms-become-eligible-british-business-banks-growth-guarantee-scheme).

What it means for cash flow: regular repayments as with any loan. The guarantee protects the lender, not you, so [the business remains 100% liable for the debt](https://www.british-business-bank.co.uk/businesses/grow-your-business/growth-guarantee-scheme), and lenders can still ask for personal guarantees.

### Revenue Based Financing

You get a lump sum upfront and repay it as [a fixed share of your revenue, typically 1% to 15% a month, until you’ve repaid an agreed total, usually 1.2 to 3 times what you borrowed](https://founderpath.com/saas-financing/revenue-based-financing). It’s popular with SaaS businesses that have steady recurring revenue.

What it means for cash flow: repayments rise and fall with your sales, which helps in a quiet month. But [the total you owe is fixed from the start, and paying back faster doesn’t save you money](https://www.binq.co.uk/knowledge/loans/revenue-based-financing-explained/), so it can cost more than a bank loan.

### Traditional Bank Loans

A lump sum or overdraft from a bank, repaid with interest over a set term. Banks usually want to see a trading history and accounts, and [interest rates and fees vary depending on the lender and your proposal](https://www.british-business-bank.co.uk/businesses/grow-your-business/growth-guarantee-scheme).

What it means for cash flow: predictable fixed repayments, usually the cheapest borrowing if you qualify. Security or personal guarantees are common.

### Grants

Free money you don’t repay, but it’s competitive and usually comes with strings attached. Innovate UK, the UK’s main innovation funder, has [closed its general-purpose Smart grants and now funds through themed competitions](https://www.wilson-partners.co.uk/blog/tax/innovate-uk-grant-a-finance-guide-for-cleantech-businesses/). These can cover up to 70% of eligible costs for a small business and are paid in arrears through quarterly claims.

What it means for cash flow: you usually have to spend the money first and claim it back later, and fund the remaining share yourself, so you need cash in the bank to use a grant.

### R&D Tax Relief

If you’re building genuinely new technology, you can claim back part of what you spend. Most companies claim [a 20% credit on qualifying R&D spend under the merged scheme. Loss-making SMEs that spend a large share of their costs on R&D can claim enhanced R&D intensive support instead, with a payable credit of up to 14.5% of the surrendered loss](https://www.gov.uk/guidance/research-and-development-rd-tax-relief-the-merged-scheme-and-enhanced-rd-intensive-support).

What it means for cash flow: money back after you’ve filed your tax return, not upfront. It rewards spending you’ve already made rather than funding new spending.

## When should I raise via investors?

You can raise via investors [when you know exactly what you need](https://www.reyor.co.uk/desk/do-i-need-to-raise-to-hire-more-engineers/), and what you need it for. Go into it from as strong a position as you can, if you need their money to make your plan work, you'll end up with worse terms. Make sure you have looked at and assessed your other methods of funding as well, know how else you can raise the money, this means you don't have to accept terms you are not happy with.

I don't want to seem like I'm anti-investor. There are scenarios where what you want to build is risky, and capital intensive, maybe you're building some kind of defence tech, the software is sorted, but the hardware side, well that requires money you will struggle to ever access another way.

And lastly, make sure you do your own due diligence on the investors, do they work in the sector you are in, are they active in the companies they invest in, can they open doors, and get you access to rooms and people that will accelerate your growth that you'd struggle to get into alone? Investors can be fantastic allies when you have the right ones. This is another reason to make sure you aren't reliant on them for your plans as much as possible, it means you can afford to wait and find the right one for you!

## What do I do now?

1. Find out where your cash is going right now. Do a value stream map, assess where your team spends their time.
2. Unlock as much cash from the business as is possible.
3. Plan your growth and what it looks like without any type of investment.
4. Speak to a professional about your funding options.
5. Grow like the clappers!

If you'd like help with it, that's what I do. In two weeks, find out whether your next stage needs capital, or whether the team you already have can get you there. It's called the Growth Without Dilution Plan: three or four days of my time inside your company, then a written plan showing where your capacity is trapped, what unlocking it takes, and what the alternative raise would cost you in equity, side by side. You keep the plan whatever you decide. [Let's find another way](https://www.reyor.co.uk/another-way/).

## Who this is for

This is for founders and CEOs of companies that have grown on their own revenue, exist to do something rather than only to reach an exit, and are being told the next stage needs capital and more engineers.

It isn't for companies that have already chosen growth at any cost, or for anyone looking for a CTO-for-hire to run sprints.

**[Let's find another way](https://www.reyor.co.uk/another-way/)**
