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

For this post, I gave two Claude agents the same request: "Explain to me how google search works". One of them also got the prompt from the top of this post.

Here is how each one explained the first stage, where Google finds pages. Both full answers are in the [appendix](#appendix-the-full-answers).

**Without STE:**

> Automated programs called crawlers (Google's is Googlebot) visit web pages and follow the links on them to discover more pages. Site owners can also submit a list of their pages, called a sitemap. Popular or often-updated pages get revisited more frequently. Some pages are never crawled because they're behind a login, blocked by the site owner, or not linked from anywhere.

**With STE:**

> - A program with the name Googlebot reads web pages.
> - Googlebot follows the links on each page to find new pages.
> - Site owners can also send Google a list of their pages. This list is a sitemap.
> - Googlebot goes back to known pages to find changes.
> - A site owner can tell Googlebot not to read some pages.

The content is mostly the same. The difference is how you read it. In the first answer, you have to go through the whole paragraph to find the one thing you need. In the second, each fact has its own line, and most lines start with who does the action. You can scan it.

STE did not make this answer shorter. Both full answers have about 470 to 480 words. Sometimes it does: when I asked why the earth is not flat, the answer went from about 510 words to 315.

You can also lose some detail. The plain answer says that pages behind a login, or without any links to them, are never crawled. The STE answer leaves that out.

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

Both answers to "Explain to me how google search works", exactly as the agents wrote them.

### Without STE

Google Search works in three stages: it finds pages, stores what it learns about them, and then picks the best ones when you search. The first two happen ahead of time, which is why results come back in under a second. You're searching Google's saved index of the web, not the live web.

**1. Crawling: finding pages**

Automated programs called crawlers (Google's is Googlebot) visit web pages and follow the links on them to discover more pages. Site owners can also submit a list of their pages, called a sitemap. Popular or often-updated pages get revisited more frequently. Some pages are never crawled because they're behind a login, blocked by the site owner, or not linked from anywhere.

**2. Indexing: understanding and storing them**

Google analyzes each page's text, images, and video to work out what it's about, what language it's in, and how fresh it is. When several pages are near-identical, it usually picks one as the main version. The results go into the index, which works like the one at the back of a book: for each word, it records which pages contain it. Not every crawled page gets indexed.

**3. Serving: answering your search**

When you type a query, Google first interprets what you mean. It corrects spelling, recognizes synonyms, and guesses your intent. "Pizza", for example, probably means you want a restaurant nearby. It then pulls matching pages from the index and ranks them using many signals, including:

- **Relevance:** how well the page matches the meaning of your query, not just the exact words.
- **Quality:** whether the page seems reliable and useful. Links from other respected sites are one clue. This was Google's original big idea, called PageRank.
- **Freshness:** this matters a lot for news, and much less for something like a recipe.
- **Usability:** for example, whether the page loads quickly and works on a phone.
- **Context:** your location, language, and sometimes your past activity.

**What you see on the page**

Besides the regular links, you may see maps, images, short extracts from pages, or AI-generated summaries. The summaries can be wrong, so check the sources for anything important.

Ads are a separate system. Advertisers bid to appear for certain searches, and placement depends on the bid as well as the ad's quality and relevance. Ads are labeled, and Google says paying for them doesn't improve a site's position in the regular results.

**An example**

If you search "how to fix a leaky tap", Google recognizes that you want instructions, and that "tap" and "faucet" mean the same thing here. It finds matching pages in its index, ranks the clearest and most trustworthy guides near the top, and may add videos because they're useful for repairs.

The exact ranking formula is secret and changes constantly, partly to improve results and partly to stop people from gaming it.

### With STE

Google Search does its work in three stages: crawl, index, and serve. The first two stages occur before you do a search. Thus, Google does not search the live web when you type a query. It searches its own stored copy of the data.

**1. Crawl: Google finds pages**

- A program with the name Googlebot reads web pages.
- Googlebot follows the links on each page to find new pages.
- Site owners can also send Google a list of their pages. This list is a sitemap.
- Googlebot goes back to known pages to find changes.
- A site owner can tell Googlebot not to read some pages.

**2. Index: Google stores the data**

- Google examines the text, the images, and the videos on each page.
- It finds the subject, the language, and the age of the page.
- If many pages have almost the same content, Google selects one primary page.
- Google keeps the data in a very large database. This database is the index.

The index is similar to the index at the back of a book. For each word, it shows the pages that contain that word. This is why a search is fast.

Google does not put all pages in the index. For example, it can ignore a page that has low quality.

**3. Serve: Google shows the results**

When you type a query, Google does these steps in less than one second:

1. It finds the meaning of your query. It corrects spelling errors and identifies synonyms.
2. It gets the applicable pages from the index.
3. It gives each page a rank.
4. It shows the results in the sequence of their rank.

**How Google calculates the rank**

Google uses many signals. These are the most important types:

- **Relevance:** The page gives an answer to your query.
- **Quality:** The page is reliable. Links from other good sites are one sign of quality. PageRank is the initial Google method that measures these links.
- **Ease of use:** The page opens quickly and operates correctly on a phone.
- **Context:** Your location, your language, and your settings can change the results. For example, the query "pizza" shows restaurants near you.

Google does not publish the full formula.

**Ads and AI answers**

- Companies pay for ads. Google puts a label on each ad, such as "Sponsored". Payment does not increase the rank of a page in the usual results.
- For some queries, Google also shows an answer that an AI model writes from web pages. This answer can contain errors. Read the sources if the subject is important.

**Example**

You type "how to repair a flat bicycle tire".

1. Google already has millions of pages about bicycles in its index.
2. It identifies that you want instructions, not a shop.
3. It finds the pages and videos about this task.
4. It puts the most useful and reliable results at the top.
