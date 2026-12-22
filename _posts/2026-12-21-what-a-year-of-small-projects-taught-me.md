---
layout: post
title: "What a Year of Small Projects Taught Me"
date: 2026-12-21
author: Stan
categories: [Studio]
published: true
excerpt: >
  This year NovaWright Studios worked on a puzzle game, a Sokoban-style solver, a few Visual Studio extensions, and a board game adaptation. Looking back, the lessons that mattered most weren't about any single project. They were about how the projects fit together.
---

# What a Year of Small Projects Taught Me

## (A Year-End Look Back at Number Push, AccessiLint, King's Conquest, and Project Echo)

Year-end posts tend to come in two flavors: a victory lap or a list of regrets. I'd like to avoid both. What I want to do is look at the year the way I'd look at a playtest session: what actually happened, what surprised me, and what I'd change.

NovaWright Studios is a small operation. That means the work this year spread across several very different projects, and it would be easy to describe that as a lack of focus. After thinking about it, I don't believe that's what happened. I think the projects taught each other things, and the most useful lessons came from the places where they overlapped.

---

## The Projects, Briefly

**Number Push** is the C# WinForms Sokoban-style puzzle game. A large part of my time with it went into the solver, and specifically into making it fast. Performance work is humbling. You think you understand where the time goes, then a profiler shows you something else entirely.

**AccessiLint** is a Visual Studio extension that checks code against WCAG 2.1 AA accessibility guidelines. It's a different kind of project from a game, and it reached the Marketplace this autumn.

**PrivacyLint** is manother Visual Studio extension. Roslyn analyzers for GDPR, CCPA, and HIPAA compliance in C# / ASP.NET code. Catches PII leaks in logs, HTTP responses, and storage at compile time. Generates an HTML + SARIF audit report for your DPO.

**Project Echo** is the Godot puzzle game about switching between Past and Present. It's the one I think about most, and the one most of this blog has been circling.

---

## Lesson One: Shipping Something Changes How You Work

Releasing AccessiLint was the first time this year that something I built went out to people I would never meet and could not explain it to in person.

That changes how you write. Before release, an unclear error message is a note to self. After release, it's a support problem. Before release, a rough setup step is something you remember to work around. After release, it's the first thing a stranger hits.

The effect carried over into my game work. I started asking a question earlier in every project: **what will a person who has never seen this do first?** It's the same instinct I've written about in the context of onboarding and store pages, but it landed differently once I'd felt the cost of ignoring it on a real release.

---

## Lesson Two: Performance Work Teaches You to Measure First

The Number Push solver taught me the least glamorous lesson of the year: do not optimize what you have not measured.

Every optimization I was sure would help fell into one of two groups. Some made a real difference. Others made the code harder to read for no measurable gain. I could not tell the groups apart by intuition. A profiler could.

That habit is now a rule for me across all projects. Before touching something for speed, I measure it. Before changing a design because it "feels slow" or "feels too easy," I try to find the equivalent of a profiler: a recorded playtest, a counted number of attempts, a timer on how long players take to solve something.

---

## Lesson Three: Having Several Projects Is Not the Same as Having No Focus

I worried about this more than anything else this year. Was I scattering myself?

My honest conclusion is that it depends on whether the projects share something. Mine do. They share habits: measure first, design feedback so the player can learn from it, think about the first five minutes. Each project is a place to practice those habits under different conditions.

Where I did lose time, it was almost never because I had too many projects. It was because I had no clear next step on any one of them, so I drifted between them looking for the easy win. The fix is not fewer projects. It is writing down the next concrete step for each one before I stop working for the day.

---

## What This Means for Project Echo

Project Echo benefited from all of this, mostly indirectly.

The time-state architecture I wrote about earlier, with two world states and a delta-based save, came from the same instinct as the solver work: understand the data before you build on it. The way I now think about hint and failure feedback in Echo's puzzles comes from writing clear diagnostics for AccessiLint: say what is wrong, where, and what a fix could look like. And the question I borrowed from King's Conquest, what the experience is apart from the rules, is helping me decide what the Past and Present switch should feel like, not just what it does.

Next year, Echo gets the most attention. Not because the others are done, but because it is the project where all of these lessons can be applied at once.

---

## Final Thought

A year of small projects is not a year of small lessons. The useful ones were rarely about a single game or tool. They were about the habits underneath: measure before you change, show people why, and picture the stranger who has never seen your work.

**You do not get better by finishing one thing. You get better by noticing what every thing you finish has in common.**