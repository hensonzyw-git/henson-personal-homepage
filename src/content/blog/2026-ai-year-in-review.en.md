---
key: 2026-ai-year-in-review
lang: en
title: "In January I Worried I Couldn’t Use AI. By December I Worried AI Didn’t Need Me."
date: 2026-12-24
category: AI Collaboration
summary: "I was worried about becoming obsolete in January. In December I still was. I’d spent pretty much the entire year in between trying to do something about it."
related:
  - openalong
  - all-in-personal-agent
  - cloud-dev-workflow-agent-platform
draft: false
draftTranslation: true
---

If someone had told me back in January that by the end of the year I’d have my own server, be deploying services myself, and have built several products I use in my daily life, I’d have been pretty excited.

In all my years as a product manager, it had never occurred to me that I could do all that myself.

I recently asked AI to help me go through this year’s chat logs, project notes, and code repositories so I could write a year-end review.

As we went through them, something struck me.

I was worried about becoming obsolete in January. Here it was December, and I was still worried about the same thing.

And I’d spent pretty much the entire year in between trying to do something about it.

## 1. A month in, I was already pitching a grand vision at work

In January 2026, someone in a group chat told me McDonald’s had launched an open platform for MCP. I replied:

> I really need to learn MCP or I’m going to be out of a job.

I’ve spent years as a product manager working on open platforms. Much of my job is figuring out how other people’s software can use our services. Now there was a new kind of software in the mix, an AI that could do things on your behalf, called an agent. MCP is one way to connect it to those services.

I asked ChatGPT what technology I should use if I ran an e-commerce platform and wanted merchants to be able to use my services from their AI tools of choice.

It gave me what looked like a pretty comprehensive proposal. I had one follow-up question:

> Why didn’t you mention MCP?

It took nine days to go from worrying about losing my job in the group chat to picking holes in ChatGPT’s answer.

Twenty days later, I took a three-page proposal to our head of engineering to pitch my grand vision for AI at the company.

I’d sketched out a conversation. A merchant asks, “Which of my listings are priced too high?” The AI produces a table. The merchant picks a few items and says, “Set these to a reasonable price.”

For the first request, all you have to do is look up some information and show it to the merchant. With the second, real money is on the line. How much is “reasonable”? At what point does the merchant see the numbers and sign off? What do you show them afterward to confirm the change?

I’d been thinking about questions like these for years. As it turned out, my day job had given me plenty to talk about with the engineers.

The merchant agent’s pricing feature made it into internal testing. After two months and change, I called a halt to the part of the project that let AI take action on a merchant’s behalf. The website had a human keeping an eye on things at so many points that we’d have to redesign those steps for an agent. In June the whole project was put on hold until another business need came up.

Back then, when I wanted to build something, I’d sketch it out and take it to engineering. I could hardly ask the engineers at work to build things for me at home, too.

## 2. For a while, I couldn’t see the point of vibe coding

This spring I had a great time putting together little workflows for myself at home.

Take my wardrobe. I’d snap a photo, have AI identify the item, and add it to a spreadsheet according to my rules. Then I’d have it look at the weather, where I was going, and what it had suggested lately, and pick out two or three outfits for the day.

First I had to figure out what actually went through my head when I stood in front of the closet. Some rules were easy to write down. Others only became apparent when the AI got a recommendation wrong. By the end of the year, I’d come up with a rather grand name for the exercise. I called it “distilling myself.”

By then people were already vibe coding. You’d tell AI what kind of software you wanted and let it write the code. I didn’t see why I needed to bother. I could write a prompt, run it once, then add a couple of lines if anything was off. Easy.

I reconciled my accounts that way for seven months straight. The nice thing about reconciling accounts is that I sit down and go through the books every month anyway. If the AI got something wrong, I was right there.

Then I decided I wanted a daily roundup of live shows. Looking up upcoming shows and picking a few I might like didn’t seem all that different from picking an outfit. The tricky word was “daily.”

I wanted to pull out my phone at ten in the morning and see what new shows were worth buying tickets for. If I still had to remember to open my laptop every day and ask AI to check each ticketing site, I was still doing the very thing I’d hoped to get off my plate.

Once I wanted to leave these workflows to their own devices, I realized how little I could rely on the things I’d built with prompts alone. They were toys.

So in May I started my first vibe coding project, [Show Radar](/en/ai/show-radar/).

## 3. What happened when I put my toy on a server

The program the AI wrote ran on my laptop. It pulled listings from several ticketing sites, combined duplicates, and scored the shows against my tastes. I actually wanted to go to a few of the top picks.

I was thrilled. Then I closed the lid. What was going to happen at ten tomorrow morning?

I’d just been complaining that all I could build with prompts were toys. Now I had code, and I still had a toy.

In early June I rented my first cloud server and deployed Show Radar. Looking back, **that was when I first started to think a little like an engineer.**

Say ten o’clock comes and goes and there’s nothing on my phone. A day with no good shows and a day when the program never ran look exactly the same from my end.

A few days after launch, I tapped a button on my phone to fetch the latest listings. The server was still working when the phone timed out. We changed it so the server would immediately reply “Request accepted” and carry on in the background.

The next day I tried again. The reply came back instantly. A month earlier I’d probably have been happy with that. This time I went through the server logs to make sure the listings had actually come in.

Once I could see the daily picks on my phone, I put development on hold. I still wanted to tinker with the way I’d built Show Radar, though.

I’d been carrying messages between the AI that wrote the code and the one that reviewed it. I tried wiring them together with a script. Twice the script told me everything had passed. Once, the coding tool hadn’t even started. The other time, we’d changed the code on the phone, and all 53 tests had run against the server.

I didn’t learn to code in those months. AI did the coding. I did pick up a habit, though.

**Whenever I see “Success,” I check which step actually succeeded.**

Now even the script that was supposed to save me work needed supervision.

## 4. To save myself a little work, I took on a huge project

In July I started building Personal Agent. I wanted it to coordinate the entire development process from the cloud. I’d be out somewhere, send a feature request from my phone, and it would assign the planning, coding, and review, sending things back for changes as needed. It could come get me when there was something I really needed to decide.

In August I even wrote a post called [Why I’m going all-in on a side project: my Personal Agent](/en/blog/all-in-personal-agent/). I meant every word.

I started small, logging expenses from my phone. I’d say what I’d spent, confirm it, and the entry would appear in my Feishu ledger. When I read it back, the amount matched.

Later, while testing, I caught myself doing something. To help the model recognize a particular place as a restaurant, I’d gotten into the habit of slipping the word “dinner” into the expense description.

**I was testing someone who’d learned to accommodate the model. That someone was me.**

With expenses, one extra word did the trick. When I tried automating development, I discovered just how many decisions I’d been making for those two AIs.

When they went back and forth on the same issue for several rounds, I’d stop to see which one had misunderstood the requirement, or whether I’d been unclear in the first place. Left to themselves, how many rounds should they go before stopping? Who decides if they’re still arguing about the same thing? If the coding agent can keep working but the reviewer has hit its usage limit, should they interrupt me?

I often had several chats open at once, each AI working on a different task. Separate windows, same set of files on the main branch. That was when I finally got the hang of Git branches and worktrees. Before opening another chat, I’d stop to think about which changes I could make and test independently, and how I’d merge them back together.

“Come get me when there’s something I really need to decide.” Easy enough to say. Just figuring out what qualified kept me plenty busy.

And there I was, shuttling review comments between windows while building the system that was supposed to take over the shuttling. By September I’d managed a trial run where the cloud service assigned a task to my computer at home. All it had to do was produce a report. I was a long way from requesting a feature on my phone and coming back to something I could try out.

Building that automated development workflow wore me out. Eventually I just couldn’t bring myself to keep working on it.

I’d thought that once the workflow ran smoothly, I could finally focus on the agent I really wanted to build. But the deeper I went into how it should manage a conversation, remember a person, and decide what information to give the model each time, the less interested I became.

There was another thought I didn’t much like admitting to myself. Even if I gave it every spare hour I had, I might never get particularly good at this. Had I lost interest, or did the difficulty scare me off? I still don’t know.

When I wrote that post in August, I’d rolled two questions into one. How badly did I want to use an agent like that? How badly did I want to spend another year building it? I was surprised how far apart the answers were.

I ended up handing the coordination over to tools that already existed. In late October I discovered my wardrobe service only checked the daytime weather, leaving me without a jacket when it got cold at night. By the time I changed that rule, someone else’s agent was already organizing the development and review.

The plan had been to deal only with my own agent. In practice I couldn’t even stick to one for a day.

## 5. Why do I have to reopen settled questions every time I switch agents?

I love trying new things. Back then it felt like a new model popped up every few days. I’d see the benchmark scores and think, “Damn, it’s that good?” I’d want to switch over and try it on whatever I was working on.

That’s how I wound up with a pile of subscriptions. Halfway through a conversation in ChatGPT, I’d already be itching to pick it up in Antigravity.

Getting a new agent up to speed on a project is usually easy enough. My GitHub repository has documentation, progress notes, and a history of every code change. Let it look around and it can generally tell where we left off.

**What tends to get lost is how we arrived at the decision before anyone started work.**

Say I’ve just agreed with one agent on what to do for the next release. I switch agents before we’ve touched the code. We’re looking at the same repository. I’m ready to get started. The new agent wants to weigh the options. If it happens to suggest the very one we just ruled out, I have to explain why all over again.

Sure, we can write those decisions down. But if every time I switch windows I have to remind one agent to write things up and tell the next where to look, how have I ended up playing messenger again after all these months?

I thought of the wardrobe I’d used to “distill myself” in the spring. In October I’d split it off into a standalone service. Whoever picks my outfits looks in the same closet. Could I do the same with my project history and the way I like to work?

I’d always pictured plugging all my tools into my own agent. Then I turned the diagram around.

**Could I package “me” as a third-party service and plug it into any AI agent I wanted to use?**

In November I started building [OpenAlong](/en/blog/openalong/). My preferences, project discussions and decisions, and the services I use all live in one place. I grant access to whichever agent I want to use. Later I published the source code for the self-hosted version.

At the start of the year I’d been figuring out how merchants could get things done in their favorite AI tools. Here I was, building an open platform again. This time I was the user who wanted to switch tools several times a day.

In December I wanted to add a feature to tidy up OpenAlong’s memories. Merge duplicate preferences from different sources, leave conflicting entries for me to sort out when in doubt, and let me undo a bad merge.

That evening I asked Codex to plan and code the feature and picked Antigravity to review it independently. The first review turned up four problems we had to resolve before implementation could start.

Take my wardrobe as an example. Say I give an agent access to my clothing preferences, with one exception. It can’t see what I wear to job interviews. The system merges that entry with another one. A couple of days later I decide the merge was a mistake and undo it.

Under the original design, restoring the preference could lose the restriction that kept it private.

The screen might well have said “Undo successful.” How did clicking Undo also give someone new access to my information?

I looked over the revised plan, confirmed what could be changed this time around, and replied, “Go ahead.”

That same evening the code was done and all 225 tests had passed with simulated data. We hadn’t tried it on real data or released it yet. I’d figured it would take a week just to get that far.

## 6. When AI started doing what I do best

The next day it was that permissions issue, of all things, that made me uneasy.

In January I’d barely understood MCP, yet I’d felt confident enough to ask ChatGPT why it had left it out. After years working on open platforms, I had a pretty good sense of where things could go wrong.

By December, one AI was reminding another to watch out for exactly the sort of thing I knew best. Don’t lose the access restrictions when you undo a change.

The faster AI writes code, the happier I am. I’ve always counted on it for that. But coming up with a plan, spotting flaws, figuring out how to prove something works — those were the skills I’d always counted on to make a living.

I’d only meant to hand off the job of carrying messages back and forth. I hadn’t expected to hand over some of the work I was proudest of along with it.

I took my worries to an AI. In its reply it brought up an experiment I’d run the day before. It even knew how many times I’d tried it and how many times it had worked.

I hadn’t mentioned the experiment at all in this conversation. It said it had just looked through my project records via OpenAlong.

**I was using a product I’d built to talk to AI about whether AI was going to put me out of a job.**

It’s funny. In January I couldn’t have imagined building something like that on my own. Yet with some things, by the time I’ve barely gotten the hang of them, AI can already do them on its own.

I can do more and more by myself, and I’m less and less sure where I’ll be able to add value.

In January I’d told the group chat, “I really need to learn MCP or I’m going to be out of a job.” At least back then I knew what to study the next morning.

Now it’s December. If I had to say that again, I wouldn’t know what to put in the first half of the sentence.

Looking back on this year, every time I learned something I felt I was building up a stock of skills. Learning MCP. Learning how to deploy a service. Learning how to check what AI meant by “success.” I can’t tell which of those skills I’ve banked for the long haul and which will be worth very little in six months.

I feel much the same about OpenAlong. Maybe in a few months one of the big tech companies will toss in the same feature as an afterthought. Maybe one day AI will remember who I am all by itself and have no use for OpenAlong. I don’t know if I’m headed in the right direction by sticking with it.

I’d still like to see someone I’ve never spoken to set up OpenAlong on their own. A few days later they switch agents, say, “Go ahead with the second option we agreed on yesterday,” and the work picks up where they left off.

Will I stop worrying about losing my job then?

I don’t know.

But I’d have an even harder time sitting around doing nothing, waiting to see how it all turns out.

A few days ago, I worked out a roadmap with AI for the next few releases of OpenAlong. I switched computers and couldn’t find it. A product built to let you pick up your work somewhere else had lost track of its own roadmap.

I’ll start by fixing that tomorrow.

Doing something might not help. Do nothing, and all I can do is wait.
