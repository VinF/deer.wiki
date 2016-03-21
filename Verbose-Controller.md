### Synopsis
A controller that print various agent information periodically:
    * Count of passed [evaluateOn]
    * Agent current learning rate
    * Agent current discount factor
    * Agent current epsilon
***
### Parameters
* evaluateOn [str] - After what type of event the printing should occur periodically. Possible values: 'action', 'episode', 'epoch'. The first printing will occur after the first occurence of [evaluateOn].
* periodicity [int] - How many [evaluateOn] are necessary before a printing occurs
