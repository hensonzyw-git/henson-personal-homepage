---
key: openalong
lang: en
title: "I Want to Package “Me” as a Service Any AI Agent Can Use"
date: 2026-12-14
category: AI Collaboration
summary: "I often want to switch agents halfway through a project. I’m building OpenAlong so I can take my preferences, the reasoning behind my decisions, and the tools I already use with me. Here’s what’s worked so far and what still needs my help."
related:
  - cloud-dev-workflow-agent-platform
  - personal-agent-as-my-os
  - agent-memory-knowledge-base
draft: false
draftTranslation: true
---

A while ago, I was paying OpenAI for a subscription and going over to Grok to get it to use that subscription for me.

I was building [my online wardrobe](/en/ai/open-wardrobe/) at the time. I’d moved development from Meta Muse to Grok Bot. One bot coordinated the work, another independently reviewed it, and when it came time to write code, I still had it call Codex on a cloud computer, using the quota I’d paid OpenAI for. I explained why I went to all that trouble in [my last post](/en/blog/cloud-dev-workflow-agent-platform/).

## I’ve switched agents a few more times

Over the past few months, the leading model companies have been taking turns in the spotlight. Just when I’m impressed by what one company’s model can do, along comes something new from another that I’m itching to try.

I’ve signed up for ChatGPT Pro, Google AI Pro, and a paid Grok plan. I also use the DeepSeek and GLM APIs. Once I’ve paid for a subscription, I might as well get some use out of it. So I’ve been going back and forth between ChatGPT, Codex, Antigravity, Grok Build, and Grok Bot to talk things through, design products, and write code. Seeing them all in a list, even I think that’s a bit much.

I used to spend my evenings switching between Claude Code and Codex. One wrote the code, the other reviewed it. Sometimes I switched simply because I’d run out of quota on one. By now I’ve even switched out the agent that assigns the work and keeps tabs on it.

And sometimes I only want one part of a product.

I loved using Muse on my phone while traveling over the National Day holiday. It kept up with email and messages from hosts on Booking.com and reminded me what I still needed to do before arriving. When I got home, I put it in charge of development too. Once a task stalled and we’d spent several rounds of conversation just establishing how far we’d gotten, I was ready to switch again.

I’ll probably open Muse again on my next trip. But when development ground to a halt, what I wanted to know was whether I could move the work somewhere else that very evening.

I went back to a piece I wrote in September, [I Suddenly Realized: Coding Agents May Just Be Suppliers to My Personal Agent](/en/blog/personal-agent-as-my-os/). I sounded awfully sure of myself in one line.

> I can switch agents whenever I need to.

Two paragraphs up, I spotted the condition I’d attached to that claim. Every time an agent finished a stage of work, it had to write up a proper handoff.

**The trouble is, I often want to switch halfway through.**

Each time I switch, there are two kinds of things I have to fill the new agent in on. One is about me. How do I like to work with an agent? What format do I want my files in? What should go without saying by now? The other is about the work at hand. Where did we leave off? What have we tried? How did we arrive at this approach?

## Six months on, is my knowledge base enough?

In late June I wrote [Why I moved my agents’ memory out of the chat window](/en/blog/agent-memory-knowledge-base/). That piece dealt mainly with the first kind.

I’d collected the long-term preferences, working habits, and project background that had built up in Claude and made them available to Codex. My personal knowledge base lives in Obsidian and syncs across several computers. I keep the original material separately and write up what I’ve distilled from it in a wiki, with an index and a log of every update. For the second kind of context, I send the agent to the project’s own Git repository. That’s where the requirements, technical designs, code, tests, and deployment versions live.

I still use that setup. When I later [connected my knowledge base to Muse](/en/blog/meta-muse-personal-workflow-cloud-deploy/), months of work paid off right away. I could have it look up old notes from my phone.

Gradually, though, I noticed that it was sometimes easier to get an agent to help me review a project I’d finished six months ago than to pick up last night’s conversation. On a finished project, the conclusions have made it into the documentation. On one that’s still in progress, a lot of my thinking hasn’t made it onto the page yet.

Take an example from my last post.

I wanted to send Muse a photo of a piece of clothing, check what it had identified, and confirm that I wanted to add it to my wardrobe. I gave Muse permission to add items. I left out editing and deleting.

That was deliberate. The wardrobe service had no way to see which version of the results Muse had shown me or whether I’d tapped Confirm. It had to take Muse’s word for it. If Muse got that wrong, the worst that could happen was an extra item in my wardrobe. I wasn’t ready to let it edit or delete the clothes I’d painstakingly photographed and cataloged one by one on the strength of that same assurance.

Suppose I switch agents today and ask the new one what’s missing from the wardrobe integration. It goes through the APIs and permissions and tells me that adding items already works, so we can tackle editing and deleting next.

It’s got the facts exactly right. And if I casually reply, “Sure, go ahead,” all that earlier deliberation goes out the window.

How can you tell from “deletion is still unavailable” whether I haven’t gotten around to it or deliberately drew a line there?

I happened to write about that decision, so I can still retrace my steps. On a typical evening talking through a product with an agent, I might make any number of calls like that. Who has time to write an essay about each one?

Sometimes I decide halfway through a discussion that an approach will cost too much and change course before we’ve written a first draft. Other times we try something, hit a dead end, and roll back the code. The next agent gets a spotless repository, all set to go down the same road again.

My knowledge base could certainly hold all that history. The snag is that by the time I decide something is worth writing up, I’ve usually reached a fairly settled conclusion. The exchanges that might come in handy later are scattered across a chat in another product on my computer and a few messages I dashed off on my phone two days ago.

I can’t very well finish talking through an idea on my phone, decide whether the conversation might be useful someday, write up a handoff, and commit it to GitHub every time I want to go to bed.

## Could I package “me” as a service?

I drew a diagram in that September post.

I was at the top. Below me was Personal Agent, the assistant I’d built myself. Below that came Codex, Claude Code, and the various models. I imagined going to my assistant first with anything I needed. It knew me, knew what tools I had available, and could decide who to call in to do the work.

I still like that idea. I’ve just found myself increasingly inclined to open other people’s products directly over the past few months.

Say I’m a dozen exchanges into a product discussion in ChatGPT and need to look something up in my notes. Do I leave, go back to my own app, and explain the problem all over again? Or do I try to recreate everything I enjoy about ChatGPT in my own app just so I can stay there for the discussion?

I’d like to try flipping that September diagram around.

**Could I package “me” as a third-party service and connect it to every AI agent I want to use?**

Whichever agent I open is where I start. It can work with me the way I like, find out what we’ve already tried on this project and what we’ve decided, look up material in my knowledge base, and use the services I’ve already connected to get things done. If I change my mind here and go back to another agent a few days later, that agent has a chance to find out why.

There are even things I’d prefer the agents to keep to themselves. When I deliberately ask a different model for an independent review, I don’t want it to see the first model’s conclusions up front. I want it to know what I was trying to solve and what constraints I was working under, then read the code for itself and catch what the first model missed.

**I want a second opinion without having to explain the whole thing a second time.**

## I took a detour first

In hindsight, it sounds as if I could have followed that September diagram straight to the product I’m building today. In practice I took a detour.

After my last post in late October, I wanted to start with what I know best, open platforms, and figure out how to connect the agents people use with the developers providing services. In early November, I ran a first local experiment with my wardrobe. I listed the capabilities I could make available to others, let developers request access, and left approval to me.

On November 30, I left myself a note in my knowledge base about building an app store for agents. GitHub is full of MCP services and skills. MCP is a protocol that lets agents connect to external tools and data. A skill is essentially a set of instructions for an agent. Could I browse a catalog, pick something, tell it which agent I used, and have it install the tool in the right place and handle updates later? Going a step further, could the marketplace itself be a tool I connect to my agent so it can do the searching for me?

As soon as I tried this with my own setup, I ran into a slightly embarrassing problem.

I didn’t need help finding the services I used most. I knew where my ledger was. I knew who’d built the wardrobe. I’d even written the rules for organizing my knowledge base. Yet every time I wanted to try another agent, I still had to work out where to add a connector, which types of connections it supported, and whether I could reuse my old configuration. After all that, the agent knew where to look things up. We still had to talk through why we wanted that information today.

I still want to build the marketplace. When I set priorities for the first version in December, though, two questions I hadn’t planned to tackle in a marketplace moved to the front of the line. When I switch agents, how will the new one know who I am? How will it pick up the work I have in progress?

## That’s how I got to OpenAlong

The new product I’ve been building is **OpenAlong**, a personal open platform.

In the style of that September diagram, here’s the arrangement I’d like to try now.

```text
Me
↓
The agent I want to use this time
↓  With the permissions I grant it
OpenAlong
├── Personal memory
│   My habits and how they change
├── Project history
│   Where we left off and why
└── My services
    Tools the agent uses as needed
    ├── My knowledge base
    ├── My wardrobe
    └── My ledger
```

The platform provides the first two itself, through OpenAlong Memory and OpenAlong Projects. They correspond to the two kinds of context I mentioned earlier.

### Personal memory goes beyond a one-time move

When people think about memory and switching agents, the first thing that comes to mind is often migration. Export what ChatGPT remembers and bring it into the next product. That’s useful. I’ve done it myself. But once you’ve moved, the migration is over.

I use four or five agents side by side over the long haul. If I correct a preference in ChatGPT today, Muse should know about it when I go back next month. For that to happen, the agents need to keep using and updating the same set of memories. When one makes a change, the others should see the new version the next time they read it.

OpenAlong Memory handles those two jobs separately. Migration gets my existing memories in the door. Sharing is what happens day to day. Each agent I authorize can read the memories I share and, with the appropriate permission, update them.

The more agents share, the more judgment it takes. I generally want agents to deliver documents in Markdown, whatever the project. But if I say, “Just give me a PDF this time,” I mean this time. If an agent records that as “I’ve switched to preferring PDFs,” every agent sharing that memory will get it wrong too.

Personal memory has to distinguish a lasting preference from a request that applies to this one task.

### Project history captures decisions the repository can’t explain

A project calls for a different kind of record. I wrote a rule for agents working on a project. Whenever they reach a judgment worth preserving, I want them to write it back to the project as they go. How do they know what’s worth keeping? I left them this question in the product spec.

> If the next person taking over had only the existing project records, what would they miss?

On December 6, I managed to supply an example while working on this very feature. I approved the product requirements and technical design for project history. I also made a point of saying that for this round I wanted the decision recorded and the documents pushed, and to hold off on writing code. I have a dedicated development workflow, and that’s where I wanted to start implementation.

If the next agent opens the project and sees only “Product and technical plans approved,” take a guess at what an eager coding agent is going to do next.

### My services can stand on their own or connect through OpenAlong

I changed my mind again about the last three items in the diagram.

In early December, I had my knowledge base, wardrobe, and ledger lined up as the first services to list on the platform. I later dropped that requirement.

Suppose someone signs up for OpenAlong tomorrow. They have their own notes app, never track expenses, and have no interest in photographing every piece of clothing they own. Would the platform still be useful to them?

And if I get tired of maintaining OpenAlong one day, can I keep using the wardrobe I put so much work into?

I want to be able to say yes to both.

So I made them three independent MCP services. Each can connect directly to an agent that supports MCP. I can also connect them to OpenAlong and keep them private. My ledger stays in Feishu. My clothes stay in the wardrobe.

From the agent’s side, OpenAlong is itself an MCP service. All the agents connect to the same address. I’ll call that the single endpoint. An agent can ask what tools it has access to, choose what it needs for the task, then call those tools through OpenAlong. Other developers who want to connect their own services in the future can take the same route.

### Why add another layer?

You might be wondering why I’d connect to OpenAlong at all when the services already speak MCP and agents can connect directly.

I intend to keep direct connections. For my three services and for third-party MCP services alike, I want people to have both options. Connect the service directly to an agent, or connect it to OpenAlong and let the agent use it through the platform. The user gets to choose.

The difference is how much work each additional agent creates.

As I’ll get to shortly, I connected my knowledge base, wardrobe, and ledger to Codex, Antigravity, and Grok Build. Going direct meant configuring, signing in, and granting access separately for every agent and service pair. Three times three makes nine connections. Add a new agent and I have to connect all three services to it again. The more services I use and the more often I switch agents, the more of a chore it becomes.

With OpenAlong, I connect each service once on the platform side. Whichever agent I use next, it only needs that one OpenAlong address to access the services I’ve already connected, along with my memories and project history.

**Whatever new agent comes along, I want this to be the only connection I have to set up.**

### Two separate grants of access

Reusing a connection doesn’t mean copying permissions. Take my ledger. First I let OpenAlong look up my expenses in the ledger. Then I decide which of my agents can use that capability through OpenAlong. The next time I switch to a compatible agent, I want to connect it to OpenAlong, choose the permissions I’m comfortable granting it, and start using the services I’ve already set up.

Those are two separate decisions. Giving OpenAlong access to my ledger doesn’t let every agent on the platform see my finances. And even an agent I let look up expenses can’t go ahead and record one for me.

Eventually I’d like finer control. Take that second opinion I wanted. Ideally, the agent doing an independent review could see what the project is trying to solve and the constraints it has to work within, while the previous model’s conclusions stay out of view. Permissions aren’t that fine-grained yet. It’s something I want to work on.

When I worked on open platforms, I used to start by asking what capabilities I had and which developers I wanted to make them available to. This time I’m on the other side of the table. Several agents are ready to do things for me, and I already have a pile of services. I need somewhere to manage what I’m willing to entrust to whom.

## I’ve started using it myself

I ran an early version of OpenAlong on my own server, just for me.

### Two agents found the same decision

On December 13, I started with a simple experiment. I asked Muse and ChatGPT separately to look up the agreed order of development for OpenAlong itself, then find the same technical note in my knowledge base. They found the same decision and read the same version of the note.

Then I left ChatGPT signed in and revoked its access to memories, projects, and the knowledge base on the platform. The next time ChatGPT looked, it couldn’t find them. Muse could still use all three.

### If I change a habit in Muse, will ChatGPT know?

In the early hours of December 14, I went back and forth between ChatGPT and Muse making lantern riddle cards.

Before that, I’d picked three preferences I actually used in ChatGPT and manually brought them into OpenAlong. At first, I granted read access only to Muse. I started a new chat there and asked it to draft a feedback template the way I usually do it. It looked up a preference I’d brought over about how I conduct reviews, and the template followed my usual method of evaluating things.

I also exported the three preferences to a file I could read myself and imported it into an empty database. All three were there. None of the access rights I’d given various agents came along for the ride. That’s just how I want it. I can take my memories with me and decide afresh who gets to use them in the new place.

Next I wanted to try something. **If I changed a habit in Muse, would ChatGPT know?**

To rule out the possibility that it already knew what I liked, I made up a set of rules for lantern riddle cards that I’d never have any use for in daily life.

In ChatGPT, I settled on a moon for the card and a riddle four Chinese characters long. I opened a new chat in Muse, and it followed the rules. Then I changed them in Muse. From now on, use a butterfly, make the riddle six characters long, and keep the second line fixed.

Back to ChatGPT. New chat.

A moon again. Four characters.

I checked the server logs. Muse had saved the change. ChatGPT hadn’t even looked it up this time.

I added a note to my ChatGPT custom instructions about when to check shared memory. The next time I tried, it knew to look, then promptly told me the connection had expired. I signed in again, granted access, and started another chat. Finally, the butterfly and the six characters were back. I had ChatGPT change the second line, went back to Muse, and it picked up the new version too.

I still don’t know why ChatGPT skipped that first lookup. But those few cards made me realize something. When I used to work on memory, I’d check whether an item had been saved, whether I could retrieve it, and which version came back after an update. Now I have one more question to ask.

**When all I say is “the usual, please,” will it think to look up what “the usual” means?**

In my own Personal Agent, I could decide what to check before each turn of the conversation. As a third-party service, all I can do is explain what the tools do and when to use them. To find out what a user has to say for an agent to think of calling my service, I have to try it one product at a time.

### The coding agents are connected too

Beyond the chat assistants, I wanted to see if I could also connect the agents I use to write code.

I put the single endpoint on a server overseas to make it easier to connect to services abroad later. My knowledge base, wardrobe, and ledger stayed in China. I ran three tasks with Codex, Antigravity, and Grok Build. Search for a note, look up an item of clothing, and find out how much I spent on a given day. I ran each set directly against the three services, then again through OpenAlong. Both routes returned results.

To be precise, this test covered the connections themselves. All three clients could connect using their actual configurations, list the tools, and get results from calls. I also ran the full set through Codex’s native interface. In none of the three cases did a model decide on its own to call the tools in a chat. That’s what I’ll be watching for in day-to-day use.

It all looked pretty smooth. In daily use, signing in alone would drive me up the wall. The access credentials I used this time expire after ten minutes. The tools are still right there in the client, but by the time I go to use them again, I have to sign back in. I’m working on that now.

### This very article

I used some of what I’d built to write this article, too.

I gave an agent a seven-point outline. We talked it through, then I asked it to look at the project, my knowledge base, and past posts on my site. Through OpenAlong, it found my December decision to start with shared memory and dug up the late-November note in my knowledge base about building an app store.

It found a note from two weeks ago. But what about the seven points we’d just finished discussing?

When I said, “Okay, let’s go with this storyline,” it knew which one I meant because we were still in the same conversation.

What if I close my laptop, open another agent on my phone tomorrow, and just say, “Finish the article along the lines we discussed yesterday”? Can it find those seven points, work out what we discussed, which suggestions I took and what’s still up in the air, and pick up where I left off?

That’s the project handoff I want. I haven’t yet made it all the way through one like that on a real project across devices.

## If you’d like to try it someday

I’m going to keep using OpenAlong heavily myself. The next time an agent tempts me into buying another subscription, I’ll have a perfect excuse to try it out. How much do I have to set up again? How much do I have to repeat? After a few days, do I still want to work there?

My last few small projects were for my own use. This time I want to build OpenAlong into a product other people can use. Once it’s working well for me, I’ll open registration.

I’d like to offer two options. If you’d rather leave the upkeep to me, I plan to offer a free service and paid subscriptions on the version I host. If you’d prefer to keep your data and runtime environment in your own hands, I plan to open-source the core so you can host it yourself. I’m still working out which parts to open up and how to price the service. For now, I’m the only one using it.

If you’re a developer with a service you’d like more agents to be able to use, I want OpenAlong to be a place you can connect it. I’m still working on that app store I had in mind in late November, too. It should help people discover services, figure out which agents support them, and manage them after installation.

Earlier I was worried about what would happen to my wardrobe if I shut down OpenAlong one day. Now it’s my turn to answer that question for someone else.

Suppose someone has used OpenAlong for two years, built up a whole collection of preferences, gotten halfway through several projects, and connected the services they use. What happens if one day they decide they’re done with my service?

I’d like them to be able to export the memories and project records they want to keep, run them somewhere else, authorize their services again, and get back to work as usual the next morning.

After all this tinkering, I’m only just starting to learn how to switch away from an agent whenever I like.

**I owe people the same freedom to switch away from me.**
