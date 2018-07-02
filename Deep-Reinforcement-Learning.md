### SOURCE 

[Lecture Video](https://www.youtube.com/watch?v=lvoHnicueoE)

[Slides](http://cs231n.stanford.edu/slides/2017/cs231n_2017_lecture14.pdf)

# Introduction

Agent interacts with the environment through actions and receives appropriate rewards.

![Figure 1.1](https://github.com/ajithkrishnan/Machine-Learning/blob/master/media/Deep-Reinforcement-Learning/agent_environment.png)

**Goal** : Take the actions to **maximize the reward**

# Markov Decision Process

> Mathematical formulation of Reinforcement Learning

> **Markov Property** - Current state describes the complete state (history of states not required)

Steps involved : 
- at t=0, environment samples initial state s<sub>0</sub> from P(s<sub>0</sub>) (*initial state distribution*)
- the agent selects the action a<sub>t</sub>
- environment samples the reward r<sub>t</sub> from P(.|s<sub>t</sub>,a<sub>t</sub>)
- environment samples the next state s<sub>t+1</sub> from P(.|s<sub>t</sub>,a<sub>t</sub>)
- agent receives r<sub>t</sub> and s<sub>t+1</sub>