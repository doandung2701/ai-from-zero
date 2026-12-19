# AI From Zero

Learning AI engineering from zero, one day at a time. 84 days, one lesson, one exercise and one short video a day.

![Progress](https://img.shields.io/badge/progress-Day%200%2F84-22D3EE)

- **YouTube:** [@aifromzero](https://www.youtube.com/@aifromzerovn) (daily Shorts `Day N/84`, weekly recap every Sunday)
- **Learning log:** [LEARNING_LOG.md](LEARNING_LOG.md)

## What this repo is

A public, day-by-day record of going from no AI background to building and shipping AI applications. Every day has its own folder with the notes, the code and a short check that proves the day is done. Nothing is polished after the fact: mistakes stay in, with what fixed them.

## How each day works

| Part | What it holds |
|---|---|
| **Learn** | One idea, written up in my own words in the day's `README.md` |
| **Resources** | What I read or watched, with the part and minutes |
| **Exercise** | Numbered steps, coded in the day's folder |
| **Pass check** | Checks anyone can run or verify. The day counts as done only when all of them pass |
| **Video** | The day's Short, linked from the day's README |

Weekdays are lessons, Saturdays are a bigger lab that joins the week together, and Sundays are a review.

## Repo layout

```text
ai-from-zero/
├── README.md
├── LEARNING_LOG.md        # one entry per day: what I learned, what broke, the result
├── requirements.txt       # shared Python dependencies
├── days/
│   ├── day-00/            # setup and the plan
│   ├── day-01/
│   │   ├── README.md      # learn, resources, exercise, pass check, video link
│   │   ├── notebook.ipynb
│   │   └── check.py       # the pass check, where it can be automated
│   ├── ...
│   └── day-84/
└── capstone/              # the final project, Week 12
```

## Run it locally

```bash
git clone https://github.com/<your-username>/ai-from-zero.git
cd ai-from-zero
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python days/day-01/check.py   # run a day's pass check
```

Python 3.11 or newer. Days that need extra packages or API keys say so in their own README. Keys go in a local `.env` file, which is never committed.

## The 4 phases

| Phase | Weeks | Goal |
|---|---|---|
| 1. How machines learn | 1 to 3 | Train a classic ML model, measure it honestly and serve it from an API |
| 2. Deep learning and LLMs | 4 to 6 | Build neural networks from scratch and understand how language models work |
| 3. Building AI apps | 7 to 9 | Ship search, RAG and agents on top of LLM APIs |
| 4. Production and career | 10 to 12 | Evals, tracing, safety, fine-tuning, serving and a deployed capstone |

## Progress

Tick a day only when its pass check passes.

- [ ] [Day 0](days/day-00/) · Setup and the plan

### Phase 1: How machines learn

**Week 1: Data and your first model**

- [ ] [Day 1](days/day-01/) · What AI, ML, deep learning and LLMs actually are
- [ ] [Day 2](days/day-02/) · Thinking in arrays with NumPy
- [ ] [Day 3](days/day-03/) · Loading and cleaning data with pandas
- [ ] [Day 4](days/day-04/) · Looking at data with charts
- [ ] [Day 5](days/day-05/) · Your first model, by hand
- [ ] [Day 6](days/day-06/) · Data to prediction, end to end (lab)
- [ ] [Day 7](days/day-07/) · Week 1 recap

**Week 2: The math behind learning, by intuition**

- [ ] [Day 8](days/day-08/) · Vectors and similarity
- [ ] [Day 9](days/day-09/) · Matrices as transformations
- [ ] [Day 10](days/day-10/) · Slopes and gradient descent
- [ ] [Day 11](days/day-11/) · Linear regression from scratch
- [ ] [Day 12](days/day-12/) · Probability for ML
- [ ] [Day 13](days/day-13/) · Classification from scratch vs scikit-learn (lab)
- [ ] [Day 14](days/day-14/) · Week 2 recap

**Week 3: Classic machine learning**

- [ ] [Day 15](days/day-15/) · Train, test and overfitting
- [ ] [Day 16](days/day-16/) · Decision trees
- [ ] [Day 17](days/day-17/) · Metrics that matter
- [ ] [Day 18](days/day-18/) · Features and pipelines
- [ ] [Day 19](days/day-19/) · Ensembles: random forests and gradient boosting
- [ ] [Day 20](days/day-20/) · A fraud classifier behind an API (lab)
- [ ] [Day 21](days/day-21/) · Phase 1 checkpoint

### Phase 2: Deep learning and LLMs

**Week 4: Neural networks from scratch**

- [ ] [Day 22](days/day-22/) · The neuron and XOR
- [ ] [Day 23](days/day-23/) · Backpropagation by hand (micrograd)
- [ ] [Day 24](days/day-24/) · PyTorch basics
- [ ] [Day 25](days/day-25/) · The training loop on MNIST
- [ ] [Day 26](days/day-26/) · Training dynamics: break it three ways
- [ ] [Day 27](days/day-27/) · A CNN image classifier with a demo (lab)
- [ ] [Day 28](days/day-28/) · Week 4 review

**Week 5: How language models work**

- [ ] [Day 29](days/day-29/) · Tokens
- [ ] [Day 30](days/day-30/) · Embeddings
- [ ] [Day 31](days/day-31/) · A bigram language model on Vietnamese names
- [ ] [Day 32](days/day-32/) · Attention
- [ ] [Day 33](days/day-33/) · The transformer and sampling
- [ ] [Day 34](days/day-34/) · Train a tiny GPT on Vietnamese poems (lab)
- [ ] [Day 35](days/day-35/) · Week 5 review

**Week 6: Building with LLM APIs**

- [ ] [Day 36](days/day-36/) · Your first Claude API call and its cost
- [ ] [Day 37](days/day-37/) · Prompt engineering with tests
- [ ] [Day 38](days/day-38/) · Structured output with Pydantic
- [ ] [Day 39](days/day-39/) · Reliability: errors, streaming, caching
- [ ] [Day 40](days/day-40/) · Local models with Ollama
- [ ] [Day 41](days/day-41/) · Smart document extractor (lab)
- [ ] [Day 42](days/day-42/) · Phase 2 checkpoint

### Phase 3: Building AI apps

**Week 7: Search with embeddings**

- [ ] [Day 43](days/day-43/) · Semantic search over 500 documents
- [ ] [Day 44](days/day-44/) · pgvector in PostgreSQL
- [ ] [Day 45](days/day-45/) · Chunking three ways
- [ ] [Day 46](days/day-46/) · Hybrid search and reranking
- [ ] [Day 47](days/day-47/) · Measuring search: recall@k and MRR
- [ ] [Day 48](days/day-48/) · A search service (lab)
- [ ] [Day 49](days/day-49/) · Week 7 review

**Week 8: RAG, answers from your own documents**

- [ ] [Day 50](days/day-50/) · RAG end to end
- [ ] [Day 51](days/day-51/) · Citations and saying "I don't know"
- [ ] [Day 52](days/day-52/) · Better retrieval
- [ ] [Day 53](days/day-53/) · RAG evaluation with a golden set
- [ ] [Day 54](days/day-54/) · Ingestion with Kafka
- [ ] [Day 55](days/day-55/) · Production RAG service (lab)
- [ ] [Day 56](days/day-56/) · Week 8 review

**Week 9: Tools and agents**

- [ ] [Day 57](days/day-57/) · Tool use
- [ ] [Day 58](days/day-58/) · An agent loop from scratch
- [ ] [Day 59](days/day-59/) · Workflows vs agents
- [ ] [Day 60](days/day-60/) · An MCP server for your RAG search
- [ ] [Day 61](days/day-61/) · LangGraph and human approval
- [ ] [Day 62](days/day-62/) · A research agent (lab)
- [ ] [Day 63](days/day-63/) · Phase 3 checkpoint and capstone pick

### Phase 4: Production and career

**Week 10: Evals, observability and safety**

- [ ] [Day 64](days/day-64/) · The evals mindset: read 50 outputs
- [ ] [Day 65](days/day-65/) · LLM-as-judge
- [ ] [Day 66](days/day-66/) · Tracing with Langfuse
- [ ] [Day 67](days/day-67/) · Prompt injection: attack your own app
- [ ] [Day 68](days/day-68/) · Caching and model routing with Redis
- [ ] [Day 69](days/day-69/) · An eval gate in CI (lab)
- [ ] [Day 70](days/day-70/) · Week 10 review

**Week 11: Fine-tuning and serving models**

- [ ] [Day 71](days/day-71/) · Prompt vs RAG vs fine-tune
- [ ] [Day 72](days/day-72/) · LoRA and QLoRA on a free GPU
- [ ] [Day 73](days/day-73/) · Compare base, fine-tuned and API
- [ ] [Day 74](days/day-74/) · Serving models: GGUF, Ollama, vLLM
- [ ] [Day 75](days/day-75/) · An LLM gateway with failover
- [ ] [Day 76](days/day-76/) · A fine-tuned model service and a build-vs-buy note (lab)
- [ ] [Day 77](days/day-77/) · Capstone design (review)

**Week 12: Capstone**

- [ ] [Day 78](days/day-78/) · Capstone skeleton
- [ ] [Day 79](days/day-79/) · Core AI feature
- [ ] [Day 80](days/day-80/) · Agent features and MCP
- [ ] [Day 81](days/day-81/) · Evals, tracing and safety
- [ ] [Day 82](days/day-82/) · Deploy (lab)
- [ ] [Day 83](days/day-83/) · Write-up, CV and mock interview
- [ ] [Day 84](days/day-84/) · Final retro (review)

## Daily README template

Copy this into each new `days/day-NN/README.md`.

```markdown
# Day N/84 · <topic>

## Learn
<the one idea, in a few sentences>

## Resources
- <title> (<part>, <minutes>)

## Exercise
1. ...

## Pass check
- [ ] <check anyone can verify>

## Result
<the number, chart or output that proves it>

## Video
<link to the Short>
```

## Follow along

If you are learning AI engineering too, fork the repo, start at Day 1 and keep your own log. Issues with questions or corrections are welcome.

## License

Code is released under the [MIT License](LICENSE). Notes and write-ups are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Course material, papers and videos linked from the daily READMEs belong to their authors.
