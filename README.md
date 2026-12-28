# Introduction to Generative AI: Course Homework and Final Project

Homework and final project from the course **Introduction to Generative AI**. Each assignment shows my prompts, the AI output, and my own evaluation, judgment and reflection. The work moves from *how AI learns*, to *choosing the right approach* (prompt engineering, RAG or fine-tuning), to *building and refining prompts* for text and images.

## Work at a glance

| Assignment | Topic | What I did | File |
|---|---|---|---|
| Homework 1 | Thinking About How AI Learns | Watched the video "How does artificial intelligence learn?" (Briana Brownell), asked one question, challenged one claim and connected the video to the Quick, Draw! class activity | [Homework 1 (PDF)](Homework_01_Uzma.Ejaz.pdf) |
| Homework 2.1 | RAG, Fine-Tuning & Prompt Engineering | Explained the three approaches in my own words and chose the best one for five real-world scenarios, with reasoning | [Homework 2.1 (PDF)](Homework%202.1_Uzma.Ejaz.pdf) |
| Homework 2.2 | Prompt Engineering: Build It in Layers | Improved a photosynthesis prompt with a five-point checklist, compared the two answers and refined the result with a follow-up prompt (Gemini) | [Homework 2.2 (PDF)](Homework%202.2_Uzma.EJaz.pdf) |
| Final Project | Prompt, Evaluate, Refine | Scenario E (Food Challenge): wrote a strong text prompt, evaluated and refined Gemini's meal plan, then transferred the skill to image generation and compared image results across AI platforms | [Final Project (PDF)](Final_Project_Uzma.Ejaz.pdf) |

## What each assignment covers

**Homework 1: How AI learns.** My question was how an AI decides which patterns matter and which are only coincidences, because thousands of patient profiles can contain both. The claim I questioned was that AI can learn useful patterns without direct human guidance; I would want evidence that the patterns predict well on *new* patient data, not only on the original data. In Quick, Draw! the neural network sometimes guessed my drawing and sometimes did not, which showed me that AI makes a *prediction* from what it has learned and does not "know" what an object is.

**Homework 2.1: Choosing the right approach.** For each scenario I picked one approach and explained why:

| Scenario | Best approach |
|---|---|
| A. Email to a supervisor that sounds too casual and is too long | Prompt engineering |
| B. College assistant for current courses, deadlines, tuition and policies | RAG |
| C. Company wants answers in its own communication style and terminology | Fine-tuning |
| D. Report summaries focus on the wrong details | Prompt engineering |
| E. Law firm assistant that needs newly issued court decisions and changed regulations | RAG |

My rule of thumb: use a better prompt when the instruction is the problem, RAG when the information changes, and fine-tuning when the AI must consistently follow a style or one type of task.

**Homework 2.2: Build a prompt in layers.** I started with a simple photosynthesis prompt, then rewrote it using a checklist of five elements: Task, Context, Audience, Details and Success Check. I compared the two answers (the improved one was clearer about stages and where they happen, and used simpler language plus an example). Then I found one weakness, too little detail on the light-dependent reactions and the Calvin cycle, and fixed it with a short follow-up prompt. The file includes the screenshots of the three AI conversations as evidence.

**Final Project: Prompt, Evaluate, Refine (Scenario E: Food Challenge).**
- *Part 1, text prompt:* a Mexican Night dinner plan for four friends, one of them vegetarian, with a $60 budget. My prompt used 7 of the 9 elements of a strong prompt (Task, Context, Details, Constraints, Audience, Tone/Style and Format).
- *Part 2, evaluate and refine:* Gemini's first plan stayed within budget (about $46) and had a clear menu. Two weaknesses: no distinct vegetarian main dish and no creative element. My revised prompt asked for chicken and black bean tacos plus a creative idea; the improved plan came to $54 and added a DIY taco bar.
- *Part 3, image prompt:* I turned the dinner into an image prompt. In the first image the chicken and vegetarian tacos were not shown on separate, clearly visible platters, so I revised the prompt and generated a final image with two distinct platters.
- *Part 4, platform comparison:* I compared images from two AI platforms and chose Gemini (Imagen) for structured food presentation because it kept the chicken and vegetarian main dishes separate.
- *Reflection:* detailed structure (context, constraints, format) makes a big difference; the first AI answer is almost never perfect, so I now check the output against my original requirements and send a follow-up prompt before using it.

## Skills practiced
Understanding how machine learning finds patterns, questioning AI claims, choosing between prompt engineering, RAG and fine-tuning, writing structured prompts, evaluating AI output against requirements, iterating with follow-up prompts, image prompt writing, and comparing AI platforms.

## Tools used
Gemini (text and image generation) and the Quick, Draw! class activity.

## Repository files
```
Intro-to-Generative-AI-Course/
├── README.md
├── LICENSE
├── Homework_01_Uzma.Ejaz.pdf
├── Homework 2.1_Uzma.Ejaz.pdf
├── Homework 2.2_Uzma.EJaz.pdf
└── Final_Project_Uzma.Ejaz.pdf
```

## License
All rights reserved, see [LICENSE](LICENSE). Course materials and assignment prompts belong to the course.

*Author: Uzma Ejaz.*
