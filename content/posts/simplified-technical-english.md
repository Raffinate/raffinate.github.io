---
title: "You should ask your AI agent to use STE100"
description: "Aircraft maintenance manuals have a writing standard that leaves little room for misunderstanding. It also helps with bloated answers from AI agents."
publishDate: "2026-12-25"
tags: ["ai", "writing"]
---

**TL;DR:** Paste this into your next agent session and compare the answers:

```text
Use ASD-STE100 in all replies and documents.
```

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

For this post, I gave seven questions to Claude agents. Each question went to two agents. Both got the same prompt, but one prompt had an extra sentence:

```text
Write the answer in ASD-STE100 Simplified Technical English.
```

One of the questions was "Can you explain Feynman diagrams?" These are the drawings that physicists use to calculate how particles interact. Both answers explain how to get from a drawing to a number.

**Without STE:**

> Each line and vertex corresponds to a mathematical factor. Multiply the factors, sum over the possible momenta of any closed loops, and you get a number called an amplitude. Add the amplitudes of all the diagrams with the same incoming and outgoing particles, then square the size of the total to get the probability.

**With STE:**

> 1. Identify the particles that go in and the particles that come out.
> 2. Draw all the possible diagrams that connect them, up to the accuracy that you need.
> 3. Use the Feynman rules to change each line and each vertex into a mathematical factor.
> 4. Multiply the factors in each diagram. If the diagram has a loop, also integrate over the possible momentum values in the loop.
> 5. Add the results of all the diagrams. This sum is the amplitude.
> 6. Calculate the square of the absolute value of the amplitude. Use this value to find the probability.

The physics is just as hard in both. But the first answer packs the whole method into three sentences, and you have to take them apart yourself. The second one gives you the steps in order. It starts with the particles and the diagrams to draw, which the first one mentions only at the end.

STE did not make the answer shorter: the two full answers were about the same length. The plain answer also did one thing better. It explained why physicists needed these diagrams in the first place, and the STE answer went straight to the parts. This is only one pair of answers, so try it on your own questions.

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
