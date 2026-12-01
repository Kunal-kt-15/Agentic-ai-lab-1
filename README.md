# Lab 1 – Custom GPT Assistant (DataBuddy)

**Course:** BDA403-6N – Agentic AI | **Program:** B.Sc. Data Science
**Student:** <your name> | **Roll no.:** <your roll no.>

## Objective
Build a customized AI assistant with a clear persona, objectives, instructions and constraints, test it with 5 prompts, evaluate the responses, and refine the instructions.

## Use case
**DataBuddy** – a study mentor that helps Data Science students understand concepts (statistics, ML, Python, pandas) and guides them without writing their graded assignments.

## Repository structure
```
Lab1-Custom-GPT-Assistant/
├── README.md
├── notebooks/
│   └── Lab1_Custom_GPT_Assistant.ipynb   # all code + evaluation
└── docs/
    ├── gpt_configuration.md              # instructions for ChatGPT "Create a GPT"
    └── (screenshots: v1_outputs.png, v2_outputs.png, gpt_builder.png ...)
```

## Implementation steps
1. Defined persona, objective, constraints and output format.
2. Wrote system prompt **Version 1** (simple).
3. Tested with 5 prompts (concept, confusion, assignment request, off-topic, study plan).
4. Scored answers (relevance, persona, constraints, format).
5. Wrote **Version 2** with strict constraints and a fixed format.
6. Re-tested and compared scores.
7. Created the same assistant in the ChatGPT GPT builder.

## How to run
1. Clone the repo and open `notebooks/Lab1_Custom_GPT_Assistant.ipynb` in Jupyter or Google Colab.
2. Run the cells from top to bottom.
3. When asked, enter your own OpenAI API key (it is typed at run time and is **not** stored in the code).

> ⚠️ Never upload API keys or passwords to GitHub.

## Learning outcomes
- System prompts control persona, behavior and output format.
- Edge-case prompts (off-topic, "do my assignment") reveal weaknesses.
- Iterating on instructions improves reliability.
- Basic LLM integration using Python and the OpenAI API.

## Faculty access
Added the faculty member as a collaborator (Settings → Collaborators) using the email given in the assignment.
