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

The answer without STE had about 510 words. The answer with STE had about 315. Both used ships, stars, time zones, eclipses and shadows as evidence. Here is how each one explained the ships. Both full answers are in the [appendix](#appendix-the-full-answers).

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

## Appendix: the full answers

Both answers to "Explain to me why the earth is not flat", exactly as the agents wrote them.

### Without STE

The Earth is a sphere, very slightly flattened at the poles. We know this from several independent kinds of evidence, and many of them you can check yourself.

**Things you can observe**

- **Ships and skylines disappear from the bottom up.** As a ship sails away, its hull vanishes before its mast. On a flat surface it would just get smaller, and a good zoom lens would bring the whole ship back. Instead, the lower part is hidden behind the curve of the water.
- **The stars change as you travel.** Go north and the North Star climbs higher in the sky. Go far enough south and it drops below the horizon, while constellations such as the Southern Cross appear. On a flat Earth, everyone would see essentially the same stars.
- **Time zones exist.** When it is noon in London, it is night in parts of the Pacific. A sun shining over a flat plane would be visible from everywhere at once.
- **Lunar eclipses show a round shadow.** During a lunar eclipse, the Earth's shadow falls on the Moon, and its edge is always curved. A disc would sometimes cast an oval or a thin line. Only a sphere casts a round shadow from every angle.

**A measurement from over 2,000 years ago**

Around 240 BC, Eratosthenes knew that at noon on the summer solstice the Sun was directly overhead in Syene, Egypt. In Alexandria, to the north, vertical objects cast a shadow at the same moment, at an angle of about 7 degrees. That is roughly 1/50 of a circle, so he multiplied the distance between the cities by 50 and got a circumference close to the real value of about 40,000 km.

Two cities alone could also be explained by a small, nearby sun over a flat Earth. But if you measure from many places, the angles only fit a sphere lit by a very distant Sun.

**Modern evidence**

- People have sailed, flown and orbited around the Earth in many directions, including over the poles.
- Direct flights between southern cities, such as Sydney and Santiago, take about 12 to 14 hours. On the usual flat-Earth map, that distance would be far too long for the aircraft to cover in that time.
- Satellites, GPS and photographs from many countries and private companies all agree on the shape.

**Why it is round**

Gravity pulls matter toward a common centre. Once an object is massive enough, its own gravity overcomes the strength of rock and pulls it into a ball, which is why large planets and moons are round. The Earth's spin makes it bulge slightly at the equator, so its diameter there is about 43 km greater than from pole to pole.

**Why it looks flat**

The Earth is huge compared with us. Over one kilometre, the surface drops only about 8 cm from a straight line, far too little to notice from the ground.

No single observation has to carry the whole argument. The strongest reason is that all of these facts fit one simple shape, and no flat model explains them all together.

### With STE

The Earth is not flat. It is almost a sphere. Gravity pulls all of its material toward the center, and this makes a large object round.

These observations show the shape of the Earth:

1. **Ships:** When a ship moves away from you across the sea, the bottom of the ship goes out of view first. The top goes out of view last. The curve of the Earth hides the ship from the bottom up.

2. **Lunar eclipses:** During a lunar eclipse, the Earth puts its shadow on the Moon. The edge of the shadow is always a part of a circle. Only a sphere makes a round shadow from all directions.

3. **Stars:** When you travel south, new stars come into view above the southern horizon. The northern stars move lower in the sky. On a flat Earth, all persons would see the same stars.

4. **Time zones:** When it is day in one country, it is night in a different country. On a flat Earth, the Sun would be above the horizon for all persons at the same time.

5. **Shadows:** At noon on the same day, vertical sticks in two distant cities have shadows of different lengths. More than 2,000 years ago, Eratosthenes used this difference to calculate the size of the Earth.

6. **Travel and photographs:** Ships and aircraft travel around the Earth. Photographs from space show a round Earth from many directions.

**Why the Earth looks flat:** The Earth is very large, and you see only a small part of it. Its radius is approximately 6,370 km. Across a distance of 1 km, the surface curves down by only approximately 8 cm. Your eyes cannot see such a small curve.

**Note:** The Earth is not a perfect sphere. It turns, and this makes it slightly wider at the equator. The diameter at the equator is approximately 43 km larger than the diameter from pole to pole.
