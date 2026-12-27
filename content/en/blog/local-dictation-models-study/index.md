---
title: "My First Study to Choose a Dictation Model"
date: 2026-12-27T12:00:00-05:00
draft: false
translationKey: "local-dictation-models-study"
description: "Eight local dictation models, ten languages, rules frozen before the results: how I ran my first study, and what it doesn't prove."
tags: ["STT", "Whisper", "Parakeet", "Kyutai", "Benchmark", "Soufflé"]
categories: ["AI", "Development"]
images: ["local-dictation-models-study-featured.jpg"]
---

Which dictation model should an app suggest to someone who installs it in Polish?

I had no idea. [Soufflé]({{< ref "/blog/souffle-local-transcription-macos/" >}}) suggested Kyutai by default, because it was my original bet and it suited me. It knows French and English. Conveniently, so do I.

Except I'm not the only one concerned. The app has no telemetry, so I don't know who uses it. But the website's statistics show where visitors come from. I drew a list of languages to prioritize from them, and the interface now comes in ten. An interface in Polish with a model that doesn't understand Polish is a promise badly kept.

## No More Choosing by Feel

After [the peer QA]({{< ref "/blog/ai-agent-app-qa/" >}}), I had already replaced Kyutai with Whisper for new profiles. My evidence: six sentences right out of six, spoken quietly, in my voice. That's better than nothing. It isn't a measurement.

And models move fast. I added Cohere Transcribe 2.0 Nano, Parakeet Ultra, GigaAM v4 and a compressed version of Whisper. The app now offers eight to download, plus macOS's own speech recognition on some Macs. Thanks to the [QA with synthetic voices]({{< ref "/blog/synthetic-voice-qa/" >}}), I also knew how to generate sentences and count the errors.

What I was missing was the method. I had never done research. So I asked Claude for a quick masterclass: how do you actually run a scientific study? Then we worked out together the cleanest way to do it on my computer.

## Set the Rules Before Looking

If there's one idea to take away, it's this one. I make the app, I choose the models, and I converted three of them myself. So I have every reason to prefer certain results. If I choose how to count **after** seeing the numbers, I'll always find a way that suits me.

A first benchmark served as a rough draft. It kept my MacBook Pro M4 Pro busy for a whole night, about 14 hours. Some rules were adjusted after reading its results, so it can't confirm anything. It was there to prepare the real study, with new sentences.

For that one, everything was frozen before measuring a single error:

- **The sentences:** 160 per language, plus four longer texts, split across four ElevenLabs voices.
- **The counting:** is "14:30" the same as "half past two in the afternoon"? The list of accepted spellings is written in advance. Eight omissions, found afterwards, are counted separately and decide nothing.
- **The decision:** a starting model for each language, and what another one has to prove to take its place.
- **The analysis program**, with the fingerprint of every file.

Any change after that is recorded, with the date and the reason. The protocol says one thing and the code does another? That's written down too. There were some.

Then I did my part, the one you don't delegate. I proofread the 328 texts in French and English, and listened to every clip to the end, without knowing a single error rate. Only then did we open the numbers. Once.

In total: eight models, each in the languages it knows, and 8,692 transcriptions counted.

## No Big Winner

I would have liked to write "here's the best model for each language". The data doesn't say that. Here's French, over 1,567 words:

| Model | Errors | Wait after speech |
|---|---|---|
| Cohere Transcribe 2.0 Nano | 14 | 0.08 s |
| Parakeet Ultra | 14 | 0.09 s |
| Whisper Large V3 Turbo | 14 | 1.34 s |
| Whisper Large V3 Turbo Q5 | 15 | 1.51 s |
| Kyutai STT 1B | 21 | 0.44 s |
| Parakeet TDT 0.6B v3 | 27 | 0.10 s |

*The errors come from the study. The wait is a median from the first benchmark, exploratory, in French and English.*

Three models make exactly the same number of errors. What mostly separates them, in use, is the time between the end of my sentence and the arrival of the text. For dictation, waiting more than a second every time is something you feel.

As a result, Soufflé suggests Cohere Nano in eight languages, GigaAM v4 in Russian and Parakeet Ultra in Ukrainian. Those were the models planned from the start, and they kept their place. With one detail that matters: in the eight languages I couldn't proofread, my protocol didn't allow the planned model to be changed on the strength of this study alone. The result is published, but it couldn't overturn the choice.

Technically, they are "not worse by 2 points or more" than the reference models. That means neither equal nor better.

Russian shows how fragile the exercise is. With my main way of counting, GigaAM passes the test. With a strict count, where a number written in digits is wrong, the calculation would give the spot to Parakeet Ultra. Same audio, same texts, different conclusion. Which is why it helps to have chosen the rule beforehand.

## What This Study Doesn't Prove

- **The voices are synthetic.** With real people, there will probably be more errors, and the order of closely matched models may change.
- **Eight languages weren't proofread by anyone.** I could only proofread French and English.
- **The rule protects the starting model.** According to a simulation run before the results, a model making twice as many errors as its rivals would keep its place about half the time, depending on the assumptions. For Russian, the rule is more demanding. It's a product choice, not a neutral contest.
- **These are mostly short sentences, on a single powerful Mac.** I didn't evaluate the accuracy of long dictations.
- **Nobody outside has checked it.** The study isn't peer reviewed, and the freeze date rests on a file on my computer. AI tools helped prepare the sentences, the rules and the analysis, and ran the measurements. The decisions are mine.

This list matters as much as the table. Each line is a sentence I can't write on the home page.

## What I'm Keeping

I started with a user's doubt: is my dictation actually any good? Peer QA found the bugs. Synthetic voices showed that a fix could create new ones. The study confirmed a choice by language that I can now explain, limits included.

I haven't become a researcher. But setting the rule before looking at the result carries over everywhere: an A/B test, choosing a data warehouse, an LLM benchmark. It's a bit of discipline at the start, and it saves you from defending a number you picked.

A follow-up with real voices is underway.

The [full study](https://usesouffle.app/research/synthetic-speech-benchmark/) gives the method and all the tables, and the [benchmark](https://usesouffle.app/benchmark/) helps you choose a model for your language. The sentences, the model outputs and the programs are [on GitHub](https://github.com/damione1/souffle-benchmark). If you speak one of the eight languages I couldn't proofread, corrections are welcome.
