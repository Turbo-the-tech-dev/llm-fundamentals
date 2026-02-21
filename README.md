# 🧠 LLM Fundamentals

> "One word at a time. Next word prediction. Grammar, facts, reasoning style."

Understanding Large Language Models (LLMs): how they predict the next word, learn grammar and facts, develop reasoning styles, and generate text one token at a time.

---

## 📁 Directory Structure

```
llm-fundamentals/
├── next-word-prediction/     # Core mechanism
│   ├── prediction-engine/    # How prediction works
│   ├── probability-distributions/  # Choosing words
│   ├── vocabulary/           # Token space
│   └── tokenization/         # Breaking text into tokens
├── grammar/                   # Learned structure
├── facts/                     # Knowledge storage
├── reasoning-style/           # How LLMs think
├── one-word-at-a-time/       # Sequential generation
├── classifications/           # Categorization tasks
│   ├── existing-data/        # Working with known data
│   ├── categorization/       # Sorting into classes
│   └── labeling/             # Adding labels
└── llms/                     # LLM overview
```

---

## 🔮 Next Word Prediction Engine

### The Core Mechanism

```
┌─────────────────────────────────────────────────────────────┐
│  HOW LLMS GENERATE TEXT                                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Input: "The cat sat on the"                                │
│                                                             │
│  Model predicts probabilities:                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │ "mat"      → 35%                                   │     │
│  │ "floor"    → 25%                                   │     │
│  │ "couch"    → 15%                                   │     │
│  │ "chair"    → 10%                                   │     │
│  │ "table"    → 8%                                    │     │
│  │ ...thousands more options...                       │     │
│  └────────────────────────────────────────────────────┘     │
│                                                             │
│  Selected: "mat" (highest probability)                      │
│                                                             │
│  New input: "The cat sat on the mat"                        │
│  Repeat...                                                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### The Prediction Process

```
Step-by-Step Generation:

1. Input text is tokenized (broken into pieces)
2. Tokens converted to numerical embeddings
3. Model processes through neural network layers
4. Output layer produces probability distribution
5. Next token selected (sampling or argmax)
6. Loop back to step 1 with new text

Each cycle: ~10-100 milliseconds
Result: Fluent, coherent text generation
```

---

## 📊 Probability Distributions

### How LLMs Choose Words

```
┌─────────────────────────────────────────────────────────────┐
│  SAMPLING STRATEGIES                                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Greedy (Argmax):                                           │
│  • Always pick highest probability                          │
│  • Pros: Consistent, predictable                            │
│  • Cons: Repetitive, boring                                 │
│                                                             │
│  Temperature Sampling:                                      │
│  • Adjust randomness with "temperature"                     │
│  • Low temp (0.2): More focused, deterministic              │
│  • High temp (0.8): More creative, random                   │
│                                                             │
│  Top-k Sampling:                                            │
│  • Pick from top k options only                             │
│  • Prevents weird outliers                                  │
│                                                             │
│  Top-p (Nucleus) Sampling:                                  │
│  • Pick from smallest set with cumulative prob ≥ p          │
│  • Adapts to situation                                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔤 Tokenization

### Breaking Text Into Pieces

```
┌─────────────────────────────────────────────────────────────┐
│  TOKENIZATION EXAMPLE                                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Input: "Generative AI is amazing!"                         │
│                                                             │
│  Tokens: ["Gener", "ative", " AI", " is", " amaz", "ing", "!"]
│                                                             │
│  Token IDs: [1234, 5678, 901, 234, 567, 890, 123]           │
│                                                             │
│  Why tokens?                                                │
│  • Handles unknown words                                    │
│  • Efficient vocabulary (~50k tokens vs 500k words)         │
│  • Works across languages                                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Common Tokenizers

| Tokenizer | Used By | Vocabulary |
|-----------|---------|------------|
| BPE | GPT models | ~50k tokens |
| WordPiece | BERT | ~30k tokens |
| SentencePiece | T5, LLaMA | ~32k tokens |
| Unigram | Modern models | ~32k tokens |

---

## 📚 Grammar: Learned Structure

### How LLMs Learn Grammar

```
┌─────────────────────────────────────────────────────────────┐
│  GRAMMAR ACQUISITION                                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  LLMs are NOT explicitly taught grammar rules               │
│                                                             │
│  Instead, they learn patterns from data:                    │
│                                                             │
│  Sees in training:                                          │
│  • "The cat runs" (correct) - millions of times             │
│  • "The cat run" (incorrect) - rarely                       │
│  • "The cats run" (correct) - millions of times             │
│                                                             │
│  Learns statistical patterns:                               │
│  • Singular subject + singular verb = high probability      │
│  • Plural subject + plural verb = high probability          │
│                                                             │
│  Result: Grammatically correct output                       │
│  (without knowing "grammar rules" explicitly)               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🧠 Facts: Knowledge Storage

### Where Do LLMs Store Facts?

```
┌─────────────────────────────────────────────────────────────┐
│  KNOWLEDGE IN LLMS                                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Training Data:                                             │
│  • Books, websites, Wikipedia                               │
│  • Code repositories                                        │
│  • News articles                                            │
│  • Scientific papers                                        │
│                                                             │
│  Knowledge is distributed across weights:                   │
│  • Not stored as database entries                           │
│  • Patterns in neural network connections                   │
│  • "Paris is capital of France" = activation pattern        │
│                                                             │
│  Limitations:                                               │
│  • Knowledge cutoff (training end date)                     │
│  • Can't look up new facts                                  │
│  • May hallucinate (make up facts)                          │
│  • No access to private data                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🤔 Reasoning Style

### How LLMs "Think"

```
┌─────────────────────────────────────────────────────────────┐
│  REASONING IN LLMS                                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Chain of Thought:                                          │
│  • "Let's think step by step" improves reasoning            │
│  • Model shows its work                                     │
│  • More accurate on complex problems                        │
│                                                             │
│  Types of Reasoning:                                        │
│  • Deductive: General → Specific                            │
│  • Inductive: Specific → General                            │
│  • Abductive: Best explanation                              │
│                                                             │
│  Prompting for Better Reasoning:                            │
│  • Give examples (few-shot)                                 │
│  • Ask for step-by-step                                     │
│  • Provide context                                          │
│  • Specify format                                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔢 One Word at a Time

### Sequential Generation

```
┌─────────────────────────────────────────────────────────────┐
│  AUTOREGRESSIVE GENERATION                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  LLMs generate text ONE TOKEN at a time                     │
│                                                             │
│  Time step 1: "The"                                         │
│  Time step 2: "The cat"                                     │
│  Time step 3: "The cat sat"                                 │
│  Time step 4: "The cat sat on"                              │
│  Time step 5: "The cat sat on the"                          │
│  Time step 6: "The cat sat on the mat"                      │
│                                                             │
│  Why sequential?                                            │
│  • Each word depends on previous words                      │
│  • Can't generate word 10 without words 1-9                 │
│  • Limits speed (can't parallelize generation)              │
│                                                             │
│  Newer approaches:                                          │
│  • Speculative decoding (draft + verify)                    │
│  • Non-autoregressive models (research)                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📋 Classifications with Existing Data

### Using LLMs for Classification

```
┌─────────────────────────────────────────────────────────────┐
│  CLASSIFICATION TASKS                                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Input: Existing data (text, documents, reviews)            │
│                                                             │
│  Task: Categorize into predefined classes                   │
│                                                             │
│  Examples:                                                  │
│  ┌──────────────────┬─────────────────────────────┐        │
│  │ Input            │ Output                      │        │
│  ├──────────────────┼─────────────────────────────┤        │
│  │ "Great product!" │ Positive sentiment          │        │
│  │ "Terrible service"│ Negative sentiment         │        │
│  │ "It's okay"      │ Neutral sentiment           │        │
│  └──────────────────┴─────────────────────────────┘        │
│                                                             │
│  Prompt:                                                    │
│  "Classify this review as Positive, Negative, or Neutral:   │
│   [review text]"                                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🏷️ Labeling Tasks

### Adding Labels to Data

```
┌─────────────────────────────────────────────────────────────┐
│  LABELING WORKFLOW                                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Unlabeled Data → LLM → Labeled Data                        │
│                                                             │
│  Example: Named Entity Recognition                          │
│                                                             │
│  Input: "Apple was founded by Steve Jobs in Cupertino"      │
│                                                             │
│  Output:                                                    │
│  • Apple → ORGANIZATION                                     │
│  • Steve Jobs → PERSON                                      │
│  • Cupertino → LOCATION                                     │
│                                                             │
│  Use Cases:                                                 │
│  • Data annotation for ML training                          │
│  • Content categorization                                   │
│  • Information extraction                                   │
│  • Document tagging                                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Production Roadmap

| Phase | Task | Deliverable | Timeline |
|-------|------|-------------|----------|
| 1 | Understand LLMs | Next word prediction | Week 1 |
| 2 | Tokenization | Token analysis tools | Week 2 |
| 3 | Prompting | Effective prompts | Week 3-4 |
| 4 | Applications | Classification, labeling | Week 5-6 |
| 5 | Optimization | Cost, latency reduction | Week 7-8 |

---

## 📚 Key Concepts Summary

```
┌─────────────────────────────────────────────────────────────┐
│  LLM FUNDAMENTALS CHEAT SHEET                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Core Mechanism: Next word prediction                       │
│  Generation: One token at a time (autoregressive)           │
│  Grammar: Learned from patterns, not rules                  │
│  Facts: Stored in weights, not database                     │
│  Reasoning: Improved with chain of thought                  │
│                                                             │
│  Sampling:                                                  │
│  • Greedy: Highest probability                              │
│  • Temperature: Control randomness                          │
│  • Top-k/Top-p: Smart sampling                              │
│                                                             │
│  Applications:                                              │
│  • Text generation                                          │
│  • Classification                                           │
│  • Labeling                                                 │
│  • Translation                                              │
│  • Question answering                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

*"LLMs generate text one word at a time, predicting the next token based on all previous tokens, learning grammar and facts from patterns in data."*
