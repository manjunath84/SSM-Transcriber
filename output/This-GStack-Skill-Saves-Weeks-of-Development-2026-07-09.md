---
title: This GStack Skill Saves Weeks of Development
source_uri: https://youtu.be/6kM27uGP4n4
source_kind: youtube_captions
duration_seconds: 1847.3
language: en
provider: youtube-captions
model: null
caption_type: auto
diarized: false
speakers: null
assemblyai_job_id: null
created: "2026-07-09"
---

# This GStack Skill Saves Weeks of Development

> Transcribed from `https://youtu.be/6kM27uGP4n4` · 30.8 min · en · youtube-captions (auto).

## Transcript

[00:00] Why Combinator CEO, Gary Tan's Clawcode

[00:02] Toolkit, G-Stack, has many specialized

[00:04] workflows. But, the one most people are

[00:05] sleeping on is the planning workflow. It

[00:08] challenged my assumptions, narrowed down

[00:09] what really matters, researched the

[00:11] competitive landscape, and have five

[00:13] [clears throat] different AI agents here

[00:14] reviewing my spec from CEO, design,

[00:17] engineering, QA, and devil's advocate

[00:20] perspective all before writing a single

[00:22] line of code. So, in this video, I'm

[00:24] going to show you my entire planning

[00:25] pipeline on building a feature on a real

[00:28] SaaS project with paying customers. So,

[00:30] with that being said, if that sounds

[00:31] interesting, let's get into this. Now,

[00:33] before we continue, I recently launched

[00:35] our school community where I help you to

[00:36] master AI agents, automations, and so

[00:39] much more. And that's all coming from

[00:40] someone who used to work as a senior AI

[00:42] software engineer at companies like

[00:44] Amazon and Microsoft. And in this

[00:46] community, you're going to get over 100

[00:48] plus video materials like templates and

[00:50] workflows that I personally built and

[00:52] sold over 100 plus times. On top of

[00:54] that, you're also going to get access to

[00:56] our weekly live calls. And just give you

[00:57] an idea, this week we're actually

[00:59] running a Clawcode masterclass where

[01:01] we're going to dive into how to improve

[01:02] Clawcode's accuracy, and we're going to

[01:04] use it to build the applications. Plus,

[01:06] you're also going to get full community

[01:07] support where you're going to get a

[01:08] chance to ask questions and get direct

[01:10] answers back. So, if you're ready to

[01:11] level up, make sure you jump right in,

[01:13] and I'll see you in the community. All

[01:15] right, so to get started, first we're

[01:16] going to install this onto our local

[01:17] machine. So, to do so, right here you

[01:19] can see this is the exact step we're

[01:20] going to follow to basically just copy

[01:21] this, open your Clawcode, and just paste

[01:24] it and have it to install this

[01:25] completely onto our projects. Or the

[01:27] other way you can do this is you're

[01:28] simply just going to copy that

[01:29] repository, paste it, and tell Claw to

[01:31] follow the repository and try to install

[01:33] this and set this up. So, once you have

[01:35] this all set up, the next thing we're

[01:36] going to take a look at is how we can be

[01:38] able to use it into our existing

[01:39] project. So, right here you can see this

[01:41] is my existing project called

[01:42] bookzero.ai. And right now, if I were to

[01:44] log into the application, here is what

[01:46] it looks like. So, I wanted to build a

[01:48] feature on this existing brand new

[01:50] project basically by adding a AI chat

[01:52] agent here to query the expense based on

[01:54] the project data. For example, how much

[01:56] did I spend on gas in quarter one? Or

[01:59] show me the top five this month. Or find

[02:02] all the receipts over $100, right? So,

[02:04] these are all some queries that we can

[02:06] be able to pass this chat agent here

[02:07] that can convert into a SQL query that

[02:10] can query the data in our database. Now,

[02:12] obviously this feature is not really

[02:13] 100% defined. I think that the

[02:15] requirement here still needs to be

[02:16] refunded more with different

[02:18] personalities, and that's where the

[02:19] G-Stack comes in, which can help us to

[02:21] refine, govern this plan, making sure

[02:24] that the plan here is fully ready before

[02:26] we pass it to execution. So, in this

[02:28] case, I'm just going to copy this link

[02:29] for Jira ticket, and I already have my

[02:31] Jira MCP set up on my local machine. So,

[02:33] in this case, I'm just going to head

[02:34] over to Clawcode really quick, and I

[02:35] basically mentioned that, "Hey, I

[02:36] already have this installed. And let's

[02:38] see if I want to bring this feature onto

[02:40] this project, what are some skills that

[02:42] I can use to build this project using

[02:44] G-Stack?" And right here you can see it

[02:45] uses G-Stack skill to give me a workflow

[02:48] on exactly how we're going to build this

[02:49] feature onto it. Now, obviously we're

[02:51] not going to use it to build the

[02:52] building pipeline because it doesn't

[02:54] really have the test driven elements

[02:56] like what Superpower does. So, I'm going

[02:57] to use it to do the planning pipeline

[02:59] because I think this is what G-Stack

[03:01] really shines. So, in this case, I'm

[03:03] going to open a brand new terminal

[03:04] session and start a Clawcode. I'm just

[03:06] going to copy this diagram right here,

[03:08] pass it to a new Clawcode session, and

[03:10] basically this is what I'm going to say.

[03:11] "I want you to follow this entire

[03:12] planning pipeline and try to do this for

[03:15] this entire ticket. Can you help me to

[03:17] do this, please?"

[03:18] So, I'm going to paste this as in my

[03:20] prompt and switch it over to planning

[03:21] mode. And right away you can see that it

[03:23] start to gather the context on exactly

[03:25] what this ticket is and how we can be

[03:27] able to build this. So, first it's going

[03:28] to launch different sub agents here, try

[03:30] to understand the AI chat codebase,

[03:32] right? Also data models and services

[03:34] that we have. Then it's going to ask me

[03:35] some serious questions to configure our

[03:37] G-Stack framework. Like, can we be able

[03:38] to copy other projects' coding patterns?

[03:40] Or what is the goal right now? Is it a

[03:42] startup? Is it a hackathon project?

[03:44] We're having fun. And for this project

[03:46] right now, is it in the ideation phase?

[03:49] Is it in the paying customer phase? Or

[03:51] doesn't have any paying customers right

[03:52] now, right? And then now, once we have

[03:54] this all set, so the changes everything,

[03:56] you have real signal to work from since

[03:58] you already have the revenue. So, the

[04:00] question that matters are about the

[04:03] wedge, the observation, the future fit,

[04:05] and let me start. So, the backlog spec

[04:07] describe three phases: basic queries, uh

[04:10] comparison trends, and proactive

[04:11] insights. That's a lot of surface area.

[04:14] What is the smallest possible version of

[04:15] this AI chat that a paying customer will

[04:18] actually be using this week, not after

[04:20] you build all three phases. So, for

[04:22] example, maybe the spending summaries or

[04:24] the receipt finder, the tax prep helper,

[04:27] right? So, all these kind of things. So,

[04:28] in this case, this is what I'm going to

[04:29] say. So, based on the research that we

[04:31] have done, the customers are looking to

[04:33] add the spending summaries in our AI

[04:35] chat a lot often, right? So, they want

[04:37] to see the spending predictions, the

[04:40] patterns they see for the spendings.

[04:42] They want to learn from this using our

[04:44] AI chats. And most importantly, we want

[04:46] to have data visualizations to display

[04:48] charts, tables, or all kinds of data

[04:51] visualizations for the queries they're

[04:52] querying for. And most importantly, they

[04:54] should be able to have the ability to

[04:55] save the conversation and also save the

[04:58] stats or the visualization. And maybe

[05:00] add that into our data the dashboard,

[05:03] and they can be able to review that in

[05:05] the later times. Most importantly, we

[05:07] need to have it to integrate it into our

[05:08] credit system so that they can be able

[05:10] to see the credit goes down when they

[05:12] have a conversation, right? So, how much

[05:14] we should charge for credit for per

[05:15] conversation or per chat, we need to

[05:18] define that as well. So, there's a lot

[05:19] of things in place, and I want you to

[05:21] package all together into this plan

[05:22] here. And basically you can see that's

[05:24] my prompt. Now, this is uh there's a lot

[05:25] of things in the prompts. You can see it

[05:27] says, "I respect the ambition. I need to

[05:29] push back. You describe five features

[05:31] like spend analysis, chart

[05:32] visualizations, save queries, dashboard

[05:35] customizations, and credit based

[05:36] monetizations. This is not a wedge, it's

[05:38] actually a platform. So, we need to push

[05:40] back a bit more, and we need to try to

[05:41] understand exactly what kind of users

[05:43] use right now this week after we have

[05:46] the MVP done. So, here you can see pick

[05:48] one things that generate the word of

[05:49] mouth. Everything else can come in phase

[05:51] two. So, how much did I spend on this

[05:54] category this quarter, right? What are

[05:56] my top expense for this month? Or show

[05:59] me the unusual spending this month or

[06:00] something like that, right? So, you can

[06:02] see that it start to breaking this large

[06:04] prompts or large demand or large request

[06:07] into a step-by-step process that we can

[06:09] build the first MVP first, then we're

[06:11] going to, you know, push back and adding

[06:13] those additional functionalities into

[06:15] phase two if we have time, right? So,

[06:17] you can see these are the things that we

[06:19] have. So, in this case, I'm just going

[06:20] to say, "Hey, all of them looks good,

[06:23] right? So, show me the unusual spendings

[06:25] or

[06:26] basically try to learn more and more

[06:27] about the spending that they made."

[06:29] That's good. And I think this is

[06:30] probably the feature we need to add,

[06:31] right? So, all those queries should be

[06:33] in place. Yes, we can, you know, forget

[06:35] about the charts, but we definitely need

[06:37] to add the tables, right? We would have

[06:39] user here to to visualize things much

[06:41] more easier rather than just bunch of

[06:43] text. And furthermore, we also

[06:45] definitely need to support those queries

[06:46] to be able to fetch in our database and

[06:48] be able to have user here to understand

[06:50] their spending patterns.

[06:51] So, that's basically my prompt, and I'm

[06:53] just going to say yes, and let's have it

[06:55] to basically plan this a bit more and

[06:57] dive deep into how we're going to

[06:59] achieve this. Then it's asking me

[07:00] another PM kind of questions like, "Have

[07:02] you sat down and watched how they use

[07:04] this platform without helping them? Did

[07:06] they struggle somewhere that you thought

[07:08] was obvious? Or did you ignore a feature

[07:10] you might you might thought was

[07:12] important?" So, this is kind of like a

[07:14] PM question. And of course, you cannot

[07:16] have this without like data or like user

[07:18] tracking and all that kind of things.

[07:19] So, I actually made a video on the Claw

[07:21] skills for marketings. In the video, I

[07:23] demonstrate how you can be able to set

[07:24] up the entire tracking system like the

[07:26] usage, you know, have user fully

[07:28] onboarded. Like what have you done after

[07:30] they onboarded? The entire user tracking

[07:32] here, I actually had made a video on

[07:33] this. So, if you want to learn more and

[07:35] more about how you can be able to set up

[07:36] the tracking, make sure you check out

[07:37] that video right there. And I do have

[07:39] real usage for this specific surprise

[07:41] that I want to share. Yeah, so I want to

[07:42] say yes to this. And here you can see it

[07:44] says, "You have watched user, that's

[07:45] good. Most founder at your stage here

[07:48] doesn't have that. So, what surprised

[07:49] you and what did users do with bookzero

[07:52] that didn't you expect?" And this

[07:53] matters because AI chat features come

[07:55] from things user are already trying to

[07:57] do. And just making it instant instead

[07:59] of the manual process. So, one of the

[08:01] options that it gave me is they export

[08:02] data to understand patterns. And that is

[08:04] actually something that I found too. Not

[08:07] just from the AI, but actually I found

[08:08] it as well that users actually turning

[08:10] to CSV here to analyze data rather than

[08:12] just doing it in our platform because in

[08:14] our dashboard there's only five charts,

[08:15] and that's a static for all users. Then

[08:17] we also have some other options like

[08:18] they ask questions that I haven't

[08:20] anticipated, or they struggle with the

[08:22] filters search from the UI. So, all

[08:24] three options are pretty valid. So, I'm

[08:25] just going to say based on these things

[08:27] that we have here, first two is probably

[08:29] the most surprising thing that

[08:30] [clears throat] I want to resolve using

[08:31] this feature. And that's basically what

[08:33] I wanted to add, and I'm just going to

[08:35] say yes. So, in this case, I'm just

[08:37] going to enter this and let Claw here to

[08:38] figure this out. Okay, so eventually

[08:40] here you can see this is what it

[08:40] responds. So, this is a real signal.

[08:42] Users are exporting CSV to answer the

[08:44] questions that our platform should have

[08:46] this natively. So, this is the way the

[08:47] future fit look like. So, it actually

[08:49] look through the past this and look

[08:51] through the future here to see if it's

[08:53] actually meaningful in three years. So,

[08:55] if AI gets cheaper, everyone has their

[08:56] own tools, and the bookkeeping tools

[08:58] here multiplies, does this feature in

[09:00] our AI chat become more essential or

[09:03] less? And honestly, I think this is kind

[09:04] of like a bonus feature from this

[09:06] framework to help you to look to the

[09:07] future to see if this feature is not

[09:09] replicable or is unique compared to

[09:11] other competitors. So, let's say every

[09:13] competitor now eventually add this

[09:15] feature like ask AI about your expense,

[09:17] what's your thesis about why your

[09:20] platform your your versions win, right?

[09:22] Is it because of data that you have? Or

[09:24] is it because of domain knowledge? Or it

[09:26] could be something else, right? Like if

[09:28] you were to add this feature and other

[09:29] people are adding this feature, you

[09:31] know, what are some uniqueness? What are

[09:32] some selling points? What makes our

[09:34] platform our feature here from this

[09:35] platform different compared to others,

[09:37] right? So, you can see it gives me some

[09:39] list of options here. So, in this case,

[09:41] I'm going to take some time and try to

[09:42] answer this question, and we're just

[09:43] going to proceed forward. Okay, so after

[09:45] we have that answer submitted, here you

[09:47] can see it basically is going to start

[09:48] to do some research and basically try to

[09:50] figure out what's the landscape for this

[09:51] feature that we're trying to add. Okay,

[09:53] so then it has done some research on the

[09:55] landscape for the AI conversational

[09:56] expense management and a conversational

[09:58] bookkeeping AI assistant for common

[10:00] mistakes in 2025 and 2026. So, here is

[10:03] what it found. So, layer one, we have AI

[10:05] chatbot for small businesses are

[10:07] mainstream. Yes, that's good. And AI

[10:09] space is crowded with tools that try to

[10:11] do bookkeeping for like all the

[10:12] categorizations, or all the

[10:14] reconciliations, or all the filing. But,

[10:16] hallucination here and miscategorization

[10:18] are the number one concerns across

[10:20] industry. So, that's what it found for

[10:21] the concern. And layer two here is that

[10:23] the shifting from chatbots to agentic AI

[10:25] tools that take actions, not just like

[10:28] answering questions, is number one

[10:29] thing. And the AI hallucination in

[10:31] bookkeeping is real. So, hallucination

[10:33] here is a big problem. And layer three

[10:35] here is about what's interesting are on

[10:36] our position here. So, our AI here

[10:38] doesn't do bookkeeping. Our AI here only

[10:40] query data that already exists. And most

[10:42] AI competitor here tries to generate

[10:44] accounting entries, and that's where

[10:45] hallucination kills you. Your AI answers

[10:48] questions about verified human review

[10:49] scripts or receives transaction data.

[10:52] So, the accuracy here is higher because

[10:54] we're only query structured data, not

[10:55] generating any financial records, which

[10:57] is what separates that apart. So, you

[10:59] can see that that's the basically the

[11:01] difference, right? The clear difference

[11:02] here is that our AI doesn't hallucinate

[11:04] in your finance. It reads what's

[11:06] actually there, and that's it. Once we

[11:07] have our research done, the next thing

[11:08] we're going to do here is phase three

[11:10] for challenging our premise. So, here is

[11:12] the premise. So, here are the premise

[11:14] that I'm working from. I need you to

[11:16] agree or disagree with the each. So,

[11:18] user want a natural language queries

[11:20] because they actually currently export

[11:22] CSV to answer the questions that UI

[11:24] doesn't cover. And the MVP here is

[11:26] spending analysis and unusual spending

[11:28] detections, tables, no charts, no saved

[11:31] queries or dashboard customizations, and

[11:33] the credit-based pricing per

[11:35] conversation is monetization model. AI

[11:37] queries existing data only. This is the

[11:39] accuracy advantage, plus the anomaly

[11:40] detection. Charts, saved queries,

[11:42] proactive insights are in phase two. And

[11:45] response time should be less than 5

[11:46] seconds is the target. So, do we agree

[11:48] with all six? So, that you can see that

[11:50] it's actually able to break it and try

[11:52] to refine the plan here step-by-step on

[11:54] exactly what's requirements, which is a

[11:56] really structured way to do it. So, here

[11:57] I'm just going to say, yes, I do agree

[11:59] with all six. But, one thing that I want

[12:00] to add here is, or in this case confirm,

[12:03] you mentioned about the credit-based

[12:04] pricing per conversation is the

[12:06] monetization model. So, I just want to

[12:08] confirm that we are going to add this in

[12:10] our monetization, right? Uh in our

[12:11] current system for the credit. So, can

[12:14] you also do a research to see how much

[12:15] should we price for the monetization?

[12:17] And what's the model should we using? Uh

[12:19] underneath it is using, you know, AI

[12:21] here to generate a SQL query to run in

[12:23] our database. What are some of the tools

[12:25] that we're going to be calling, right?

[12:26] So, that we can calculate the pricing

[12:27] for monetization. I'm not sure if we're

[12:29] going to do this later on in our steps

[12:31] here, but I just wanted to put it out

[12:32] there uh before we going to release this

[12:34] feature.

[12:35] So, that's going to be basically what

[12:36] I'm going to say. So, the next section

[12:38] we're going to take a look at is phase

[12:39] 3.5 for the cross model second opinion.

[12:42] And this is basically going to have a

[12:43] second opinion from an individual or

[12:45] independent AI perspective. It will

[12:47] basically review the problem statements,

[12:48] the key answers, premise, landscape from

[12:51] this entire session without having seen

[12:53] this entire conversation, which will

[12:54] give us a second opinion on this for the

[12:56] future we're trying to build. So, in

[12:58] this case, I'm going to say, yes, let's

[12:59] get a second opinion here to have a

[13:01] different sub agent here review this and

[13:03] try to see if there's anything that

[13:04] maybe we didn't think of, right? So, in

[13:06] this case, I'm going to say, yes, let's

[13:07] do that for the second opinion here. All

[13:09] right. So, now you can see we have the

[13:11] second opinion from another sub agents,

[13:13] and basically it has reviewed what the

[13:15] application does and also the answers we

[13:17] have here, as well as everything that we

[13:19] have asked to review. So, now after

[13:21] that, it basically goes to the phase

[13:22] four for the alternative generation. So,

[13:24] approach one is structured query mapper.

[13:26] So, large language model here converts

[13:28] your natural language into a structured

[13:30] JSON intent, maps to existing, you know,

[13:32] query that we have already built. So, it

[13:34] doesn't generate a new query. It will

[13:36] basically use the existing query that we

[13:37] have and just map to that query. And

[13:39] here is the effort, so you can see it's

[13:41] going to be really low because we have

[13:43] the query defined. It's going to be used

[13:44] the existing queries that we have. So,

[13:46] that means that we have zero SQL

[13:48] injections for that, which is really

[13:49] good. And that's basically the approach

[13:51] A, which I really like. And the approach

[13:53] B here is direct SQL generation. So,

[13:55] large language model here generates the

[13:56] parameterized SQL query against a

[13:58] read-only uh SQL database view scoped to

[14:01] the user's data. So, basically we're

[14:03] going to have a different database, and

[14:05] we're going to have large language model

[14:06] here generate whatever query that it

[14:08] that user asked for, and it's going to

[14:10] basically run that for that read-only

[14:11] database, right? So, it's only able to

[14:12] query the database based on the user's

[14:14] data. And the risk here is medium to

[14:15] high because it handles like any query

[14:17] shape without a mapper for updates. And

[14:20] also, the SQL injection could be part of

[14:22] it, right? Needs a read-only database

[14:24] view and stuff like this. So, you know,

[14:26] both approach, you can see have some

[14:28] pros and cons, but there's also a hybrid

[14:30] one where, yes, we do the mapper, but we

[14:32] can also do a SQL fallback, which will

[14:34] get us the best of both worlds, which

[14:36] will have a safer mapper for common

[14:38] queries and SQL for edge cases. So, you

[14:41] can see it gives you some approaches

[14:42] here that we can choose from. And the

[14:44] recommendation here is choosing option A

[14:46] here because it's the safest path to

[14:48] shipping, we're using the entire

[14:50] existing structure, and cover 90% of the

[14:52] queries your users are actually asking

[14:54] for. And only the 10% of the queries

[14:56] that it can't handle are better to solve

[14:58] than by introducing the SQL generation

[14:59] risk. So, you can see that's really

[15:01] good, right? It's actually kind of like

[15:02] similar to the boiled lake principle

[15:04] that the framework has actually

[15:05] introduced. So, I actually really like

[15:06] this approach for generation of plan

[15:08] because this is probably the most safest

[15:10] way and also give us the fastest way to

[15:12] launch this MVP to the users. So, in

[15:14] this case, I'm going to choose an option

[15:16] one here. And so far, you can see we

[15:18] have consumed 130,000 for token

[15:20] consumptions for the conversation so

[15:22] far, and currently we're at phase four.

[15:24] So, approach A is chosen, and currently

[15:27] it's going to proceed to next step.

[15:28] Okay. So, after all those times we have

[15:31] been talking with the Claude here, the

[15:33] doc survived two rounds of the adversary

[15:36] uh adversarial uh review. 15 issue

[15:39] caught and fixed, and quality here is

[15:42] eight out of 10. So, it actually gives

[15:43] you a score out of this, which is pretty

[15:44] cool. And uh once we have this done, so

[15:47] design doc for this ticket has been

[15:49] reviewed and refined. It covers problem

[15:51] statements, demand evidence, approach,

[15:54] and also 15 file for implementation

[15:56] plan, credit integrations, security

[15:58] model, and success uh criteria. This is

[16:01] the output of step one in the planning

[16:03] pipeline. So, the next steps are

[16:04] basically your spec team for detailed

[16:06] spec, then also the auto plan for the

[16:08] CEO, design, engineer review, and all

[16:11] those kind of roles, right? Which is our

[16:12] different persona here to review the

[16:14] plan entirely. So, in this case, what

[16:15] would you like to do with the design

[16:17] doc? So, I want to approve this, but can

[16:19] I run this in a clear session due to I

[16:22] have consumed a lot of context here in

[16:23] this conversation already. If so, uh

[16:25] what's the prompt that I can run in the

[16:27] next Claude session so that I can be

[16:29] able to carry over to for a fresh

[16:30] context window? So, it says, absolutely.

[16:32] Let me mark this as approved and save

[16:34] the handoff. And here you can see it

[16:36] gave you the exact name for the next

[16:37] session. So, you can see [clears throat]

[16:39] I can still do that with a clear

[16:40] session, especially for planning.

[16:41] Accuracy is so important. So, I would

[16:44] highly recommend, you know, whatever you

[16:45] finish like one state cuz currently I

[16:47] think we're at this stage right now for

[16:49] the office hour. We have already

[16:50] completed this. So, the next thing we're

[16:52] going to do is the spec team and the

[16:54] auto plan, right? So, we want to ideally

[16:55] break it down, right? Take this as like

[16:57] one Claude session, break it down, save

[17:00] it in a handoff doc, and we're going to

[17:01] carry over in the next session for the

[17:03] next skill, okay? So, you can see here

[17:05] it's going to write the plan here with

[17:06] the complete handoff for our next

[17:08] session. All right. So, once we have the

[17:09] step one for the office hours done, the

[17:11] next thing we're going to do is try to

[17:12] do the spec team and having AI agent

[17:14] here to basically create a spec for this

[17:16] feature that we're going to add. And

[17:18] notice here that the design doc here is

[17:19] actually saved in a root folder here for

[17:22] this MD file. And if you want to take a

[17:23] look at this, uh basically this is what

[17:25] it looks like. So, you can see we have

[17:26] our AI agent here for the expense query.

[17:29] So, this is the ticket number, and this

[17:31] is basically the product statement. So,

[17:32] you can see we have the current design

[17:34] all in place here. So, we can be able to

[17:37] take this MD file anywhere in a new

[17:38] Claude session here, and Claude can do a

[17:41] still look at this as well, right? So,

[17:42] in this case, I'm going to copy this

[17:43] prompt right here, head over to a new

[17:45] Claude co-session here. You can see I'm

[17:46] going to trigger the spec team skill

[17:48] from the G stack, and triggering the

[17:51] exact prompt. And you can see here that

[17:53] first it's going to trigger the spec

[17:54] team skill. Then it's going to start to

[17:56] look through the ticket and also looking

[17:58] through the state. So, you can see that

[18:00] it's able to keep track of the current

[18:01] state as well for what current ticket

[18:03] it's working on. And let's take a look

[18:05] at more here. So, first question is

[18:06] asking is which area does do you want to

[18:09] discuss for the AI agents? The design

[18:11] doc covers most decisions, but these

[18:13] gray areas could use your input. So, now

[18:16] this is going to be more kind of like

[18:18] once we have the directions down, the

[18:20] next thing we're going to focus on is

[18:21] like, okay, how do we want to have the

[18:22] application to look like? You know, what

[18:24] kind of system, what kind of

[18:25] infrastructure, what kind of servers we

[18:27] want, right? What kind of model we want?

[18:28] This is going to be the place we're

[18:29] going to decide that. So, for example,

[18:31] hey, I want to, you know, make decision

[18:33] on the chat UI placement, or maybe the

[18:36] large language model provider choice, or

[18:38] the conversation context, right? And

[18:41] also the aggregation approach, the

[18:43] design doc process the post grace RPC

[18:45] function for the group by and sum.

[18:47] Alternatively, we can fetch rows and

[18:50] aggregate in JavaScript, and the effects

[18:53] accuracy and also the scalability. So,

[18:54] most of them choose that as well. And

[18:56] there's a couple more things like, for

[18:57] example, what about the credits usage?

[18:59] And what about the table view look like

[19:01] for the UI? And is there any edge case

[19:04] that we need to consider? So, I also

[19:05] want to talk about that as well. So,

[19:07] that's basically my prompt. So, here I'm

[19:08] going to submit this, and let's see what

[19:10] it does. Okay, cool. So, discussing all

[19:12] four areas plus your additional

[19:14] concerns. So, where should the AI chat

[19:16] live in your dashboard? So, definitely

[19:17] it's going to be in a dedicated page.

[19:19] So, here we have our sidebar, and there

[19:21] is a AI section, or it could be a

[19:23] slide-out panel. So, user, let's say

[19:26] currently on this page right now, and

[19:28] there's going to be a side panel here

[19:29] where it's going to pop out, and user

[19:31] can do a chat, or it's going to be a

[19:32] floating widget here, right? So, at the

[19:35] bottom here, oh, yeah, if you have

[19:36] questions, you can just display that.

[19:38] But, I'm just going to choose the

[19:39] recommended approach for dedicated page

[19:41] because we're going to display uh more

[19:43] things on here like tables or

[19:44] visualizations. So, it would be nice if

[19:47] we have this on a dedicated page. So,

[19:48] I'm going to click on enter that for

[19:50] this. All right. So, the next part is

[19:52] the context. So, how much conversation

[19:54] context should the AI maintain? And this

[19:56] will affect the prompt size, cost, and

[19:58] also the follow-up quality. So, here we

[20:00] have five, 10, session only, and single

[20:02] query only. So, in this case, I'm going

[20:04] to choose five here because let's say

[20:05] user say, "Hey, I want to break that

[20:06] down by vendor." Then he knows exactly

[20:08] what it refers to. So, in this case, I'm

[20:10] going to click on yes. Okay, so the next

[20:12] part we're going to look at is

[20:13] aggregation. So, how should we aggregate

[20:14] data? Is it using the Postgres RPC or is

[20:17] going to be a JavaScript aggregation?

[20:19] Now, both has different benefits. So,

[20:21] RPC is going to live the query inside of

[20:23] a database. So, when we query things,

[20:25] it's just going to be calling that

[20:26] RPC function in our database to query

[20:28] data. And the other part we can do this

[20:30] is using the JavaScript aggregation.

[20:32] But, I'm just going to say something on

[20:33] top of this. I'm going to say, instead

[20:35] of using the JavaScript aggregation, I

[20:36] kind of want you to use this ways

[20:38] ORM, right? The object-relation mapper

[20:41] here because let's say in the future

[20:42] we're going to switch to different

[20:43] database, right? So, you know, in this

[20:45] case, we can be able to have this

[20:46] function defined inside of our server

[20:48] actions or in our database in our

[20:50] back-end logic. And we can be able to

[20:52] trigger that function. And let's say

[20:54] we're going to switch to different

[20:55] database, but the ORM here, the ORM

[20:57] logic here is still going to be the

[20:58] same. So, can this logic here be living

[21:00] our back-end here so that we can be able

[21:02] to make it much more scalable and

[21:04] reusable in the future? Let's say we're

[21:05] going to switch to different database.

[21:07] And this way is also going to be less uh

[21:09] data migration because this is just only

[21:11] the functions for the queries that lives

[21:13] inside of the back-end. So, that's

[21:15] basically what I want to achieve here.

[21:19] And that's basically what I want to add

[21:20] onto this uh feature change and click on

[21:23] enter here. Okay, so once we have the

[21:25] aggregation logic in the back-end

[21:27] service layer using the Supabase client,

[21:29] so the ORM style, not the raw SQL RPCs,

[21:32] portable if you want to switch the

[21:33] database. Now, let's cover your

[21:35] additional concerns. So, here you can

[21:37] see we have some additional questions.

[21:38] For example, the credits and also the

[21:40] table UI. So, how should the result

[21:42] table look in the chat? And this affects

[21:44] both the AI response. So, if I were to

[21:46] zoom out a bit more, so here you can see

[21:48] this is what the table look like. So,

[21:49] inline markdown down for the table. Uh

[21:51] we have a style cascade for the table.

[21:54] And also we have the card base. So, um I

[21:57] would say is this. So, markdown is fine,

[22:00] but we should definitely limit down how

[22:02] many records we should return, right?

[22:04] Let's say, you know, user didn't specify

[22:07] or there should be a way that we can be

[22:09] able to hide or be able to expand or

[22:11] collapse, right? And be able to have the

[22:13] functionality here where user can be

[22:14] able to, you know, see it more clearly

[22:17] and also look through the chats, right?

[22:19] Let's say user is going to refresh or

[22:21] come back to this chat, um all the table

[22:23] here should be collapsed, right? Or if

[22:25] there is a chat that's very long, then

[22:27] we should definitely collapse this by

[22:28] default. And and also reduce the load on

[22:31] how much data we're going to query,

[22:34] right? So, let's say if user didn't

[22:35] specify that, then we definitely want to

[22:37] uh mention that. And then the other part

[22:38] is that we want to keep it minimal.

[22:40] Let's say user is going to uh fetch like

[22:42] a lot of records, then we should

[22:44] definitely maybe send like some

[22:46] suggested uh some clarifications right

[22:49] before we're going to actually send

[22:50] something, right? So, the chat here

[22:52] should also do some clarification here

[22:54] before it's going to um send us to the

[22:56] database here to fetch the right data.

[22:58] And that's basically my answer. So, I'm

[23:00] going to choose the inline for the

[23:02] markdown table and submit for the answer

[23:04] here. Okay, so finally, you can see

[23:06] there's some additional questions like

[23:08] what are other dashboard page should be

[23:10] affected by the AI chat feature.

[23:12] So, for example, the sidebar, right? So,

[23:14] that's going to be adding the AI

[23:15] assistant here, the dashboard home view.

[23:17] So, try the AI assistant, the call to

[23:19] action card. And also for the receipts

[23:22] and transaction page, we're going to add

[23:23] like, "Hey, you can ask AI about this."

[23:25] But, I'm just going to keep the scope

[23:26] here small. I'm not going to choose that

[23:28] for now. And the other part we're going

[23:29] to add here is our landing page, making

[23:31] sure our landing page or blog page or

[23:34] any other parts, we're going to, you

[23:35] know, make sure that we add this. And

[23:37] the other part is the marketing. So, we

[23:38] need to definitely add this feature as a

[23:41] shout-out for the email list that we

[23:43] have inside of our system, right? Making

[23:45] sure that we let user know that, "Hey,

[23:47] we have this feature in place." Doesn't

[23:48] matter they're paid or unpaid,

[23:50] uh which tier they are in, right? So, we

[23:52] need to let them know as well um they

[23:54] will get. So, we definitely need to use

[23:55] or trigger some marketing skills and try

[23:58] to see how we should be able to um email

[24:00] this inside of our email here.

[24:02] And in terms of the edge case, so for

[24:04] edge case here, which scenario concerns

[24:06] you most for the spec address? So, empty

[24:08] data states. So, user with zero receipts

[24:12] or transaction, AI should guide them to

[24:13] import data first, not return the empty

[24:15] results, right? That's the most

[24:16] important part. And the ambition query,

[24:18] so how much did I spend? So, no time

[24:21] range, no categories, AI should ask for

[24:23] clarification. That's definitely true.

[24:26] And the other part is the cross

[24:27] currency. So,

[24:29] uh for example, like maybe user has CAD

[24:32] or USD receipts, total spending needs to

[24:34] handle the mixed currency. Yes, we do

[24:36] have those currencies in place in our

[24:38] table, so it should be able to do that.

[24:39] And the rate limiting, so user spamming

[24:41] queries. So, we should definitely have

[24:43] something like that as well. So, in this

[24:45] case, I'm just going to submit that as

[24:46] well. And that's going to be our edge

[24:48] case here. So, I'm going to submit this.

[24:50] And finally, we have some additional

[24:52] question being asked. So, cross currency

[24:54] uh queries. So, CAD USD receipts, how

[24:56] should AI handle the mixed uh

[24:59] currencies? So, separate totals, uh

[25:02] convert to the base currency. Yes, let's

[25:04] do the separate total. It's probably the

[25:06] best way to do it. All right, so

[25:08] perfect. So, all areas are covered,

[25:09] ready to spin up different parallel

[25:11] research agent here to do the research.

[25:13] So, launch the back-end architect,

[25:15] front-end designer, and the QA

[25:17] strategist, product manager here, and

[25:19] the devil advocate agents in parallel

[25:21] here to do the research. So, this is

[25:23] new. This is really cool. And I'm going

[25:25] to say, "Yes, let's start to do the

[25:27] research." And I'm just going to let it

[25:29] do its thing in the background. So, now

[25:31] you can see we have five different

[25:32] agents here has spun up. And this is

[25:34] they're all doing research here with

[25:36] different angles, back-end, front-end,

[25:37] QA, product requirements, and a devil

[25:40] advocates. And here are their focus. And

[25:42] right here you can see if you want to

[25:43] see this five agents, we can click on

[25:45] this. And these are currently the agents

[25:47] that are running right now. Okay. So, uh

[25:49] if you want to click on to view, click

[25:51] on enter here. If you don't want to

[25:52] view, uh you can just click on escape

[25:54] here to close. And I'm just going to

[25:56] wait for a bit until all the agents'

[25:58] jobs are done. And we're just going to

[25:59] come back once everything's finished.

[26:01] Before we jump into the next part, I

[26:02] want to quickly show you something I've

[26:04] been using while building some of my

[26:05] projects. So, if you've ever used AI to

[26:08] generate code, you've probably noticed

[26:10] it works, but it also breaks in ways you

[26:13] don't always catch right away. That's

[26:15] basically where Test Bright comes in.

[26:17] It's an AI testing agent that goes

[26:18] through your app, figures out what it's

[26:20] supposed to do, and then checks if

[26:22] everything actually works the way it

[26:24] should. Now, what's changed recently is

[26:26] how it fits into your workflow. So, I'm

[26:28] inside Cursor here, and through their

[26:30] MCP integration, it's not something I

[26:32] run separately. I can generate code,

[26:34] test it, fix things, and rerun

[26:36] everything right here in the IDE, which

[26:38] makes it feel way more natural when

[26:40] you're iterating. Where it gets really

[26:42] useful is when you start changing stuff.

[26:44] So, let's say I update part of the

[26:45] logic. Instead of just running the same

[26:47] test again, it actually rechecks the

[26:49] flow and catches new issues that come

[26:51] from those changes. That's a big deal

[26:53] because most setups don't really handle

[26:55] that well once you start iterating. And

[26:57] if a test isn't quite right, you can

[26:59] actually edit it visually instead of

[27:01] digging through a bunch of test code.

[27:02] So, I can click into a step, adjust what

[27:04] it's checking, or regenerate part of the

[27:06] flow, and keep everything else intact,

[27:09] which makes it a lot easier to control

[27:10] what's actually being tested. On top of

[27:12] that, they also added GitHub

[27:14] integration. So, whenever you push

[27:15] changes, it runs tests on your pull

[27:17] request and shows you exactly what

[27:19] passed or failed before you merge

[27:21] anything. It basically acts like a

[27:22] safety check so you don't accidentally

[27:24] ship something broken. Also, quick

[27:26] mention, they're running a hackathon

[27:27] right now with a $3,000 prize pool. So,

[27:30] if you're building anything or just

[27:31] experimenting with AI projects, it's

[27:33] actually a pretty fun way to try this

[27:35] out. I'll leave a link in the

[27:36] description if you want to check it out.

[27:38] Okay, now let's get back into the video.

[27:40] Okay, so it looks like everything's all

[27:42] finished now. And here you can see we

[27:43] have the entire spec are all covered.

[27:46] And this is what the decisions been

[27:47] made. And here is the complete spec. So,

[27:50] once we have the spec, the next thing

[27:52] we're going to do is try to create using

[27:54] the auto plan here using different

[27:56] personality like CEO, design review,

[27:59] engineer review, and the DX review here

[28:02] sequentially with the auto decisions

[28:04] using the auto plan feature to run a

[28:06] full review for the pipeline. So, in

[28:08] this case, I'm going to use the auto

[28:09] plan skill here. And basically point it

[28:11] out to the spec where the spec live

[28:12] inside of our backlog.md file. And I'm

[28:15] just going to click on enter. All right,

[28:16] so finally, you can see we have

[28:18] different sub agents here. For each sub

[28:19] agent, there's going to be one persona.

[28:21] So, we have the CEO persona here has

[28:23] run. And here is their outputs. And we

[28:25] also have these the design sub agent

[28:27] here has run and reviewed the spec. And

[28:29] here is his outputs. And then we also

[28:31] have the engineering design sub agent

[28:33] here to review. And here is his output

[28:35] as well. So, eventually here you can see

[28:37] we have everything are all verified. And

[28:40] once everything is all confirmed and

[28:42] modified our spec. So, you can see total

[28:44] there are 41 findings, 10 from CEO, 15

[28:46] from design, and 16 from the

[28:48] engineering, right? To after has done

[28:51] the review for the spec. And this is the

[28:53] three review phases that we have

[28:54] followed sequentially from CEO, design,

[28:56] engineering. And each of them has its

[28:58] own sub agents. And 22 decision has

[29:00] made. And there's also some couple user

[29:02] decisions that we have flagged it along

[29:04] the way. And I have already made the

[29:06] decision. And you can see that this is

[29:08] the entire summary. Now, the last part

[29:09] that I want to talk about is the token

[29:11] consumption. So, these are the skills

[29:13] that we have run out for G stack. So,

[29:15] for token consumption, you can see here

[29:17] for the office hour, we have a consumed

[29:18] 170. For the spec team, 200k. And also

[29:22] the auto plan here also consumed 200k

[29:24] thousand for the tokens because we're

[29:26] using different sub agents here. So, in

[29:28] total here, you can see we takes about

[29:30] 600k for the token consumptions for the

[29:33] entire planning pipeline. That's how

[29:35] much it took for planning a feature on

[29:37] top a brownfield project. So, at this

[29:39] point here, we can either use the build

[29:41] pipeline from G stack here to execute.

[29:43] Or the other way we can do here is

[29:44] basically try to use like GSD or

[29:46] superpower here and try to execute this

[29:48] entire spec step by step. And of course,

[29:50] if you want to learn more about GSD and

[29:52] superpowers, make sure to check out this

[29:54] video right here. I recently done a

[29:55] comparison between the two and in that

[29:57] video we give a brownfield project like

[29:59] this and basically adding a feature to

[30:01] add the end-to-end test coverage and

[30:03] have two framework here like superpower

[30:05] and GSD here to both work on that same

[30:08] feature using Git work trees and by the

[30:10] end of that video I went over the

[30:12] comparison between the two like which

[30:13] framework is better for executing the

[30:15] accuracy and the token consumption. So,

[30:18] if you want to learn more about like,

[30:19] "Okay, which framework for spectrum

[30:21] development is the highest accuracy and

[30:23] has lower token lowest token

[30:24] consumption?" Then make sure to check

[30:26] out that video. In that video we went

[30:27] over that. So, pretty much that's it for

[30:29] this video. In this video we went over

[30:30] the office hours, the spec team scale

[30:32] and also the auto plan from the G stack

[30:34] spectrum development framework. So,

[30:36] pretty much that's what we covered in

[30:37] this video. So, with that being said, if

[30:38] you do find value in this video, please

[30:40] make sure to like this video, consider

[30:41] subscribing more content like this. With

[30:43] that being said, I'll see you in the

[30:44] next video.
