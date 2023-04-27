# Models

* [cohere](https://dashboard.cohere.ai/playground/generate) API - trial / paid
   * it provides straight forward context stuffing / few shot learning
   * no model download
* OpneAI provides Python API for GPT3 - trail / paid
   * [example code for fine-tuning](https://github.com/toncho11/ML_examples/blob/main/Transformers/OpenAI/FineTuneGPT3.py)
   * no model download
* GODEL - downloadable and usable with Hugging Face
* LLaMA 65 billion model from Meta AI
   * LLaMA is a series of large language models from 7B to 65B parameters, trained by Meta AI. They train for longer on more data and show that something like gpt-3 can be outperformed by significantly smaller models when trained like this.
   * downloadable
   * an auto-regressive language model
   * [how to use with Hugging Face](https://huggingface.co/docs/transformers/main/model_doc/llama)
     * download the [model weights and tokenizer](https://docs.google.com/forms/d/e/1FAIpQLSfqNECQnMkycAp2jP4Z9TFX0cGR4uf7b_fBxjY_OjhJILlKGA/viewform)
     * then you need to convert them to Huggign Face's own format with a script
   * [chat bot example](https://github.com/nebuly-ai/nebullvm/tree/main/apps/accelerate/chatllama)
     * [LLaMA model](https://github.com/facebookresearch/llama)
     * download the [model weights and tokenizer](https://docs.google.com/forms/d/e/1FAIpQLSfqNECQnMkycAp2jP4Z9TFX0cGR4uf7b_fBxjY_OjhJILlKGA/viewform)
   * Using C++ [code](https://github.com/ggerganov/llama.cpp)
     * you need the original LLaMA model weights
* LLaMA Alpaca - uses the LLAMA model but fine tuned with different weights
   * Good [video](https://www.youtube.com/watch?v=OLg2BKhwaSc&t=6s&ab_channel=GaryExplains)
   * Stanford Alpaca team managed to come up with a state-of-the-art instruct model by fine-tuning LLaMA on a fairly small dataset (that was actually produced programatically by GPT-3)
     * [Stanford Alpaca](https://github.com/tatsu-lab/stanford_alpaca) - code and documentation to train Stanford's Alpaca models, and generate the data
   * C++ [code](https://github.com/antimatter15/alpaca.cpp)
     * [model and weights for Alpaca](https://github.com/antimatter15/alpaca.cpp/releases/tag/81bd894)  
     * runs on CPU only, requires 4GB of RAM and it compiles on Windows as well 
   * Alpaca-LoRA - is a 7B-parameter LLaMA model finetuned to follow instructions. It is trained on the [Stanford Alpaca](https://github.com/tatsu-lab/stanford_alpaca) dataset and makes use of the Huggingface LLaMA implementation. 
     * article [LORA: LOW-RANK ADAPTATION OF LARGE LANGUAGE MODELS](https://arxiv.org/pdf/2106.09685.pdf)
     * Chat bot service with [Alpaca-LoRA](https://github.com/deep-diver/Alpaca-LoRA-Serve)
* GPT-Neo 2.7B - a transformer model designed using [EleutherAI](https://www.eleuther.ai/)'s replication of the GPT-3 architecture. The model [is available on HuggingFace](https://huggingface.co/EleutherAI/gpt-neo-2.7B). Although it can be used for different tasks, the model is best at what it was pretrained for, which is generating texts from a prompt.
* [GPT-J](https://huggingface.co/EleutherAI/gpt-j-6B) - a good example of a very capable model that only works correctly with few-shot learning. GPT-J 6B was trained on [the Pile](https://pile.eleuther.ai/), a large-scale curated dataset created by [EleutherAI](https://www.eleuther.ai/).
  * [Chat bot with GPT-J](https://github.com/machaao/gpt-j-chatbot) - although it runs on your local machine it still requires an API key from MessengerX.io
  * [An Instruct Version Of GPT-J Using Stanford Alpaca's Dataset](https://nlpcloud.com/instruct-version-of-gpt-j-using-stanford-alpaca-dataset.html) has been produced by NLP Cloud. The model is heavy and standard laptop might not be enough to run it.
    * [Available on Hugging Face](https://huggingface.co/nlpcloud/instruct-gpt-j-fp16)
* DOLLY - Databricks’ Dolly is a large language model that fine-tuned the ([GPT-J](https://huggingface.co/EleutherAI/gpt-j-6B)) on a focused corpus of 50k records ([Stanford Alpaca](https://crfm.stanford.edu/2023/03/13/alpaca.html)) and produced high quality instruction following behavior not characteristic of the foundation model on which it is based.
  * [6B version on Hugging Face](https://huggingface.co/databricks/dolly-v1-6b)
* GPT4ALL 
  * [paper](https://s3.amazonaws.com/static.nomic.ai/gpt4all/2023_GPT4All_Technical_Report.pdf)
  * [code](https://github.com/nomic-ai/gpt4all) - Demo, data and code to train an assistant-style large language model with ~800k GPT-3.5-Turbo Generations based on LLaMa
* [Vicuna-13B](https://vicuna.lmsys.org/) - an open-source chatbot trained by fine-tuning LLaMA on user-shared conversations collected from ShareGPT
  * [description](https://www.marktechpost.com/2023/04/02/meet-vicuna-an-open-source-chatbot-that-achieves-90-chatgpt-quality-and-is-based-on-llama-13b/)
  * [code github](https://github.com/lm-sys/FastChat)
  * requires you to first get the original weights from Facebook of LLaMA and then you need to apply a delta with weights provided by Vicuna. They provided a script that does apply the delta and converts the weights to the latest Hugging Face format.
  * Current version is 13B, 7B is not available. It requires either 60 GB of RAM or 28 GB of GPU.
* Baize
  * It uses ChatGPT to engage in a conversation with itself in order to automatically generate a high-quality multi-turn chat corpus. It fine-tuned Meta’s open-source large language model, LLaMA, resulting in a new model called Baize. This open-source chat model has exceptional performance and can function with just one GPU
  * [paper](https://arxiv.org/pdf/2304.01196.pdf), [github](https://github.com/project-baize/baize-chatbot), [demo](https://huggingface.co/spaces/project-baize/baize-lora-7B)
* [Koala](https://bair.berkeley.edu/blog/2023/04/03/koala/) - a chatbot trained by fine-tuning Meta’s [LLaMA](https://ai.facebook.com/blog/large-language-model-llama-meta-ai/) on dialogue data gathered from the web
  * 13B
  * again based on LLaMA 
  * dialog fine tuned
  * trained with [EasyLM](https://github.com/young-geng/EasyLM)
* [ChatGLM](https://huggingface.co/spaces/multimodalart/ChatGLM-6B)
  * 6B
* Hugging Chat
  * [article](https://venturebeat.com/ai/hugging-face-launches-open-source-version-of-chatgpt-in-bid-to-battle-openai/)
  * [30b model](https://huggingface.co/OpenAssistant/oasst-sft-6-llama-30b-xor)
    * uses XOR weights on the original LLaMA weights

# Tools
* Models can be fine-tuned with [xTuring](https://github.com/stochasticai/xturing)
* [openplayground](https://github.com/nat/openplayground) - An LLM playground you can run on your laptop.

[Timeline of Open and Proprietary Large Language Models](https://www.nextbigfuture.com/2023/04/timeline-of-open-and-proprietary-large-language-models.html)

https://chat.lmsys.org/