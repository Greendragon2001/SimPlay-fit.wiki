Workout Generation is accomplished by borrowing techniques from traditional datamining.

# Functions
## Softmax
softmax is a normalization technique: The idea is to  make it so the result adds up to one, 
that way we have a numerical representation of the probability of selecting a particular value
formula: 
	exponentiate each value and divide by the sum of all exponentiated values
## SelectWorkoutCategory
checks the list, records the last exercise category, then count the total of each exercise and soft max it. and take the inverse of that result uses random to select from the weighted results
## SelectExercises
work in the same way, count is replaced by exercise preference (2 positive, 1 is neutral, and 0 is negative), then soft max and select random from the weighted probability

