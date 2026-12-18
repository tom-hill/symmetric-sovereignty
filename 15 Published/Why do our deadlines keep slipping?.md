---
type: publication
kind: practice
status: published
created: 2026-12-02
question: Why do our deadlines keep slipping?
description: Why is it, that no matter what you try, your developers' estimates are wrong, deadlines slip, and features ship late? I break it down and show you how I fix it.
image:
image_alt:
image_caption:
destination: reyor.co.uk
drafted-by: Tom
from: "~/Documents/AI Workspaces/Reyor Estate/02_briefs/desk/2026-12-02_when-will-it-actually-be-ready.md"
tags:
  - published
---
# Why do our deadlines keep slipping?

It's probably the most common complaint for any founder or CEO. No matter how long the developers spend planning (or don't), no matter how flexible you try to be, nothing ever seems to ship when they say it will … and unfortunately it never seems to be delivered earlier, it's always late.

The answer is fairly simple, they're guessing. That's what an estimate is. And humans are notoriously bad at it. In general, work typically takes [1.4x longer](https://arxiv.org/html/2103.16574v1) ([depending on the study](https://psychology.com/biases/planning-fallacy)) than people predict.

On top of that, [over 50% of people](https://web.mit.edu/curhan/www/docs/Articles/biases/67_J_Personality_and_Social_Psychology_366,_1994.pdf) even overrun their own “everything went wrong” scenario. Experts … which we can safely assume your developers are … are no better. Their 90% confidence ranges are [right at best around 50% of the time](https://rady.ucsd.edu/_files/faculty-research/mckenzie/McKenzieetal2008OBHDP.pdf).

So shock horror, software is no exception. Around [70% of projects overrun](https://store.computer.org/csdl/proceedings-article/isese/2003/20020223/12OmNAtK4qM). The average overrun has hovered around [1.3x](https://ieeexplore.ieee.org/document/6774376/) [for decades](https://w.n14n.dev/software-estimation/), and about [one in six projects blows its budget by 3x and overruns by 70%](https://arxiv.org/pdf/1304.0265).

## How can I give my customers dates if the estimates are wrong?

I've been through this exact problem. I joined a company and worked with teams that had come together through mergers. So not only did they have the same generic problems with the accuracy of estimating. They couldn't agree on how to guess either. We delivered things on time only around 50% of the time, and we had [a key $300K account that was signalling it was going to churn](https://www.reyor.co.uk/work/) … because they'd been promised things, and we still hadn't delivered, and it had happened more than once.

So i sat down and spent time thinking about how we could solve this problem. How do other fields turn messy data into a degree of confidence in a behaviour. And i discovered the [Hill Equation](https://en.wikipedia.org/wiki/Hill_equation_(biochemistry)) (no relation to me). It's a model from biology with an S-shaped curve meaning there is little change at the bottom, fast change in the middle, and steady at the top. There's a single setting to control how sharply that curve responds.

So how does that help delivery i hear you ask (see you type?) … I feed it past delivery data, the gap in days between predicted and actual dates, with a strictness setting for how harshly to punish a slippage. It then returns a reliability score for the team, for example 80%.

From here the forecast is simple. If we averaged 10 items every 2 weeks and the next project is 20 items, the raw answer says it will take 4 weeks. But at an 80% reliability, 20 items behave more like 25 items (20 ÷ 0.8), so we plan it for 5 weeks. Nobody had to estimate anything. The numbers come from how we have actually delivered.

Does it work though?

Yes it does. That story i told above, we turned things around, got delivery reliability up to over 90% through a variety of techniques, managed to deliver several critical changes to the customer (this time on time, some ahead of schedule) and ultimately prevented that $300K of churn.

## How do we ship more reliably?

Now you know how reliable (or not) you are. But what can you do to actually improve it? There are many approaches, i've written in some depth in [how to scale engineering without funding](https://www.reyor.co.uk/desk/how-do-i-scale-engineering-without-funding/)
about techniques for [seeing where the delays are](https://www.reyor.co.uk/desk/how-do-i-grow-without-investors/). So let's focus on some of the data we need to use in the above model.

The most critical one, that has the biggest impact on all of this. The number of work items we deliver. The fewer pieces of work, the higher the variance, the lower the reliability.

Now … that doesn't mean the answer is throwing more work at the team, that's unlikely to help. The answer is to break down the work. It's almost certain that the one piece of work, is actually made up of multiple smaller pieces of work. So break it down. Each piece of work should represent one change, that solves one small problem for the customer, that might only be a small part of a full feature.

## Won't AI fix this problem for us?

Yes, and no. [AI will make the act of authoring code faster](https://www.reyor.co.uk/desk/how-do-i-scale-engineering-without-funding/). Which might allow you to get through work items faster, which might also make reliability a little better. However, it won't resolve the problem around delivery commitments. AI will give you a timeframe if you ask it, but it will be complete nonsense. And if you ask your developers, they'll still be guessing around how long it will take them … only now they're also guessing about how well AI will perform on the task, how much correction it will take, and how long that will take them. So the problem still remains. Not only does it remain, but actually i'd argue AI made it even more important. When you can produce output faster, [deciding what to build, and being deliberate with it](https://www.reyor.co.uk/desk/do-i-need-a-cto-or-a-cpo/) is now the most important thing otherwise you will be doing work that has little to no RoI.

## What does the return on investment of AI have to do with it?

This is the hidden benefit to using this forecasting model instead of guess work. When you use actual delivery data, and a reliability model, along with AI to break down the work (helping with the small work items mentioned above) then you can start to use this information to prioritise what you build. I'm making an assumption that you have always tried to [link the work you intend to do back to business outcomes](https://www.reyor.co.uk/desk/do-i-need-to-raise-to-hire-more-engineers/) (uplifts in NRR \[[net revenue retention](https://stripe.com/resources/more/net-revenue-retention)\], new business etc.) and you used to use this to prioritise along with the guess around how long it would take (or how much effort if you pretended not to use dates).

Now you have a complete picture … how reliably you deliver, how much throughput you have (and how AI changed it), how long things will take to deliver (grounded in real work), and the estimated impact to the business. End result, now you can make deliberate informed choices on how to spend the time you saved from AI augmented delivery, and ensure the work you choose to do is the best trade off of time and return.

## So how do I get my developers shipping more reliably?

The long and short of it, is that you move away from guess work, into a forecasting model based on data, not your gut. You break work down into small discrete chunks of value. You use a reliability measure to pin down your dates. You use AI intelligently to speed up part of the flow (the code authoring part). You spend the time saved through AI on deliberate research and planning to improve your understanding of business impact. Then you work against your plan, allow time and averages to improve your reliability further, and reap the rewards.

## What do I do now?

1. First off, you need to go and gather your data on past delivery. When did work start on a project, when was it supposed to end, when did it actually end?
2. Then go and model that using the Hill Equation, swapping the Ligand Concentration for your date difference, and the Hill coefficient for how strict you want your curve to be. Be careful to make sure you don't invert the curve: the later something is delivered, the lower its reliability should be.
3. Take your reliability scores, and average them to get your indicative reliability score.
4. Take the same date period for the projects you selected, and create your average number of work items over a given period. (I find 2 weeks work, but you can do days, weeks, months, whatever you like, just consider how granular you want your predictions to be.)
5. Break down the projects you want to forecast delivery for into the number of work items.
6. Take the average from 4, and take the number of items from 5, and divide by the reliability score from 3 as a decimal (e.g. 10 in 2 weeks, 20 items, 90% = (20/10)*2/0.9 = 4.4 weeks)

If you'd like help with this, including access to the exact formulas and tools I use for the forecasting, that's what I do. In two weeks, find out whether your next stage needs capital, or whether the team you already have can get you there. It's called the Growth Without Dilution Plan: three or four days of my time inside your company, looking at where work waits and why, then a written plan showing where your capacity is trapped and what unlocking it takes. You keep it whatever you decide.

**[Let's find another way](https://www.reyor.co.uk/another-way/)**

## Who this is for

Founders and CEOs of software companies up to £20m in revenue that have grown on their own money, exist to do something rather than only to reach an exit, and feel their team should be shipping more reliably than it is.

It isn't for companies that have already chosen capital and hypergrowth, or for anyone looking for someone to push their team harder.

**[Let's find another way](https://www.reyor.co.uk/another-way/)**
