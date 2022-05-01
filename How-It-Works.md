The snake uses a neural network combined with a genetic algorithm to slowly improve and eat more apples.

# Neural Network
This project implements a feed forward neural network from scratch. The neural network is essentially the snake's brain. It takes in a variety of inputs and gives an output back to the snake that determines where the snake will move next.

### Inputs
Twenty-four inputs are fed into the neural network. To get these inputs, distances are calculated from the snake's head position in eight directions (the four cardinal directions and the four diagonals). The distances calculated consist of the distance from the snake's head to the wall and its body, as well as if the apple is in that direction. 

### Layers
In this project, there is one input layer, one hidden layer, and one output layer in the neural network.

In between the input layer and the hidden layer, the inputs are multiplied together with the first set of weights (these weights are ultimately what make up the snake's genetics). Then, the output is put through an activation function to receive a value between 0 and 1. This process is then repeated for each node within the hidden layer (with its corresponding set of weights).

In between the hidden layer and the output layer, the same process is repeated, except with the second set of weights. The output received in each node indicates how good of a decision the snake turning in that direction would be (with 0 being a very bad decision and 1 being a very good decision).

### Outputs
Four inputs are given back to the snake from the neural network. The index of the largest output is the direction the snake will turn (Up - 0, Right - 1, Down - 2, Left - 3). This means the snake can turn back into itself, which is intentionally added so the snake would learn the danger of its body.

You can find out more about neural networks [here](https://en.wikipedia.org/wiki/Neural_network).

# Genetic Algorithm
This project uses a genetic algorithm to make each generation of snakes. This algorithm will choose two snakes from the previous generation, combine their genetics (weights) randomly, and make a child snake.

### Fitness
The fitness is the measurement that is used to rank the snakes based on performance.

The following function is used to calculate the fitness for this project:\
<code>fitness = moves + 1000 * score<sup>2</sup> - 0.25 * moves<sup>1.4</sup></code>

This function emphasizes eating apples. Early on in the simulation, it also encourages exploration. However, as the snake gets better, the function emphasizes going to the apple in a quick manner. One observation made is that, when snakes become more advanced, they start to use more moves in order to avoid their body instead of taking the shortest path to the apple.

Another interesting observation is that the snakes eventually develop a pattern when moving. This path starts to look like a [Hamiltonian path](https://en.wikipedia.org/wiki/Hamiltonian_path).

### Selection
The next step in the genetic algorithm is selecting the parents that will make the next generation of snakes. Snakes with a higher fitness have a higher chance of getting selected to be a parent. However there is some diversity in the selection, as parents with a low fitness can still get selected. For each child, two parents are randomly selected from the previous generation of snakes based on the above conditions. Therefore not every child has the same parents, increasing diversity.

### Crossover
The third step of the genetic algorithm is mixing the two parents' genetics (weights) to create the child's genetics. For each one of the child's genes, both parents have an equal chance of passing on that particular gene. Randomly choosing the genes from each parent increases diversity within the population, which is essential for each generation to improve.

### Mutation
The last step in the genetic algorithm is mutating the child's genes. This step is the main reason the simulation is able to find the most suitable weights. Every new snake born from a previous generation has a chance to go through mutation. This chance is set by a mutation rate, which works best when set between a value of 0.05 and 0.1.

For every gene of a snake, a random number is chosen between 0 and 1. If that number is less than the mutation rate, that gene will undergo a mutation. The mutation adds a small number (negative or positive) to the current weight. This works better than just setting an entirely new weight, as it allows the simulation to adjust to the optimal weights more effectively.

You can learn more about how genetic algorithms work [here](https://en.wikipedia.org/wiki/Genetic_algorithm).