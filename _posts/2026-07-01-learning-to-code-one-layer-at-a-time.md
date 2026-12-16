---
layout: post
title: Learning to Code, One Layer at a Time
date: 2026-07-01 15:01:35 +0100
image: '/images/fotis.jpg'
tags: [Coding]
---
When I first started coding, my instinct was to jump straight into “proper” solutions: modular code, reusable functions, clean structure. That’s what good code looks like, right?

What I didn’t realise at the time was that jumping too early into abstraction actually made things harder to understand. I could follow patterns, but I didn’t always understand why the code worked.

I was writing code that looked organised, but I wasn’t always confident I could explain it line by line. When something broke, debugging felt more like trial and error than reasoning. I could make changes, but I wasn’t always sure what the knock-on effects would be.

That gap between writing code and understanding it became increasingly obvious as projects grew. As soon as logic was hidden behind functions or spread across files, small mistakes became harder to trace, and learning slowed down instead of speeding up.

Over time, I realised the concepts were fine. I was just learning them in the wrong order. Abstraction is powerful, but only when it’s built on a solid mental model of how the code behaves.

That’s when I started to approach coding differently: not by aiming for the cleanest structure upfront, but by letting structure emerge once the logic was clear. The result was a simple three-step approach that worked far better for me, and fundamentally changed how I think about coding.

<div class="gallery-box">
  <div class="gallery">
    <img src="/images/laptopbnw.jpg" loading="lazy" alt="Black and white photo of code on a laptop screen">
  </div>

</div>

## Step 1: Start with simple, visible code

I began with small, linear blocks of code. No functions. No clever structure. Just code that runs from top to bottom.

At this stage, I wasn’t aiming for elegance. I was aiming for clarity.

Simple scripts made it easy to:

* See exactly what each line was doing

* Debug errors without jumping between files

* Experiment freely without worrying about design

This stage helped me build intuition. I could trace the flow of data, understand how variables changed, and develop confidence that I knew what was happening, not just that the code worked.

Here’s what that looked like in my [airline review project](/project/sentiment-analysis). Before scraping anything, I needed to read the review site’s `robots.txt`, the file where a website says what automated tools may and may not do:

```python
import requests

url = "https://www.airlinequality.com/robots.txt"
response = requests.get(url)
print(response.status_code, response.reason)
print(response.text)
```

A few lines, top to bottom. If something failed, I knew exactly which line to look at.

## Step 2: Turn repetition into functions

Once the logic made sense, patterns started to emerge. The same blocks of code appeared again and again, with small variations.

That’s when I introduced functions.

Refactoring working code into functions helped me:

* Reduce duplication

* Give meaningful names to pieces of logic

* Think in terms of inputs and outputs

At this point, functions weren’t about optimisation: they were about expressing intent. Naming a function forced me to articulate what the code was actually doing, which often exposed gaps in my understanding.

The same check, as a function:

```python
def check_robots() -> str:
    """Check the site's rules for automated access and return them."""
    url = "https://www.airlinequality.com/robots.txt"
    response = requests.get(url)
    print(f"{response.status_code} {response.reason}")
    return response.text
```

Nothing clever has changed. But now the code has a name that says what it does and a clear output, and it can be called whenever I need it instead of being copied around.


## Step 3: Move to modular code

Only after I was comfortable with functions did modular coding really click.

Breaking code into modules, separate files with clear responsibilities, brought obvious benefits:

* Better maintainability

* Cleaner structure

* Easier testing and reuse

But it also introduced new complexity. Understanding how data moves across modules, how dependencies are managed, and where logic should live isn’t always intuitive, especially for beginners.

Because I’d already worked through the logic step by step, modularisation felt like a natural progression, not a leap into abstraction.

In the final version of the project, `check_robots()` lives in its own file, `check_robots.py`, next to `scraping.py`, `storage.py` and `nlp.py`. A single file, `main.py`, imports each piece and runs them in order with Prefect, a tool that runs each step as a task and shows exactly where anything fails:

```python
from prefect import task
from check_robots import check_robots

@task
def task_check_robots() -> str:
    """Task: check robots.txt and return its content."""
    return check_robots()
```

The logic is the same as the few lines I started with. What changed is where it lives, and how easily it fits into a bigger system.


> Programs must be written for people to read, and only incidentally for machines to execute.
> <cite>Harold Abelson</cite>

---

## Why this approach worked for me

Modular code is powerful, but it hides detail. That’s great for maintenance, but challenging when you’re still learning how code behaves.

By moving from scripts to functions to modules, I learned not just how to write code, but how to reason about it.

This approach helped me:

* Debug more effectively

* Read other people’s code with confidence

* Design solutions rather than just implement them

It also taught me that well-structured code only helps if you understand what it does.

---

## In practice: one project, three versions

The whole [airline review sentiment project](/project/sentiment-analysis) went through these three stages, not just the robots check:

1. **Blocks of code.** Every step, from checking the site’s rules to plotting the word clouds, ran as simple blocks of code from top to bottom. Easy to follow, easy to debug, and the place where I learned what each line was doing.
2. **Functions.** Repeated blocks became named functions, such as checking the site’s rules, extracting reviews and saving them, with clear inputs and outputs.
3. **A modular program.** Each function moved into a module with one job (`scraping.py`, `storage.py`, `nlp.py` and so on), and a Prefect flow in `main.py` runs the whole pipeline in order.

Because I had built the first two versions, the third was a reorganisation of logic I already understood, not a leap into the unknown.

---

## Mistakes to avoid

- **Refactoring code you don’t understand yet.** If you can’t explain what a block does, wrapping it in a function will only hide the confusion.
- **Functions that do everything.** If a function needs a long name full of “and”s, it probably wants to be two or three functions.
- **Splitting into files too early.** A small analysis is often clearer as one well-organised notebook. Move to modules when you need to rerun, test or share the code, not before.

---

## Try it yourself

Take a notebook you have already written and find one block of code you copy more than once. Turn it into a function with a clear name, one input and one output. Then ask yourself: could someone else understand what it does from the name alone? When you have three or four functions like that, move them into a separate `.py` file and import them. That small exercise is the whole journey in miniature.

---

## A mindset shift, not just a technique

Looking back, this had less to do with Python syntax or best practices and more to do with learning to manage complexity a step at a time.

* Starting simple gave me visibility.
* Refactoring into functions gave me structure.
* Modularising gave me scale.

That progression mirrors how real systems grow, and learning to code the same way made the process far more intuitive.

## Closing thought

There’s a lot of pressure to write “clean” or “professional” code from day one. But clarity comes before elegance.

For me, building from simple scripts up to modular systems was the path that finally made coding make sense.

---

## Key takeaways

- Write simple, linear code first, so you understand exactly what it does.
- Turn repetition into named functions once the logic is clear.
- Move to modules when the code needs to be maintained, tested or reused.

