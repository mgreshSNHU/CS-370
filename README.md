# CS-370: Current and Emerging Trends in Computer Science

Southern New Hampshire University // Project Two: Pirate Intelligent Agent

## Project Overview

This project explores the application of reinforcement learning and neural networks to develop an intelligent agent capable of navigating a maze. The agent, represented by a pirate, must learn how to reach a treasure located within an 8×8 maze while avoiding obstacles and minimizing unsuccessful actions.

Rather than following a predetermined path, the pirate uses deep Q-learning to improve its decisions through repeated interactions with the environment. By evaluating rewards and penalties associated with its actions, the agent gradually learns which movements are most likely to lead to a successful outcome.

The project demonstrates how reinforcement learning can be used to solve navigation and decision-making problems through experience rather than explicitly programmed instructions.

## Technologies Used

- Python
- TensorFlow and Keras
- NumPy
- Matplotlib
- Jupyter Notebook
- Deep Q-Learning

## Project Implementation

### Provided Code

The `TreasureMaze.py` file defines the maze environment, including valid movements, obstacles, rewards, and game conditions. The `GameExperience.py` file provides the experience replay functionality used to store previous interactions and generate training data.

The starter notebook also included the maze configuration, neural network architecture, visualization functions, and testing utilities. A partially completed `qtrain()` function provided the foundation for implementing the reinforcement learning algorithm.

### My Contributions

My primary responsibility was completing the deep Q-learning implementation within the `qtrain()` function.

I developed the training loop that allows the pirate agent to interact with the maze, evaluate its actions, and improve its decision-making over successive training episodes. This included implementing an epsilon-greedy strategy to balance exploration of unfamiliar paths with exploitation of previously learned behavior.

I also incorporated experience replay into the training process, allowing the neural network to learn from stored interactions rather than relying exclusively on the current state. Periodic updates to a separate target network helped provide more stable training targets.

Additional logic tracked training performance, adjusted the exploration rate, and evaluated whether the agent could successfully reach the treasure from different valid starting positions.

### Results

The completed implementation achieved a **100% win rate over its recent training history at epoch 259**, within a configured maximum of 1,000 epochs.

The subsequent completion check returned `True`, confirming that the trained agent could successfully navigate to the treasure from every tested valid starting position in the provided maze.

These results demonstrate that the agent learned an effective navigation strategy through reinforcement learning. They also illustrate the importance of evaluating a trained model beyond its reported training performance.

## Reflection

### What Do Computer Scientists Do, and Why Does It Matter?

Computer scientists study and develop methods for solving problems through computation. Their work involves designing algorithms, developing software systems, analyzing information, and finding ways to make technology more capable, efficient, and reliable.

What makes computer science particularly valuable is its application across nearly every industry. Whether developing healthcare systems, improving business operations, or creating intelligent applications, computer scientists translate complex problems into solutions that can produce measurable benefits.

This course reinforced my understanding that computer science extends well beyond writing code. Artificial intelligence and machine learning demonstrate how software can move beyond following predefined instructions to identifying patterns and adapting its behavior based on information and experience.

### How Do I Approach a Problem as a Computer Scientist?

My approach begins with understanding the problem, identifying the desired outcome, and determining the constraints that must be considered before developing a solution. From there, I break the problem into smaller components that can be implemented, tested, and refined individually.

The pirate intelligent agent project provided a practical example of this process. Before implementing the training algorithm, I needed to understand how the maze environment represented states, how actions affected the agent's position, and how rewards influenced its behavior. Once those components were understood, I could focus on implementing the learning process and evaluating its performance.

One of the most important lessons reinforced throughout this course is that a functioning program is not necessarily a successful solution. Testing, evaluating results, and refining an implementation are essential parts of development. This is particularly important with machine learning, where an algorithm may execute correctly without producing reliable or meaningful results.

### What Are My Ethical Responsibilities to the End User and the Organization?

As a computer scientist, I have a responsibility to develop systems that are reliable, secure, and designed with the interests of their users in mind. This includes protecting sensitive information, considering potential misuse, and ensuring that software behaves as intended.

Artificial intelligence introduces additional ethical considerations because its decisions may be influenced by training data, algorithm design, and assumptions made during development. A system can produce technically valid results while still introducing bias, generating inaccurate conclusions, or creating unintended consequences.

Throughout this course, I gained a greater appreciation for the importance of transparency, fairness, and human oversight when developing intelligent systems. Developers must understand the limitations of their models and avoid presenting automated decisions as inherently accurate or objective.

Organizations also depend on developers to recognize potential risks before those risks affect users. Responsible development requires more than meeting technical requirements. It involves evaluating how a system may affect the people who depend on it and remaining accountable for its performance.

## Project Files

| File | Description |
|---|---|
| `Gresh_Michael_ProjectTwo.ipynb` | Completed Jupyter Notebook containing the intelligent agent implementation and training results |
| `TreasureMaze.py` | Provided maze environment and game mechanics |
| `GameExperience.py` | Provided experience replay functionality |
| `requirements.txt` | Python package dependencies |

## AI Assistance Disclosure

Grammarly was used to assist with reviewing and refining the content within this document. The project implementation and results are documented in the accompanying Jupyter Notebook.
