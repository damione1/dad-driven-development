---
title: "Letting an AI Agent QA My App"
date: 2026-12-27T10:00:00-05:00
draft: false
translationKey: "ai-agent-app-qa"
description: "How I handed the QA of my macOS app to Claude, then how we tested dictation as a pair: Claude at the controls, me in front of a teleprompter."
tags: ["QA", "Claude Code", "LLM", "macOS", "Soufflé"]
categories: ["Development", "AI"]
images: ["ai-agent-app-qa-featured.jpg"]
---

Claude had put together a lovely QA plan for my dictation app. A web page with the sentences to say in French and English, and a comment field under each one. All I had to do was run it: read the sentence, switch apps, dictate, compare, go back to the page, write the comment, start again.

I had asked for something simple, too. It was still a chore. So I suggested Claude do it instead.

## The App Worked, but I Had Doubts

[Soufflé]({{< ref "/blog/souffle-local-transcription-macos/" >}}) is my macOS app for dictation and meeting transcription, all of it local. I vibe-engineered it: agents write a lot of the code, and I focus on its quality, and above all on whether it meets [my standards, like enums and strict types]({{< ref "/blog/closer-to-the-machine-strict-types/" >}}). Then comes the reliability of the app. That it doesn't crash. That it doesn't eat all the memory. That it transcribes reasonably well, well enough for my daily use.

The problem with being your own first user is that you end up noticing things. I had more and more doubts about the quality of the recognition. Was it the model, meaning every app using the same one has the same flaws? Or was it mine?

And then there was everything I had added around it: the dictionary, the snippets, the LLM rewriting. The tests passed. In real use, it didn't quite seem to work.

## Step 1: A Plan Sized for a Human

I started by asking for a QA plan that wasn't too complicated. I was the one who would run it, and I didn't want to spend the day on it. So I limited what we tested to what I had the patience for.

The agent has access to the code and the tickets, so it can list what's worth checking. What matters next is the format. For each test, I need four things:

- what to do;
- what's expected, written down **before** the attempt;
- a verdict: pass, fail or inconclusive;
- the evidence, and what nobody looked at.

"Inconclusive" sounds like a detail. It isn't. If the model misheard my sentence, the dictionary test that came after it didn't fail: it never happened.

## Step 2: Hand Over the Mouse and Aim Higher

I gave Claude access to the cursor and to screenshots. And that changes the math. If I'm no longer the one clicking, why keep a plan cut to fit my patience?

So I asked for a much more thorough QA, one it would run itself. It gave me the list of what it intended to check. I read it, adjusted it a little, then let it go: the settings, the rewriting styles, the dictionary, everything that can be checked without opening your mouth.

That review is short, but I wouldn't skip it. It's the moment when I decide what matters, before the agent goes off clicking everywhere.

If you want to try this on your own app, here's a starting prompt to adapt:

```text
Prepare a thorough QA plan for this version of the app.
You will run it yourself: don't limit it to what a human would do by hand.
For each test: the steps, the expected result, the evidence to keep.
Show me the list and wait for my approval.

Then run everything that doesn't need me to be there.
Before you start, back up the app's data and note the settings.
Before each click or keystroke, check which app is in the foreground.
Repeat any surprising result once before drawing a conclusion.
Put everything back at the end, and tell me what you couldn't verify.
```

Three things deserve an explanation.

**Back up first.** A test build can migrate the database on first launch. Better to have a copy.

**Check the foreground app.** An agent that types on the keyboard types into the active window. If that window is mine, it's writing in my document.

**Read the interface with more than images.** On macOS, the accessibility APIs expose the text and buttons in a window. That's more direct than guessing coordinates from a screenshot. Screenshots are still useful for what is truly visual.

At this point, the agent covered everything that didn't require talking. Except this is a dictation app.

## Step 3: QA as a Pair

There was no getting out of the voice part. But I didn't want to go back to the web page and its comment fields. So I suggested peer QA, a bit like pair programming: Claude at the controls, me at the microphone.

| Claude | Me |
|---|---|
| Sets up the app and the dictionary | I read the sentence on screen |
| Starts and stops dictation | I watch what's visual |
| Compares the pasted text, the database and the log | I grant the macOS permissions |
| Records the verdict | I decide |

The teleprompter is just a TextEdit document. Claude displays the sentence in it, triggers the dictation shortcut, lets me speak, stops, then reads what was pasted into the same document. I don't touch anything. I read.

We started with a few sentences. From the first results, we built the rest together, to go after the flaws I had noticed day to day, like the quality of the rewriting.

A few rules we learned along the way:

- **Batch.** Three sets of fifteen sentences beat nine sets of five. Every set costs me a context switch.
- **Show only the sentence to say.** Anything on screen ends up being read aloud, instructions included.
- **Check that the right model is loaded** before making me talk.
- **Ask me what I saw.** The database only keeps the final result.

That last rule comes from a specific case. I was dictating a sentence that ended with "and choose French". In the live preview, the ending was right. Then the final text arrived, and the ending had been replaced with "Yeah". Claude could only see the wrong text. I had seen the right one go by. So the fault was in the engine's final pass, before any rewriting.

## Step 4: From Report to Fixes

Sixty or so sentences later, we had a real report. Twelve tickets opened during the session or right after, nine bugs and three improvements, and enough to answer some of my doubts:

- **The model:** Parakeet was losing the ends of sentences, and sometimes put a made-up word in their place.
- **The rewriting:** in the email style, "J'ai vu Kowalski ce matin" (I saw Kowalski this morning) became "Je suis allé voir Kowalski ce matin" (I went to see Kowalski this morning). Nicely written, except I never said that.
- **The dictionary:** a comma that Kyutai placed between two words was enough to stop a term from being corrected.
- **The interface:** a permission alert described a path through the settings, with no button to get there.

Taken one by one, these are details. Put together, they explain pretty well why it "didn't quite seem to work".

The fixes then went out to agents, each with its own ticket: the exact symptom, the sentence to reproduce it, what has to be true at the end. Then we ran the QA again on the fixed version. Overall, I was happy with it. But that second pass turned up new things too. In the email style, "Demande à Julie si elle peut venir jeudi" (Ask Julie if she can come Thursday) became "**Je** demande à Julie" (**I'm** asking Julie): an instruction turned into a statement. And with Parakeet, one set of fifteen sentences gave only six correct ones. "Merci.", said on its own, produced nothing at all, six times out of six.

That's why you run the QA again after the fixes, and not just the automated tests.

## What the Agent Doesn't Do

It doesn't know whether an animation feels nice, or whether a tone rings false. It doesn't see what flashes on screen for half a second, unless I tell it. And it doesn't decide for me whether a behavior is a bug or a choice.

What it takes off my hands is everything else: setting up, launching, copying, comparing, taking notes. That's the part that makes QA tedious, and so easy to put off.

## What About Version 1.0.0?

Today, with all of this work behind me, I feel confident enough to move toward version 1.0.0. The main dictation features work properly, and I now know how to check that they do.

My next challenge will be meetings: summaries of the longest ones, and maybe a return of the diarization [I had ended up removing]({{< ref "/blog/souffle-local-transcription-macos/" >}}). But that's another story.

## The Question That Remained

At the end of that peer QA, I wasn't there yet. I had tested with a single voice, mine, in my two languages, with a few dozen sentences. In real life, the app will hear far more than that. And I wasn't ready to read any more of them: even well automated, it takes a while.

So who could speak in my place? That's [the next part]({{< ref "/blog/synthetic-voice-qa/" >}}).
