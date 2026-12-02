---
layout: page
title: About me
permalink: /about/
tags: about
---

<style>
  .image-text-block {
    display: flex;
    flex-wrap: wrap;
    align-items: center;

  }

  .image-text-block .text {
    flex: 1 1 300px;
    min-width: 250px;
  }

  .image-text-block .image {
    margin-left: 30px;
  }

  /* Inside the flex box this margin can't collapse with the heading's,
     so it would add extra space before "My Work". */
  .image-text-block .text p:last-child {
    margin-bottom: 0;
  }

  .image-text-block .image img {
    display: block; /* remove inline spacing issues */
    height: auto;
    width: auto; /* let it be natural size */
    max-width: none; /* remove any max-width restriction */
  }

  @media (max-width: 768px) {
    .image-text-block {
      flex-direction: column-reverse;
      align-items: flex-start;
    }

    .image-text-block .image {
      margin: 0 0 1em 0;
    }

    /* In the stacked layout the 300px flex-basis would act as a minimum
       height and leave a gap before the next heading. */
    .image-text-block .text {
      flex: none;
    }
  }
</style>

<div class="image-text-block">
  <div class="text">
    <p>
      Hi, I’m Maciej. I’m endlessly curious about how the world works.
<br><br>
I read across disciplines—history, biographies, business, marketing, investing, psychology, fiction, and more—to explore how people think, act, and build.
<br><br>
I live in Berlin with my wife and two kids. I love riding motorcycles, listening to music (preferably loud), working out at the gym, and escaping to Italy whenever I can. Sport has always been part of my life, and these days I mostly train in the gym.
    </p>
  </div>
  <div class="image">
    <img src="/images/me.jpg" alt="Maciej Galkiewicz smiling, wearing a grey turtleneck, in front of a red-brick industrial building" style="max-width: 100%;">
  </div>
</div>

## My Work

Over the past 10+ years, I’ve gone from being a system administrator to taking over and scaling a company. Almost overnight, I became the CEO of [Ragnarson](https://ragnarson.com)—a software development company—where I led a team of 60 people. That experience taught me a lot about leadership, responsibility, and what it means to grow with your company.

I’ve also invested in and worked closely with startups, particularly in the **climate tech** space. I’ve helped founders challenge their assumptions, build better systems, and make more grounded decisions.

## What I’m Exploring Now

Lately, I’ve been diving deep into **decision-making**. As a founder, I’ve faced tough decisions—some I navigated well, others not so much. That experience sparked a deeper interest in how decisions are made.

Right now, I’m exploring:

- Decision-making frameworks
- Cognitive biases and heuristics
- Probabilistic and Bayesian thinking
- Complexity and systems thinking
- Incentives and game theory
- The role of personal values, identity, and context in shaping decisions

If you’re working in this space or just curious about it, I’d love to connect.

## What I Bring to the Table

People often tell me my strengths lie in:

- Discipline and commitment
- Quickly assessing systems for gaps, contradictions, and inefficiencies
- Asking uncomfortable questions
- Building relationships and trust quickly

---

Feel free to reach out if any of this resonates or if you're working on something interesting.

