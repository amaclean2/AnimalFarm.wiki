# Big Picture
The idea is to build a platform of agents that can interact with each other, meet their needs and be self sustaining. I'm not sure what level of technology to start with, though. Once this is established, policies can be enacted on them, and they will have to respond and come to a new equilibrium. This means this platform can be used to simulate market growth, policies, foreign relationships and how potential different industries can relate. This document will go into further detail about how all of this will work.

## Agents

### What does an agent need?
Each agent has a set of needs that has to be met. This is going to represent Maslow's hierarchy. For the first few cycles of development, we're going to limit our needs to nutrition, expand to water, then shelter, then move on from there.

Absent of all of the Maslow needs, the agent needs some systems to keep track of equilibrium. There needs to be thresholds around, hunger, thirst, energy, body temperature, stress and other variables that the agent is constantly trying to stabilize.

### Iteration 1 - Nutrition

There is fruit scattered around on the ground. Each agent wanders around and collects the fruit. If it takes the agent too long to find something to eat, it dies.

### Iteration 2 - Foresight

An agent can be "full." When the agent is full, it can stockpile fruit to eat later.

### Iteration 3 - Shelter

To stockpile means an agent has to develop a "home." This would probably originate with where the stockpile is, but to need to develop shelter, means some event has to happen to make the agent "uncomfortable" that then they react to.

> [!NOTE]
> I use quotes to signify words that apply to a human's interaction with their environment. Obviously an agent wouldn't interact with their environment the same way, but the paradigm is relatable that way.

This requires thinking about the relevance of shelter. We, as humans, don't like to be out in the rain because it lowers our core body temperature and makes it less effective towards fighting off disease and resting. To simulate this, there needs to be some disease vector that affects all agents and they need to act with a heuristic that's opposed to things that makes them more susceptible.

- We can simulate disease with a event that happens randomly over a certain period of time that can strike the agent. It takes energy from the agent, and if the agent doesn't have enough energy, they die.

- We can simulate thresholds around normal operating conditions for an agent. Things like core body temperature, hunger, thirst, stress, and when a value exceeds a threshold, the agent takes action to bring it back to equilibrium.

Agents aren't going to know right away how to build a shelter, but they can start with making a fire in a cave, use the time saved up from stockpiling fruits to develop tools, and craft more elaborate shelters. This means the environment needs to have geographic features that can make for simple shelters.

### Iteration 4 - Agent Development

I don't know how to build this yet, but once the agents are meeting their basic needs, they need to have some heuristic to learn new things. They can develop tools and learn to hunt. They can develop new shelters and cultivate land and use plants to make their living conditions more comfortable. All this has to be designed somehow.

### Iteration 5 - Interaction

Once agents are relatively self-sufficient, they realize if they band together, they can defend against predators (not yet implemented). They can accomplish more tasks, they can trade and more. I don't know yet how this is going to go.

### Iteration 6 - Complex Interaction

After simple communities form, communities can get more complex, they can develop predilections for fishing, hunting, gathering, building and different communities can get better at different things and trade with each other.

## Environment

The agents have to interact with an environment that can supply everything they need to grow. If there isn't easily consumable food from the beginning, they will starve, if there isn't simple shelters, they will lose their energy, get sick and die. If there isn't predators, there won't be a need to band together to defend themselves and survive. The environment needs to be able to supply all of these things and further as the agents develop.
