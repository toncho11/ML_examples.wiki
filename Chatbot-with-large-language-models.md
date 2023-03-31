If you want to build a chat bot using the very popular large language models (LLM) there are several important factors to consider.

### Limitations of the model (or not)
  * is it downloadable and executable locally
    * maybe the model is downloadable, but not the weights (you need to apply for them) and thus you might need to use alternative pre-trained weights
  * is your machine actually capable of running it
  * is it only available as remote API (free or paid) 

### Type of the model
  * generative 
  * generative instruct model

It depends on your objective.

### Quality of the model

### Which model?
The following have been selected to be downloadable, (rather) executable on a local computer, no API models with good generative qualities. 
Please note that these models are also selected because they can potentially be used to construct more general chat bot - one that is not so domain or task oriented.

  * GODEL 
  * LLAMA - [chat bot example](https://github.com/nebuly-ai/nebullvm/tree/main/apps/accelerate/chatllama)
  * LLAMA with Alpaca-LoRA 
    * [chat bot example](https://github.com/deep-diver/Alpaca-LoRA-Serve)
    * [example code](https://github.com/toncho11/ML_examples/blob/main/Transformers/HuggingFace/ChatBots/ChatBotAlpacaLoraFromStanfordConsole.py)
    * Runs very slowly on CPU for inference. Problems when running on Windows and with 4GB GPU
  * GPT-J - [chat bot example](https://github.com/machaao/gpt-j-chatbot) 