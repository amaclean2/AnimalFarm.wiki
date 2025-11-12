# From Survival to Society: An Agent-Based Framework for Emergent Economic and Social Complexity

## Abstract

Why do societies fracture into competing tribes even when cooperation would benefit everyone? What causes some communities to distribute wealth equally while others tolerate extreme inequality? When do informal social norms require formal governance structures?

Traditional economic models struggle with these questions because they begin with assumptions about rationality and market structures. We take a different approach: starting with hungry agents in an empty landscape, we watch societies build themselves from the ground up.

This paper presents an agent-based modeling framework that simulates the complete arc from individual survival to complex economies. Agents begin with only biological needs—hunger, thirst, temperature regulation—and no knowledge of cooperation, trade, or social organization. Through interaction with their environment and each other, they must discover these mechanisms or perish.

Our key innovation is the explicit modeling of moral circles: agents naturally form graduated relationships from kin to tribe to stranger, sharing resources differentially based on social distance. This allows us to investigate whether tribalism and in-group bias emerge inevitably from resource competition, or require additional cultural mechanisms.

Building on established models like Sugarscape and Schelling's segregation work, we extend prior research by integrating homeostatic needs, reinforcement learning, and social relationship dynamics into a unified progression. The result is a "research sandbox" where scientists can test hypotheses about cooperation, inequality, and institutional emergence by observing what naturally develops from minimal starting conditions.

## 1. Introduction

### 1.1 Motivation

Intuition tells us much about how societies function. We understand that scarcity breeds competition, that families cooperate more than strangers, that inequality often persists despite collective efforts to address it. But intuition alone cannot predict *when* these patterns emerge, *how strongly* they manifest, or *what mechanisms* drive them.

For simpler questions, agent-based experiments have provided remarkable insights. Sugarscape demonstrated that wealth inequality naturally emerges from minor differences in individual capabilities—no greed or exploitation required. Schelling's segregation model showed that even mild preferences for similar neighbors produce highly segregated communities, revealing that macro-level patterns need not reflect individual intentions.

Yet significant questions remain unanswered. We lack systematic understanding of how tribal identities form from initially homogeneous populations. We cannot predict when communities will redistribute wealth versus tolerate inequality. The conditions that trigger transitions from informal cooperation to formal governance structures remain unclear. Most critically, we do not know whether in-group favoritism and out-group hostility emerge inevitably from resource competition, or whether they require cultural transmission to take hold.

This paper extends agent-based research by building a unified framework that progresses from individual survival through tribal formation to market complexity. By explicitly modeling moral circles—the graduated relationships from kin to stranger—we can observe which social patterns emerge naturally from basic mechanisms versus which require additional cultural scaffolding.

### 1.2 Core Innovation

This framework makes three primary contributions:

1. **Homeostatic Foundation**: Agents operate according to biological imperatives (hunger, thirst, temperature, stress) rather than abstract utility functions, creating more naturalistic behavior patterns.

2. **Moral Circle Architecture**: Explicit modeling of relationship strength (kin, tribe, ally, stranger, enemy) to investigate in-group altruism and out-group competition.

3. **Hybrid Intelligence**: Combining rule-based survival behaviors with reinforcement learning for strategic decisions, allowing both computational efficiency and emergent complexity.

### 1.3 Research Questions

This simulation is designed to answer specific questions organized by domain:

**Primitive Economics (Iterations 1-3)**
- Do wealth inequalities exacerbate or stabilize in resource-scarce environments?
- What triggers agents to build shelter beyond immediate necessity?
- At what population density do settlements split vs. crowd?

**Social Formation (Iterations 4-5)**
- What conditions cause agents to cooperate vs. remain individualistic?
- How do kinship bonds compare to proximity-based tribal affiliations?
- Can non-kin tribes achieve cohesion comparable to family groups?
- What motivates community splits (resource depletion, population pressure, social conflict)?

**Moral Circles & Tribalism (Iteration 5)**
- Do tribes naturally equalize wealth internally while competing externally?
- How does resource sharing decay with social distance (family → tribe → ally → stranger)?
- Does between-group competition increase within-group cooperation?
- At what point does "us vs. them" emerge without explicit programming?

**Economic Complexity (Iteration 6)**
- What drives specialization into distinct occupational classes (hunters, fishers, traders)?
- Do agents recognize systemic inequality and implement redistribution, or does inequality persist?
- What conditions favor trade vs. autarky between communities?
- Can market mechanisms emerge without currency or central coordination?

**Governance & Power (Iteration 6+)**
- Do communities self-govern or create hierarchical leadership structures?
- At what scale do informal norms fail, necessitating enforcement mechanisms?
- Do power vacuums emerge naturally, and how are they filled?
- What determines authoritarian vs. egalitarian organizational outcomes?

**Innovation & Adaptation (Iterations 4-6)**
- What motivates agents to innovate when existing tools suffice?
- Does surplus wealth/time correlate with innovation rates?
- What makes agents adopt diverse diets vs. specialize?
- How do knowledge and techniques spread within and between tribes?

**Cross-Paradigm Questions**
- How do agents trained in modern market systems behave when placed in primitive environments?
- Do "capitalist" decision-making strategies outcompete or fail without infrastructure?

## 2. Literature Review: Prior Work and Open Questions

### 2.1 Foundational Models

**Sugarscape (Epstein & Axtell, 1996)**

Sugarscape demonstrated that simple agent rules (move to nearest sugar, metabolize, die if depleted) produce emergent phenomena including:
- Wealth inequality matching real-world Pareto distributions
- Market formation from bilateral trade
- Cultural transmission through agent tags
- Seasonal migration patterns
- Dynastic wealth accumulation through inheritance

**Established Findings:**
- Small initial capability differences (vision, metabolism) compound into large wealth disparities
- Trade emerges spontaneously when agents have complementary needs (sugar vs. spice)
- Pollution from resource extraction creates feedback loops affecting population

**Limitations:**
- No explicit tribal or kin structures
- Limited social relationships beyond trade
- No investigation of cooperation vs. competition dynamics
- Agents lack homeostatic needs beyond sugar consumption

**Schelling's Segregation Model (1971)**

Schelling showed that agents preferring even 30% similar neighbors create highly segregated neighborhoods, demonstrating that macro-level segregation doesn't require individual-level racism.

**Established Findings:**
- Mild in-group preferences produce strong out-group separation
- Tipping points exist where integrated neighborhoods rapidly segregate
- Emergent patterns exceed individual preferences

**Limitations:**
- Binary categories (no gradations of relationship)
- No resource competition or economic factors
- Static preferences (agents don't learn or adapt)

**Multi-Agent Reinforcement Learning in Economics (Recent Work, 2024)**

Recent studies have integrated RL into agent-based economic models:
- RL agents learn profit-maximizing strategies without explicit programming
- Agents spontaneously form strategic groups and market power
- Mean-field RL methods prevent individual agents from manipulating macroeconomic variables

**Established Findings:**
- RL agents can discover complex strategies (perfect competition, collusion, monopolistic pricing)
- Higher rationality (RL) improves GDP but may increase volatility
- Structural biases emerge when agents misperceive their market power

**Limitations:**
- Most work focuses on firms/markets, not survival-level emergence
- Computational costs remain high for large populations
- Limited investigation of non-economic social structures

### 2.2 Open Questions This Framework Addresses

**Gap 1: Tribal Formation Mechanisms**

Prior work has not systematically investigated:
- What population size triggers tribal identity formation?
- Do tribes form from kinship, proximity, or shared resource access?
- Can tribes maintain internal wealth equality while competing externally?
- How do moral circles (kin → tribe → ally → stranger) affect behavior?

**Our Approach**: Explicit relationship tracking with graduated cooperation rates based on social distance.

**Gap 2: Cooperation Without Central Authority**

While models show trade emergence, the conditions for spontaneous cooperation remain unclear:
- Does resource scarcity increase or decrease cooperation?
- What's the minimum group size for stable cooperation?
- Can trust emerge through repeated interactions alone?

**Our Approach**: Agents track reciprocity and can form/dissolve cooperative relationships based on outcomes.

**Gap 3: Progression from Primitive to Complex Economies**

Most models study either primitive foraging or modern markets, but not the transition:
- What drives specialization from generalist to specialist strategies?
- When do informal norms require formal governance?
- Do innovation rates correlate with resource surplus?

**Our Approach**: Iterative development from basic survival through social cooperation to economic complexity, allowing study of phase transitions.

**Gap 4: Inequality Recognition and Response**

Sugarscape shows inequality emerges, but not whether agents recognize and respond to it:
- Do agents perceive systemic inequality?
- What triggers collective action for redistribution?
- Can egalitarian tribes outcompete hierarchical ones?

**Our Approach**: Agents can observe wealth distributions and implement group-level policies if cooperation mechanisms exist.

**Gap 5: Learning vs. Hardcoded Behavior**

Traditional ABMs use predetermined rules; recent RL models use complex learning, creating a gap:
- Can simple heuristics combined with strategic learning create realistic behavior?
- What decisions should be learned vs. hardcoded?

**Our Approach**: Homeostatic responses (eating, sheltering) remain rule-based; strategic decisions (where to settle, whom to cooperate with) use RL.

## 3. Theoretical Foundation

### 3.1 Homeostatic Agent Architecture

Each agent operates according to a **homeostatic model**—a system of internal variables that must be maintained within viable ranges. This grounds behavior in biological imperatives rather than abstract utility functions.

**Core Homeostatic Variables:**
- **Hunger**: Nutrition derived from food consumption (decay rate varies by activity)
- **Thirst**: Hydration requirements (faster decay in hot climates)
- **Energy**: Capacity for extended activity (depleted by movement, labor)
- **Temperature**: Core body temperature (affected by weather, shelter)
- **Stress**: Psychological pressure (increased by threats, resource scarcity)

**Priority System**: When variables approach critical thresholds, survival needs override all other considerations. An agent near starvation will not build shelter or socialize.

**Why This Matters**: Traditional economic models assume agents optimize utility functions. Homeostatic needs create realistic constraints—an agent can't "choose" to trade when dying of thirst.

### 3.2 Moral Circle Dynamics

We model social relationships as graduated circles of moral consideration, inspired by anthropological evidence of kin selection and tribal behavior:

**Relationship Hierarchy:**
1. **Self**: Survival threshold—absolute priority
2. **Offspring**: Strong genetic investment
3. **Mate**: Reproductive bond
4. **Extended Family**: Kin selection (Hamilton's rule: rB > C)
5. **Tribal Members**: Daily cooperation, shared identity
6. **Allied Tribes**: Trade partners, mutual defense
7. **Neutral Agents**: Potential threats or partners
8. **Enemy Tribes**: Active competition for resources

**Resource Sharing Model:**
Agents share resources proportionally to relationship strength:
- Children: 90% sharing (strong genetic bond)
- Siblings: 70% sharing (50% genetic overlap)
- Tribe members: 40% sharing (reciprocal altruism)
- Allied tribes: 10% sharing (strategic cooperation)
- Strangers: 0% sharing (unless trade opportunity)
- Enemies: Negative (competitive exclusion)

**Research Question**: Do these hierarchies emerge from simple rules (reciprocity tracking, kin recognition) or require explicit programming?

### 3.3 Maslow's Hierarchy as Developmental Framework

The simulation progresses through Maslow's hierarchy, ensuring complex behaviors emerge only after foundational needs are satisfied:

1. **Physiological**: Food, water (Iterations 1-2)
2. **Safety**: Shelter, health (Iteration 3)
3. **Belonging**: Cooperation, tribal identity (Iteration 4-5)
4. **Esteem**: Specialization, status (Iteration 6)
5. **Self-Actualization**: Innovation, culture (Future work)

This mirrors human societal development and ensures emergent complexity builds on stable foundations.

### 3.4 Hybrid Decision Architecture

We combine rule-based and learned behaviors for computational efficiency and emergent complexity:

**Rule-Based (Fast, Predictable)**:
- Homeostatic responses (eat when hungry, seek shelter when cold)
- Basic movement and perception
- Resource consumption

**Reinforcement Learning (Strategic, Emergent)**:
- Where to establish home base
- Whom to cooperate with
- What skills to develop
- When to trade vs. hoard

**Why Hybrid**: Pure rule-based systems can't discover novel strategies; pure RL is computationally prohibitive for thousands of agents. This approach allows 1000+ agents with strategic intelligence.

## 4. Implementation Roadmap

This section outlines the technical development path, separate from research questions.

### 4.1 Iteration 1: Basic Survival (Nutrition)

**Environment Setup:**
- 2D grid (100×100 to 500×500 cells)
- Food resources spawn stochastically
- Regeneration rate: configurable (fast = abundant, slow = scarce)

**Agent Capabilities:**
- Random walk movement
- Vision range (detect food within radius)
- Consume food when adjacent
- Metabolism (hunger decay rate)
- Death when hunger reaches zero

**Metrics to Track:**
- Population over time
- Agent lifespan distribution
- Spatial clustering around food sources
- Resource depletion patterns

**Success Criteria:**
- Stable population emerges (births = deaths)
- Agents exhibit spatial aggregation near resources
- Parameter tuning achieves realistic carrying capacity

### 4.2 Iteration 2: Resource Management (Foresight)

**New Mechanics:**
- Satiation threshold (agents can be "full")
- Inventory system (store food for later)
- Home location (cache storage site)

**Agent Behavior Changes:**
- Continue gathering when satiated
- Transport food to home base
- Return to home when inventory full

**Research Opportunities:**
- Do agents hoard excessively or optimize storage?
- Does stockpiling create wealth inequality?
- What determines home location choice?

**Metrics:**
- Wealth distribution (Gini coefficient)
- Storage vs. immediate consumption rates
- Distance traveled for resources

### 4.3 Iteration 3: Shelter & Environmental Pressures

**Environment Additions:**
- Weather system (rain, cold snaps)
- Temperature affects agent thermoregulation
- Natural shelter locations (caves)
- Building materials (wood, stone)

**Agent Capabilities:**
- Detect temperature stress
- Build simple shelters
- Tool creation for construction

**Research Opportunities:**
- How many deaths before shelter adoption?
- Do agents build near resources or shelter-optimal locations?
- Does shelter quality correlate with wealth?

**Metrics:**
- Shelter adoption rate over time
- Death by exposure vs. starvation
- Settlement location analysis

### 4.4 Iteration 4: Skill Development & Specialization

**New Mechanics:**
- Skill tree (hunting, gathering, building, tool-making)
- Time investment increases skill efficiency
- Skills degrade without practice

**Agent Decision (RL Component):**
- What skill to develop?
- When to switch specializations?
- Generalist vs. specialist strategy?

**Research Opportunities:**
- Do specialists outcompete generalists?
- Does environment determine specialization (fishers near water)?
- What's optimal generalist/specialist ratio?

**Metrics:**
- Skill distribution entropy (diversity)
- Specialist vs. generalist survival rates
- Geographic clustering by occupation

### 4.5 Iteration 5: Social Cooperation & Tribal Formation

**New Mechanics:**
- Kinship tracking (parent-child relationships)
- Reciprocity memory (who helped me?)
- Group formation (shared resource pools)
- Cultural tags (tribal identity markers)

**Agent Decision (RL Component):**
- Join existing group or remain solo?
- Share resources with group members?
- Defend group territory?

**Tribal Identity Formation:**
- Agents inherit tribal tags from parents
- Proximity + cooperation → tribal affiliation
- Tags spread through interaction (cultural transmission)

**Research Opportunities (Core Focus):**
- What population size triggers tribal splits?
- Do tribes equalize wealth internally?
- How does sharing decay with social distance?
- Can non-kin tribes match kin group cohesion?

**Metrics:**
- Number and size of distinct tribes
- Within-tribe vs. between-tribe wealth variance
- Resource sharing rates by relationship distance
- Tribal territory boundaries
- Inter-tribal conflict frequency

### 4.6 Iteration 6: Trade & Economic Complexity

**New Mechanics:**
- Surplus production from specialization
- Barter system (bilateral trade)
- Trade routes between settlements
- Optional: Currency emergence

**Agent Decision (RL Component):**
- What to produce for trade?
- Fair exchange rates?
- Long-distance trade vs. local autarky?

**Research Opportunities:**
- Do market prices stabilize around supply/demand?
- Does trade reduce or increase inequality?
- Can agents coordinate without central markets?

**Metrics:**
- Trade volume over time
- Price convergence for commodities
- Trade network topology
- Economic interdependence

### 4.7 Iteration 7: Governance & Institutional Emergence

**New Mechanics (Exploratory):**
- Rule-setting capabilities
- Enforcement agents (voluntary or elected)
- Redistribution mechanisms
- Conflict resolution

**Research Opportunities:**
- At what scale do informal norms fail?
- Do agents vote for redistribution?
- Authoritarian vs. egalitarian structures?

**This iteration is speculative and depends on findings from Iterations 1-6.**

## 5. Research Methodology

### 5.1 Experimental Design

For each research question, we employ:

**Parameter Sweeps:**
- Vary single parameter (e.g., resource density) across range
- Hold all other parameters constant
- Run 30+ replicates per configuration
- Compare outcomes statistically

**Factorial Designs:**
- Test interactions between parameters
- Example: Resource density × Agent vision → Inequality

**Scenario Testing:**
- Specific initial conditions to test hypotheses
- Example: "Two founding populations" scenario for tribal competition

### 5.2 Validation Approaches

**Internal Validity:**
- Deterministic runs (same seed = same outcome)
- Sensitivity analysis (small parameter changes → small outcome changes?)
- Emergent behaviors not explicitly programmed

**External Validity:**
- Compare to anthropological data (tribe sizes, settlement patterns)
- Match economic principles (supply/demand, comparative advantage)
- Replicate known ABM results (Sugarscape inequality, Schelling segregation)

**Statistical Rigor:**
- Multiple runs per configuration (account for stochasticity)
- Confidence intervals on measurements
- Hypothesis testing for comparisons

### 5.3 Key Metrics

**Inequality:**
- Gini coefficient (wealth distribution)
- 90/10 ratio (richest 10% vs. poorest 10%)
- Within-tribe vs. between-tribe variance

**Cooperation:**
- Percentage of agents in groups
- Resource sharing frequency
- Group stability (formation/dissolution rates)

**Specialization:**
- Skill distribution entropy
- Geographic clustering by occupation
- Trade volume

**Population Dynamics:**
- Carrying capacity
- Boom-bust cycles
- Lifespan distributions

**Tribal Structure:**
- Number of distinct tribes
- Average tribe size
- Inter-tribal relationship types (ally, neutral, enemy)
- Cultural divergence over generations

## 6. Technical Architecture

### 6.1 Computational Approach

**Simulation Core (Python):**
- NumPy arrays for agent state (computational efficiency)
- Spatial indexing (quadtree or grid) for proximity queries
- Modular architecture (swap rule-based for RL agents)

**Reinforcement Learning:**
- Mean-field RL to prevent market manipulation bias
- Shared policies for agent types (reduce training cost)
- Train offline, deploy thousands of agents with learned policies

**Parallelization:**
- GPU acceleration for large populations (FLAME GPU framework)
- Distributed simulation for parameter sweeps
- Target: 1000-10,000 agents real-time

**Web Interface ("Researcher Mode"):**
- Parameter configuration
- Real-time 2D visualization
- Statistical dashboards
- Experiment comparison tools

### 6.2 Visualization Priorities

**MVP (2D):**
- Agents as colored dots (color = tribe)
- Resources as faded squares (opacity = quantity)
- Heat maps (wealth, population density)

**Future (3D):**
- Procedural agent models (capsule/sphere bodies)
- Terrain from heightmap
- Trade routes as animated lines

### 6.3 Data Collection

Every simulation run produces:
- Time-series data (population, wealth, cooperation rates)
- Spatial data (settlement locations, territories)
- Network data (trade connections, tribal affiliations)
- Event logs (births, deaths, conflicts, trades)

Exportable as CSV, JSON, or database dumps for external analysis.

## 7. Expected Contributions

### 7.1 Theoretical Insights

**Tribal Formation:**
- Identify minimum conditions for tribal identity emergence
- Quantify relationship between in-group cooperation and out-group competition
- Determine whether moral circles emerge or require explicit programming

**Inequality Dynamics:**
- Measure inequality evolution from primitive to complex economies
- Test whether tribal redistribution prevents or exacerbates between-group inequality
- Identify policy interventions that reduce inequality without population collapse

**Cooperation Mechanisms:**
- Determine resource conditions favoring cooperation vs. individualism
- Quantify benefits of group membership across different environments
- Identify free-rider tolerance thresholds

**Innovation & Specialization:**
- Correlate surplus resources with innovation rates
- Identify conditions for specialist emergence
- Measure knowledge diffusion speeds within vs. between tribes

### 7.2 Methodological Contributions

**Hybrid Intelligence Architecture:**
- Demonstrate viability of rule-based + RL hybrid for large-scale ABM
- Provide computational efficiency benchmarks
- Offer template for other survival-to-society models

**Researcher Interface:**
- Create accessible platform for non-programmers to test hypotheses
- Enable rapid parameter exploration
- Facilitate comparison between competing theories

### 7.3 Practical Applications

**Policy Testing:**
- Universal basic income effects on primitive economies
- Redistribution mechanisms (taxation, welfare)
- Environmental regulations (pollution, resource extraction)

**Education:**
- Interactive demonstration of economic principles
- Visualization of emergence and complexity
- Counterintuitive results (Schelling-type surprises)

**Game Foundation:**
- Core engine for "god game" or civilization simulator
- Benchmark for comparing AI decision-making strategies

## 8. Limitations and Future Directions

### 8.1 Current Limitations

**Cognitive Simplification:**
- Agents lack language, culture beyond tags
- No belief systems or ideologies
- Limited strategic depth (even with RL)

**Environmental Constraints:**
- 2D space (no vertical terrain)
- Simplified ecology (no predators, disease)
- Weather events are probabilistic shocks, not climate systems

**Social Complexity:**
- No explicit warfare mechanics (only resource competition)
- Limited governance structures
- No art, ritual, or symbolic behavior

### 8.2 Future Extensions

**Advanced Learning:**
- Deep RL for more complex strategies
- Meta-learning (agents that learn to learn)
- Cultural evolution (transmitted behaviors beyond genetics)

**Ecological Realism:**
- Predator-prey dynamics
- Disease vectors and immunity
- Seasonal and climate variation

**Social Sophistication:**
- Language emergence
- Belief systems and ideologies
- Warfare and conflict resolution
- Art and status symbols

**Comparative Studies:**
- Modern agents in primitive worlds (cross-paradigm learning)
- Historical scenario replication (Neolithic transition)
- Alternative social structures (communes, hierarchies)

## 9. Conclusion

This framework addresses critical gaps in agent-based modeling of social and economic emergence. By explicitly modeling the progression from homeostatic needs through tribal formation to market economies, we create a unified platform for testing hypotheses about cooperation, inequality, and institutional development.

The integration of moral circle dynamics and hybrid decision architecture represents a methodological advance over purely rule-based or fully learned systems. Our "researcher interface" approach prioritizes scientific insight over entertainment, though the platform could support both.

Ultimately, this work seeks to answer whether complex social phenomena—tribalism, inequality, governance—are inevitable consequences of resource competition and memory, or whether they require additional mechanisms to emerge. By building from biological imperatives upward, we can identify the minimal sufficient conditions for societal complexity.

## References

Epstein, J. M., & Axtell, R. (1996). *Growing Artificial Societies: Social Science from the Bottom Up*. MIT Press.

Schelling, T. C. (1971). Dynamic models of segregation. *Journal of Mathematical Sociology*, 1(2), 143-186.

Axtell, R. L., & Farmer, J. D. (2024). Agent-Based Modeling in Economics and Finance: Past, Present, and Future. *Journal of Economic Literature* (forthcoming).

Brusatin, S., et al. (2024). Simulating the Economic Impact of Rationality through Reinforcement Learning and Agent-Based Modelling. arXiv:2405.02161.

Richmond, P., et al. (2023). Fast Large-Scale Agent-based Simulations on NVIDIA GPUs with FLAME GPU. *NVIDIA Technical Blog*.

[Additional references to be added for anthropological data, game theory, and moral circle research]

## Appendix A: Agent State Specification

```python
Agent {
  # Identity
  id: unique_identifier
  position: (x, y)
  age: ticks_alive
  
  # Homeostatic State
  vitals: {
    hunger: [0-100],        # 0=starving, 100=satiated
    thirst: [0-100],        # 0=dehydrated, 100=hydrated
    energy: [0-100],        # 0=exhausted, 100=rested
    temperature: [95-102],  # degrees F, optimal ~98.6
    stress: [0-100]         # 0=calm, 100=critical
  }
  
  # Economic State
  inventory: {
    food: quantity,
    water: quantity,
    materials: quantity,
    tools: [tool_types]
  }
  wealth: total_stored_resources
  
  # Social State
  relationships: {
    parent: agent_id or null,
    children: [agent_ids],
    mate: agent_id or null,
    tribe: tribe_id or null,
    allies: [agent_ids],
    enemies: [agent_ids]
  }
  reciprocity_scores: {agent_id: score}  # track cooperation history
  
  # Capabilities
  skills: {
    gathering: [0-100],
    hunting: [0-100],
    building: [0-100],
    tool_making: [0-100]
  }
  
  # Cognitive State (RL)
  policy: learned_strategy
  memory: {
    resource_locations: [(x,y,type,timestamp)],
    successful_actions: [action_history],
    failed_actions: [action_history]
  }
  
  # Location
  home_location: (x, y) or null
  territory: claimed_area or null
}
```

## Appendix B: Environment Specification

```python
Environment {
  # Spatial Structure
  dimensions: (width, height)
  grid: 2D_array  # for spatial indexing
  
  # Resources
  resources: [
    {
      type: 'food' | 'water' | 'wood' | 'stone',
      position: (x, y),
      quantity: current_amount,
      capacity: max_amount,
      regeneration_rate: per_tick
    }
  ]
  
  # Geographic Features
  features: [
    {
      type: 'cave' | 'river' | 'forest' | 'mountain',
      position: (x, y),
      properties: {capacity, shelter_quality, etc.}
    }
  ]
  
  # Environmental State
  weather: {
    temperature: current_temp,
    precipitation: boolean,
    severity: [0-10]
  }
  season: 'spring' | 'summer' | 'fall' | 'winter'
  
  # Time
  tick: current_timestep
  day_night_cycle: [0-24]
}
```

## Appendix C: Tribal Structure Specification

```python
Tribe {
  id: unique_identifier
  members: [agent_ids]
  founder: agent_id
  age: ticks_since_formation
  
  # Territory
  territory: polygon or circle
  settlements: [(x,y) locations]
  
  # Resources
  shared_resources: pooled_inventory
  resource_distribution: 'egalitarian' | 'hierarchical' | 'merit-based'
  
  # Culture
  cultural_tags: [trait_values]  # inherited/transmitted
  specialization: dominant_skills
  
  # Relations
  allied_tribes: [tribe_ids]
  enemy_tribes: [tribe_ids]
  trade_partners: [tribe_ids]
  
  # Governance (if emerged)
  leadership: agent_id or null
  rules: [enforced_norms]
  enforcement: boolean
}
```