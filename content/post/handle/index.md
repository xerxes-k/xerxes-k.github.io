---
title: "How I built Handle with Claude"
description: "A small Android app for my Obsidian todos, made in a day, and what I learned from making it."
date: 2027-01-01
categories: [programming]
---

[Handle on GitHub](https://github.com/xerxes-k/handle)

## What I made

I've always wanted to manage my time better. A long time ago I learned about GTD, and I tried to practise it many times. Paper cards failed. Memo apps failed. The managing itself cost too much time to justify.

Todoist came nearest, but it couldn't hold enough context. Then I found Obsidian and its Tasks plugin. Finally my tasks could live next to everything else.

But opening Obsidian was tedious and slow. It wasn't designed to be a calendar. A plugin wouldn't help, because a plugin needs Obsidian open. Other people had clearly felt the same need, and there were several apps for it. The closest one I found tried to be a complete app of its own, with features I didn't need.

I needed something light and fast that only made my Obsidian setup more convenient. So I made Handle.

## The steps

First I wrote the plan with Claude on a whiteboard. It took less than an hour, spread over six. The good thing was that I could communicate visually. We ended up with two files: a brief, and a checklist for testing every step.

Then came the build, on 30 December 2026:

| When | What happened |
|---|---|
| Just after midnight | Step 1: find todos in the notes and tick them |
| Morning | Phone test, then two audits |
| Midday | Step 2: add todos, set dates |
| Afternoon | Make it fast |
| Early evening | Step 3: calendar |
| Evening | Step 4: memos |
| Evening | Step 5: morning report and reminders |
| Late evening | App icon, and a new look for the todo list |
| Midnight | Version 0.5.2 is on my everyday phone |

That's 24 hours on the clock, but about 10 hours of active work without the breaks. Three moments stayed in the app.

### The wrong gym

That morning I wrote: "all tested and worked including pull to refresh".

About 20 minutes later, the audit came back with three critical bugs. Say you have `gym` on Monday and `gym` on Tuesday, and you tick Tuesday's in Obsidian. If you then tapped the same one in Handle before refreshing, it ticked Monday's, with no warning. I'm glad that one was caught.

### The old list

With 3,000 test notes, Handle took 8 to 10 seconds to open. Claude suggested showing a saved list first and updating it afterwards.

I said no: "list showing is useless if it shows stale one". What do I need an old todo list for?

So I let Handle read the files directly, and it opened in about 1.5 seconds, with no saved list. That needs a broad Android permission. If someone else had made the app, I'd have doubts. But I knew it only read the folder I picked.

### The morning report

The plan said reminders. When we got there, I didn't want them by default. At the end of the day, todos need to be done. Being notified one by one isn't necessary unless they're that important.

I wanted one report in the morning, and I told Claude to "interview me to really find out what i want".

Interviewing is the best thing an AI session can do. When I write a prompt, I leave out details because they feel obvious. The questions brought them out.

## How I used Claude

I defined what the app should do, chose between options, and said no. Claude wrote the code and the tests. Separate Claude agents, which hadn't written the code, audited each step.

The audits took time, and for a project this small that may not always be justified. Some findings felt too minor. But I'm glad we did them. Once, Claude's fix for a rare case created a new problem, and the next audit caught that too.

## How it felt, and what I learned

One thing annoyed me. The test phone was plugged into the computer, and Claude gave me a 12-step checklist to do by hand. I asked: "why do i have to do it? can't you do it as the phone is connected?" It could, and it did most of it. It just hadn't mentioned it.

I also had to point Claude to existing work. It tends to design from the bottom up. When I suggested a design reference, it found good fits.

What surprised me was how well it wrote code, and in how many languages.

I'm using Handle with my real notes now, and so far it works great. If I find a problem, I can fix it right away.

Three things I learned:

1. **Start with the definition.** What should it do? What gets built in which step? What matters and what doesn't? How will we know each step works and is finished? It's far easier and more productive to begin there.
2. **Prepare the way.** Claude can do most things, but it needs permissions and tools set up in advance. Talk it through first and map out the road.
3. **It's fast now.** With a working setup and a test phone, the app was done in hours. A few years ago, maybe even months ago, I couldn't have done that on my own.

## Next time

**I'd keep:** writing the prompt with Claude first, writing the checklists in advance, and having one session write the code and another audit it.

**I'd change:** have Claude search for existing projects and references first, so it doesn't invent things twice. I'm also more willing now to let several agents work in parallel.
