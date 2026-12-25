---
title: "You should ask your AI agent to use STE100"
description: "Aircraft maintenance manuals have a writing standard that leaves little room for misunderstanding. It also helps with bloated answers from AI agents."
publishDate: "2026-12-25"
tags: ["ai", "writing"]
---

## TL;DR

Paste this into your next agent session and compare the answers:

```text
Use ASD-STE100 in all replies and documents.
```

## The problem

You ask an agent how to restart a service. The answer is one command.

What you get starts with how the service works. Then come three ways to restart it, a table that compares them, and a remark that the second one is "generally more robust". The command is somewhere in the middle, between two warnings about a setup you don't have.

You find it and move on, but the text stays. It is in the agent's context now, together with every detail you didn't ask for and every opinion that looked like a fact. The next answer builds on it. Ten questions later, the agent is working from a pile of text that nobody needed.

The common fix is to ask the agent to answer shorter. "Got it. I will answer shorter now." And the next answer is shorter, but it is kind of the same. There are two ways to restart the service instead of three, and the second one is still "more robust".

Now imagine a mechanic next to an aircraft. The schedule is tight, because this plane already has a departure time. The last plane had a different problem, and the next one will have another. The mechanic switches context all day, works against the clock, and still can't make a mistake.

Your day with agents is a milder version of that: many topics, little time, and a lot of text to get through before you can do the next thing. The mechanic has all of it at once, in the worst form.

So how do you write for a person in that position? People have already worked on exactly this problem, because in aircraft maintenance a misread sentence can cost lives. The result is a standard.

## What it is

The standard is [ASD-STE100 Simplified Technical English](https://www.asd-ste100.org/), or STE. Work on it started in the late 1970s, and the first version came out in 1986. The current one, Issue 9, is from January 2025.

European airlines asked for it, primarily because [most airlines were not from English-speaking countries](https://asd-ste100.org/about_STE.html). But the problem it had to solve is bigger than that: how do you convey complex information reliably, so that everyone understands it the same way? You have the same problem when an agent explains something to you.

It has [53 writing rules and a dictionary of about 900 approved words](https://asd-ste100.org/about_STE.html). Some of the rules, [in short](https://en.wikipedia.org/wiki/Simplified_Technical_English):

- In general, a word has one meaning and is one part of speech.
- A sentence in an instruction has 20 words at most. A sentence in a description has 25.
- A paragraph has six sentences at most, and one topic.

## What it looks like

For this post, I gave two Claude agents the same request: "Explain to me why the earth is not flat". One of them also got the prompt from the top of this post.

The answer without STE had about 510 words. The answer with STE had about 315. Both used ships, stars, time zones, eclipses and shadows as evidence. Here is how each one explained the ships.

**Without STE:**

> As a ship sails away, its hull vanishes before its mast. On a flat surface it would just get smaller, and a good zoom lens would bring the whole ship back. Instead, the lower part is hidden behind the curve of the water.

**With STE:**

> When a ship moves away from you across the sea, the bottom of the ship goes out of view first. The top goes out of view last. The curve of the Earth hides the ship from the bottom up.

The first one stops halfway to argue about a zoom lens. The second one says what you see, and then why you see it.

The endings are different too. The plain answer finishes with a speech: "No single observation has to carry the whole argument." The STE answer finishes with a fact: the Earth is about 43 km wider at the equator than from pole to pole.

You do lose something. The plain answer explained how Eratosthenes calculated the size of the Earth from the angle of a shadow. The STE answer only said that he did it. And STE doesn't always make the text shorter: I tried other questions too, and some pairs of answers had about the same length.

## Where I use it

I use STE for agent replies and for many of the documents I produce with agents:

- help and support documentation
- personal notes
- instructions for myself and for other people
- generated prompts

I use it everywhere at work, and in personal projects such as NoPostpone.

## Where it doesn't work

Everything got better, except text that has to convey emotion. Don't use STE for a punchy intro or a motivational speech. The standard itself [isn't intended for general-purpose writing](https://www.asd-ste100.org/STE_faq.html) either.

## Try it

Start with the prompt from the top of this post. If you like the result, put it in the instructions file your agent reads, so that you don't have to repeat it. An agent's text is not certified STE, and the prompt does not replace the standard. If you want the real rules, [the standard is free](https://www.asd-ste100.org/STE_downloads.html).
