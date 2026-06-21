# LLM Evaluation
- LLM Evals are systematic, repeatable tests used to judge an LLM or LLM-powered system against a clear criteria.

### 1. Systematic:
- It is a `datasets`, E.g. 100 real student doubts for a campusx course assistant.
- It should not be random prompting.
- Instead of asking 5 questions casually and saying "looks good", we create planned test cases.

### 2. Repeatable:
- The same eval should be runnable again.
- If we change the prompt, model, retriever, chunking strategy or system instruction, we should be able to run the same test again and compare results.

### 3. Clear Criteria:
- we must define what good means.

- E.g. for a campusx course assistant:
    - correct
    - simple explaination
    - grounded in course content
    - safe and policy-compliant

#### NOTE:
- An Eval is not just a metric. An eval is the complete testing setup
- It includes:
    - what are we evaluating
    - what does good mean
    - what test cases are we using
    - how are we judging the output
    - when are we running it
    - which tool are we using

- we are talking about the complete process of testing an LLM-powered system in a structured way.
- The goal is not just to get a score. The goal is to answer practical questions like:
    - can the model be used for a particular application
    - is this system good enough to ship
    - did prompt version 2 improve over prompt 1
    - is the RAG answer grounded in the retrieved context
    - is the agent completing the task correctly
    - is the chatbot safe for real users
    - is the latency under control
    
### Types of LLM Evals:
- Model evals (LLM evaluate)
- Application evals (LLM based application)

### 1. Model Evals:
- Model evals evaluate the model itself. The main idea is to test and evaluate the capabilities of a model.
- Important capabilities includes:
    - Reasoning
    - Knowledge
    - Maths
    - Coding
    - Instruction Following
    - Long context
    - Multimodel understanding
    - Tool use

- Model capabilities are evaluated using Benchmarks.

### 2. Application Evals:
- Application evals assess the behaviour and performance of an LLM-powered application, whether at the level of the entire system or a specific component within it.


