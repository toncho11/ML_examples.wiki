### LLM are often used for:

Dialogs:
* task-oriented dialog
* conversational question answering
* open domain dialog

NLP tasks:
* sentence classification
* named entity recognition

### What is NLU?
The goal of NLU (Natural Language Understanding) is to extract structured information from user messages. This usually includes the user's intent and any entities their message contains.

### What is PLM?
PLM stands for pre-trained language models

### What is pre-training

One way is called MLM (**Masked Language Model**) used by bi-directional models like BERT, in which a certain percentage of words in the training set are masked, and the task of the model is to predict these missing words. Note that in this task, the model can see the words preceding as well as succeeding the missing word and thats why its called bi-directional. For pre-training BERT, another task called Next Sentence Prediction (NSP) was also used, but researchers have found its utility to be marginal and MLM being good enough for all practical purposes.

There are other kinds of models called **auto-regressive** (eg. GPT), which are uni-directional and they are trained to predict the next word without seeing the succeeding ones. This is because these auto-regressive models are specifically designed for better language generation, which makes it necessary for the model to be pre-trained in a uni-directional manner.

* BERT with a few hundred million parameters
* GPT-like models which have several billion parameters
