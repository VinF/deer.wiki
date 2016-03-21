### Synopsis
A controller that modifies the learning rate periodically upon epochs end.
***
### Parameters
* initialLearningRate [number] - The learning rate upon agent start
* learningRateDecay [number] - The factor by which the previous learning rate is multiplied every
                [periodicity] epochs.
* periodicity [int] - How many epochs are necessary before an update of the learning rate occurs
