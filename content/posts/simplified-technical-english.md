---
title: "You should ask your AI agent to use STE100"
description: "Aircraft maintenance manuals have a writing standard that leaves little room for misunderstanding. It also helps with bloated answers from AI agents."
publishDate: "2026-12-25"
tags: ["ai", "writing"]
---

You ask an agent how to restart a service. The answer is one command.

What you get starts with how the service works. Then come three ways to restart it, a table that compares them, and a remark that the second one is "generally more robust". The command is somewhere in the middle, between two warnings about a setup you don't have.

You find it and move on, but the text stays. It is in the agent's context now, together with every detail you didn't ask for and every opinion that looked like a fact. The next answer builds on it. Ten questions later, the agent is working from a pile of text that nobody needed.

"Write shorter" only fixes the length. The structure is still poor, and "more robust" is still in there.

Now think of a mechanic next to an aircraft, with a manual open at the right page. That manual can't hide the important step in the middle. It can't say "generally more robust" either. Somebody had to work out how to write such a manual, and the result became a standard.

## What it is

The standard is [ASD-STE100 Simplified Technical English](https://www.asd-ste100.org/), or STE. Work on it started in the late 1970s, and the first version came out in 1986. The current one, Issue 9, is from January 2025.

European airlines asked for it, primarily because [most airlines were not from English-speaking countries](https://asd-ste100.org/about_STE.html). But the problem it had to solve is bigger than that: how do you convey complex information reliably, so that everyone understands it the same way? You have the same problem when an agent explains something to you.

It has [53 writing rules and a dictionary of about 900 approved words](https://asd-ste100.org/about_STE.html). Some of the rules, [in short](https://en.wikipedia.org/wiki/Simplified_Technical_English):

- In general, a word has one meaning and is one part of speech.
- A sentence in an instruction has 20 words at most. A sentence in a description has 25.
- A paragraph has six sentences at most, and one topic.

## What it looks like

For this post, I had Claude agents answer six questions. Each question went to two agents. Both got the same prompt, but one prompt had an extra sentence:

```text
Write the answer in ASD-STE100 Simplified Technical English.
```

The clearest difference was in the answers to "My car battery is dead. How do I jump-start the car from another car?" This is the part where you start the cars.

**Without STE:**

> 1. Start the working car and let it run for about 5 minutes.
> 2. Try to start the dead car. Crank for no more than a few seconds at a time.
> 3. If it doesn't start, check that the clamps have good metal contact, wait another 5 to 10 minutes, and try again.

**With STE:**

> 1. Start the engine of the good car.
> 2. Let the engine operate for 5 minutes.
> 3. Try to start the car with the dead battery. Do not operate the starter for more than 5 seconds.
> 4. If the engine does not start, wait 2 minutes. Then try again.
> 5. If the engine does not start after 3 or 4 tries, stop. Speak to a mechanic.

The first answer is not bad. But "a few seconds" is a guess you have to make next to an open hood, and step 3 has three actions in it. The second answer gives a number, splits the actions, and says when to stop.

STE did not make the answer shorter, though: the two full answers were about the same length. It also sounds a little stiff. The same answer says "Apply the two parking brakes". This is one pair of answers, picked because the difference was easy to see, so try it on your own questions.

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

Add the sentence above to your prompt, or to the instructions file your agent reads. An agent's text is not certified STE, and the prompt does not replace the standard. If you want the real rules, [the standard is free](https://www.asd-ste100.org/STE_downloads.html).
