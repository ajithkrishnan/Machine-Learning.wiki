# REINFORCEMENT LEARNING

## Q LEARNING

### SOURCE

[Siraj Raval tutorial 1](https://www.youtube.com/watch?v=aCEvtRtNO-M)

[Siraj Raval tutorial 2](https://www.youtube.com/watch?v=A5eihauRQvo)

Q learning is a type of reinforcement learning that minimizes the behaviour of a system over time through trial and error.

Rewards are also calle **time delayed labels**.

#### Model based approach

AI interacts with the environment and from the history of its interaction, it will develop a model that closely approximates the environment. After it has the models, the AI uses policy iteration to find the optimal policy.

Mapping of state to action is called an agent's **policy**. The agent tries to improve its policy over time through its rewards.

#### Model free approach

The AI develops a policy directly from its interactions with the environment and does not require a model.

### SOURCE

[Intro to Q Learning](https://towardsdatascience.com/introduction-to-q-learning-88d1c4f2b49c)

A typical Q learning example is a treasure hunt.

![Figure 1.1](https://github.com/ajithkrishnan/Machine-Learning/blob/master/media/Reinforcement-Learning/qlearn1.png)

The rewards are defined as : +10 - Treasure; -10 - Snakes; -1 - each movement.
The actions are : up, down, left, right, stay.
The state is each cell in the maze.
The goal state is the Treasure.
The goal is to maximize the reward i.e. find the shortest path to the treasure while avoiding the snakes.

Each policy iteration is called an **episode**.

The Q matrix consists of 16 rows (states) and 5 columns(actions) i.e 80 possible state-action pairs. The table is initialized with zeroes and updated using the **Bellman Equation**.

![Figure 1.2](https://github.com/ajithkrishnan/Machine-Learning/blob/master/media/Reinforcement-Learning/qlearn2.png)

- **r** : reward for a particular action
- **γ** : discount factor (discounted future reward); determines how much importance must be given to the future rewards
- **Q** : Q value  

So, the Q value for the state ‘S’ taking the action ‘a’ is the sum of the instant reward and the discounted future reward (value of the resulting state).

We also define a rewards table or **R Matrix** to define the reward for each state-action pair.

Let's consider a smaller maze:


![Figure 1.3](https://github.com/ajithkrishnan/Machine-Learning/blob/master/media/Reinforcement-Learning/qlearn3.png)

The corresponding Q matrix:

![Figure 1.4](https://github.com/ajithkrishnan/Machine-Learning/blob/master/media/Reinforcement-Learning/qlearn4.png)

The corresponding R matrix:

![Figure 1.5](https://github.com/ajithkrishnan/Machine-Learning/blob/master/media/Reinforcement-Learning/qlearn5.png)

- **E** : NULL
- **N** : No action (stay)

**Algorithm**:

 1.   Initialise Q-matrix by all zeros. Set value for ‘γ’. Fill rewards matrix.
 2.   For each episode. Select a random starting state (here we will restrict our starting state to state-1).
 3.   Select one among all possible actions for the current state (S).
 4.  Travel to the next state (S’) as a result of that action (a).
 5.   For all possible actions from the state (S’) select the one with the highest Q value.
 6.   Update Q-table using eqn.1 .
 7.   Set the next state as the current state.
 8.   If goal state reached then end.

