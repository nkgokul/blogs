---
layout: post
title: "Two harnesses, six months apart"
date: 2026-12-13 20:30:00 +0530
author: Gokul N K
---

This year I built two learning harnesses for myself. The first, in April, was for chess. The second, in October, was for Sanskrit.

By a harness I mean the setup you build around an AI model for one purpose: your data, your tools, your rules and your feedback loop. Mine exist to help me learn.

I built them six months apart, in two very different ways. The difference taught me something about the models. Using them taught me something about learning.

## April: the chess harness

I solve puzzles on [Lichess](https://lichess.org), and I wanted to learn from the ones I get wrong. So the harness pulls my whole puzzle history, analyses it, and marks every puzzle I missed. For any missed puzzle, I can ask for a video explainer.

I was particular about how it was built. I chose the stack. I decided how the video would be made. Most of all, I did not want the model to hallucinate chess.

So the chess never comes from the model. [Stockfish](https://stockfishchess.org) finds the top three moves in the position. The correct solution comes from Lichess itself. The LLM has one job: compare the solution against the other options and explain each line in plain words.

The rest is a pipeline. The explanation plays out on a web interface with a board. A text-to-speech model reads it aloud. The harness captures that as a video, posts it to YouTube, and sends me the link.

It worked, and I was already impressed. But every decision in it was mine: the engine, the database, the web app, the way the video gets captured.

## October: the Sanskrit harness

In October I started again, this time for learning Sanskrit. I had two questions. How good have the models become? And how declarative can I be?

So I gave no preference about the stack or anything like it. I described what I wanted, as generically as I could, and left every technical choice to the model.

I also set myself one rule. Do not spend a lot of time building tools at the start. Begin with the core of the learning itself, have something to use, and build a tool only when I hit a problem that needs one.

I went through that loop a couple of times. Within an hour I had a decent harness. Within four hours I had the whole thing working exactly the way I wanted.

Only then did I open the code to see the approach it had taken. It had picked a plain Python server, plain HTML and JavaScript, and JSON files on disk, with no framework anywhere. I had not asked for any of it, and I had not needed to.

## What changed between the two

The models got better, and I could feel it in how I worked.

In April I had to think like an architect. I picked the parts, guarded against hallucination, and decided how the pieces would connect. The model filled in what I had designed.

In October, for the first time, I did not have to think about the stack at all. I said what I wanted and I got a working harness. My attention stayed on Sanskrit.

## Build a harness of your own

I now think everybody should build a harness of their own.

Only you have an exact idea of what works for you. A tool made for everyone cannot know that. A harness you shape yourself can.

Building one also teaches you how to use AI in every interaction. You learn what to hand to the model, what to keep away from it, and what to check.

One caution. You are not building for the sake of building. You are building for the sake of learning.

## Tools were never the problem

The moment you build your own harness, you realise that data, information and tools were never the problem.

The puzzles were always on Lichess. The Sanskrit texts have been there for centuries. And now I can have almost any learning tool I can describe, in an afternoon.

What was missing was the intent to learn, and being able to sit at something and learn it because I want to. No harness supplies that. It is not only about having the perfect teacher or the perfect tools. It is also about how much you want to learn.

## Why a teacher still matters

Building these harnesses also made it clear to me why we need a teacher, or at least one more person in the loop.

A harness I build holds only what I already know to ask for. It answers every question I bring, at any hour. It does not ask me the question I avoided, and it does not notice when I stop showing up.

One more person does both, and the whole experience gets better for it.

So build your harness. Then find someone to learn with.
