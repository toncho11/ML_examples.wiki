## Check point
You may often want to save and continue a state of training using a [checkpoint](https://huggingface.co/docs/accelerate/usage_guides/checkpoint). Doing so requires saving and loading the model, optimizer, RNG generators, and the GradScaler. 

## Heads
An additional component, usually made up of one or a few layers, to convert the transformer predictions to a task-specific output

## AutoModel
An object that returns the correct architecture based on the checkpoint.