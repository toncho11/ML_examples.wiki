If you want to build a chat bot using the very popular large language models (LLM) there are several important factors to consider.

### Limitations of the model (or not)
  * is it downloadable and executable locally
    * maybe the model is downloadable, but not the weights (you need to apply for them) and thus you might need to use alternative pre-trained weights
  * is your machine actually capable of running it
  * is it only available as remote API (free or paid) 

### Type of the model
  * generative 
  * generative instruct model

### Which model?
The following have been selected to be downloadable, (rather) executable on a local computer, no API models with good generative qualities. 
Please note that these models are also selected because they can potentially be used to construct more general chat bot - one that is not so domain or task oriented. One should also consider the number of parameters and experiment with every model of interest.

  * GODEL 
  * LLAMA - [chat bot example](https://github.com/nebuly-ai/nebullvm/tree/main/apps/accelerate/chatllama)
  * LLAMA with Alpaca-LoRA 
    * it is a 7B model that can run 16 of RAM
      * GPU requires 16 GB or it can be in hybrid/offload mode that can potentially use less, but it is hard to load the model in this mode when with limited resources
      * Runs very slowly on CPU for inference. Problems when running on Windows and with 4GB GPU
    * [chat bot example](https://github.com/deep-diver/Alpaca-LoRA-Serve)
    * [example console code](https://github.com/toncho11/ML_examples/blob/main/Transformers/HuggingFace/ChatBots/ChatBotAlpacaLoraFromStanfordConsole.py)
    * [example notebook](https://github.com/toncho11/ML_examples/blob/main/Transformers/HuggingFace/ChatBots/ChatBotAlpacaLoraNotebook.ipynb) that can be used on Google Colab with GPU 
  * GPT4ALL 
    * [code C++](https://github.com/nomic-ai/gpt4all)
    * [code Python](https://github.com/nomic-ai/pyllamacpp)
  * GPT-J - [chat bot example](https://github.com/machaao/gpt-j-chatbot)
    * requires API keys
  * [FastChat](https://github.com/lm-sys/FastChat) - an open platform for training, serving, and evaluating large language model based chatbots
    * it uses the LLM [Vicuna-13B](https://vicuna.lmsys.org/)

[Full list of LLM](https://github.com/toncho11/ML_examples/wiki/List-of-Large-Language-Models-and-APIs)