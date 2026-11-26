# How to Search and Ask for Help Effectively

STT-1100 - Introduction to Data Science

# Introduction

A good data scientist does not know everything from memory. The key skill is knowing **where to look**, **how to test an answer**, and **how to ask a precise question**. This guide gives you a practical method.

------------------------------------------------------------------------

# The course cheat sheet

A **course cheat sheet** is available to support you throughout the term. It brings together:

- The main functions and commands in R and tidyverse,
- Practical examples for RStudio, GitHub and Quarto,
- Useful reminders for cleaning, visualizing and modeling data.

You can open it from the class supports page and keep it nearby while working on adventures, exercises and challenges.

------------------------------------------------------------------------

# STT-1100 Companion: your course assistant

The course includes a **course assistant in Microsoft Copilot**: [STT-1100 Companion](https://m365.cloud.microsoft/chat/?titleId=T_fea5f247-af25-18a7-a1db-70ab2ca99014&source=embedded-builder)

> It is designed around the course objectives, modules, challenges and packages used in STT-1100, including `UlavalSSD`. You can ask course-specific questions such as:
>
> - *“How to import a `.csv` file with `readr`?”*
> - *“How to make a graph with `ggplot2` for a numeric variable?”*
> - *“What are the best practices for writing a reproducible report with Quarto?”*
> - *“Here are my instructions, minimal code and full error message. What is the likely cause and what test should I run to check?”*

Important: it does not replace critical thinking. Treat its answers as hypotheses to test, especially when code, interpretations or submissions are involved.

------------------------------------------------------------------------

# Where to look for help?

## Built-in help in RStudio

- Type `?function` or `help(function)` in the console.
- Use RStudio’s **Help** tab to navigate the documentation.
- Type `example(function)` to get a ready-made example.
- Also test the `args(function)` function to see the expected arguments.

## Search the web

Good searches use specific terms: the package name, the function name, the task and the error message.

> **TIP:**
>
> **Formulate useful searches:**
>
> - Too vague: `it doesn't work with ggplot`
> - Better: `ggplot2 add color by group in scatterplot`
>
> **Recommended sites:**
>
> - [Stack Overflow](https://stackoverflow.com)
> - [Posit Community](https://forum.posit.co/)
> - [GitHub](https://github.com/search?q=your+error+message)
> - [Google](https://www.google.com), for example “r ggplot histogram group by color”

------------------------------------------------------------------------

# Course Resources

## Recommended books and guides

- [**R for Data Science** (2nd ed.)](https://r4ds.hadley.nz/)
  - A practical guide to the tidyverse, scripts, graphics and communication.
- [**The Tidyverse Style Guide**](https://style.tidyverse.org/)
  - Guidance for writing clear and readable R code.
- [**Introduction to Modern Statistics**](https://openintrostat.github.io/ims/)
  - A complementary reference on visualization, modeling and modern statistics.
- The **Quarto adventures (.qmd)** help you progress step by step. Return to them when you get stuck.

## Translate and understand key concepts

If English slows you down:

- Use [**DeepL**](https://www.deepl.com/translator) to translate explanations or error messages.
- The **Google Chrome** browser offers **automatic translation of pages**.
- Do not hesitate to **ask STT-1100 Companion to rephrase or translate** passages.

The concepts remain the same from one language to another. The important thing is to understand the ideas behind the commands.

------------------------------------------------------------------------

# Ask for help effectively

## Before asking your question

1.  Have you read the entire error message?
2.  Have you tried searching with keywords?
3.  Can you isolate the problem in a simple example?

## Ask a good question (to [STT-1100 Companion](https://m365.cloud.microsoft/chat/?titleId=T_fea5f247-af25-18a7-a1db-70ab2ca99014&source=embedded-builder), to an assistant or on the forum)

- Be specific: indicate the **minimal** code that causes the error.
- Copy the **full error message**.
- Describe what you wanted to do and what is happening.
- Ask for a concrete check: which line to test, which variable to inspect, or which Quarto render to produce.

> **NOTE:**
>
> **Example:**
>
> > I wanted to filter the data for penguins with a beak longer than 40mm.
> > Here is the code:
> > `penguins %>% filter(bill_length_mm > 40)`
> > But I get the following error:
> > `object 'bill_length_mm' not found`

------------------------------------------------------------------------

# Don’t get stuck alone!

- **Write to the course forum.**
- **Work in pairs or small groups.**
- **Ask your question in class or to the teaching assistant.**
- **Use STT-1100 Companion wisely** by asking what to verify, then testing the answer yourself.

------------------------------------------------------------------------

# Bonus: reflexes to adopt

- Search for information yourself first.
- Document what you learn in personal notes or a `.qmd` file.
- Ask questions when you are stuck.
- Learn from your mistakes and from other students’ mistakes.

------------------------------------------------------------------------

> *Strong data scientists are not people who know every answer. They are people who know how to ask better questions.*

# Request feedback on your work

Start with your own attempt and provide the instructions, relevant criterion and difficulty. Ask for one strength, at most two improvements and a concrete check. Make your own correction, then return with the test result.

The [AI and help page](../ia.llms.md#feedback-cycle) describes this process with or without AI. It provides [requests to adapt](../ia.llms.md#feedback-prompts) and an [optional tracking worksheet](../ia.llms.md#feedback-trace). For a request to the teaching team, supply the same information and explain what you still do not understand.
