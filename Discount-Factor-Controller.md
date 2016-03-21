### Synopsis
A controller that modifies the qnetwork discount periodically.
***
### Parameters
* initialDiscountFactor [number] - Start discount
* discountFactorGrowth [number] - The factor by which the previous discount is multiplied every [periodicity] epochs.
* discountFactorMax [number] - Maximum reachable discount
* periodicity [int] - How many epochs are necessary before an update of the discount occurs

