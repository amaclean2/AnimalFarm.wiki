# Refocused Structure: Relationship Dynamics from Survival to Markets

## Abstract (new focus)
Why do some partnerships last while others dissolve? What makes agents cooperate with strangers versus exploit them? When do dyadic bonds scale into stable tribal networks versus fragment under competition?

Traditional economic models assume relationships—they begin with firms, markets, and contracts. We take the opposite approach: starting with isolated agents struggling to survive, we watch relationships build themselves from necessity.

This paper presents an agent-based framework where relationships are the primary research object. Agents begin with only biological needs and no social bonds. Through environmental pressure and strategic learning, they must discover cooperation, reciprocity, and trade—or fail alone.

Our key innovation is treating relationship formation, maintenance, and dissolution as emergent phenomena rather than predetermined structures. By explicitly modeling relationship strength (from kin bonds to trade partnerships to tribal alliances), we can observe:
- What triggers initial cooperation between strangers
- How relationships strengthen or decay based on outcomes
- When dyadic partnerships crystallize into larger tribal networks
- Whether inter-tribal trade stabilizes or degrades into exploitation

We find that [placeholder for actual findings after implementation].

## 1. Introduction

### 1.1 The Relationship Question

Every economic interaction rests on an underlying relationship: trust between traders, hierarchy within firms, alliance between nations. Yet most economic models treat these relationships as givens—markets exist, property rights are enforced, contracts are honored.

But where do these relationships come from? What makes an agent choose cooperation over individualism? Why do some partnerships strengthen while others dissolve? When does mutual benefit become exploitation?

This paper studies relationship dynamics as the fundamental object of interest. We build a simulation where agents begin with no social bonds and watch relationships emerge, evolve, and sometimes collapse.

### 1.2 What Existing Models Answer

**Sugarscape** (Epstein & Axtell, 1996) demonstrated that:
- Trade emerges spontaneously between agents with complementary needs
- Wealth inequality arises from small initial capability differences
- Market mechanisms can form without central coordination

**Schelling's segregation model** (1971) showed that:
- Macro-level social patterns emerge from individual preferences
- Mild in-group preferences produce strong spatial clustering
- Emergent outcomes can exceed individual intentions

**Recent RL-based economic models** have established that:
- Agents can learn complex market strategies without explicit programming
- Strategic group formation emerges naturally in competitive environments
- Mean-field approaches prevent individual agents from manipulating macro variables

**The gap:** These models address either transactional exchange (Sugarscape), spatial sorting (Schelling), or market-level strategy (RL models), but none trace the full arc from relationship formation through persistent partnerships to tribal networks to inter-tribal trade. We lack understanding of what makes relationships form in the first place, why some persist while others dissolve, and how dyadic bonds scale into larger social structures.

### 1.3 Our Approach

We build from biological necessity upward:

**Stage 1: Isolation → First Bonds**
- Agents begin as pure individualists
- Environmental pressure (hunger, weather) creates need for cooperation
- Research: What triggers the first shared resource? Kinship? Proximity? Reciprocity?

**Stage 2: Dyads → Tribal Networks**
- Successful partnerships become templates for group formation
- Innovation creates specialization, increasing interdependence
- Research: How do pairwise bonds aggregate into tribes? What determines tribal boundaries?

**Stage 3: Tribes → Inter-Tribal Relations**
- Tribal specialization creates complementary needs between groups
- Research: Do tribes trade, merge, or raid? What determines cooperation vs. exploitation?

**Core innovation:** Explicit relationship tracking with graduated strength (kin > tribe > ally > stranger > enemy) and dynamic updating based on interaction outcomes.

### 1.4 Why This Matters

**Theoretical:** Identifies minimal conditions for stable cooperation without assuming institutions

**Empirical:** Generates testable predictions about when partnerships form/dissolve

**Practical:** Reveals which relationship structures are robust vs. fragile under resource pressure

**Methodological:** Demonstrates hybrid rule-based + RL approach for studying emergent social phenomena

## 2. Research Questions (reorganized by relationship scale)

### 2.1 Dyadic Relationships: Formation & Maintenance
- What resource conditions trigger first cooperation between strangers?
- How do agents distinguish valuable partners from free-riders?
- What causes relationship dissolution? (scarcity, better options, betrayal)
- Do kin bonds outperform reciprocity-based partnerships?

### 2.2 Tribal Relationships: Scaling & Boundaries
- How do dyadic bonds aggregate into multi-agent tribes?
- What determines optimal tribe size? (too small = vulnerable, too large = coordination costs)
- What causes tribal splits vs. mergers?
- How does resource sharing decay with social distance within tribes?

### 2.3 Inter-Tribal Relationships: Cooperation vs. Exploitation
- What drives trade vs. autarky vs. raiding between tribes?
- Can voluntary trade become exploitative? (asymmetric power, information)
- Do market relationships weaken tribal identity or reinforce it?
- What makes alliances stable vs. temporary?

### 2.4 Cross-Cutting Questions
- How does innovation/specialization change relationship value over time?
- Do economic relationships transfer across contexts? (partner in hunting → partner in building)
- What's the role of reputation/memory in relationship stability?

## 3. Theoretical Foundation

### 3.1 Relationships as Graduated Circles

We model social bonds as a continuum rather than binary states:

**Relationship Strength Spectrum:**
- **Kin (0.9):** Strong genetic investment, unconditional sharing
- **Mate (0.85):** Reproductive bond, long-term cooperation
- **Tribal Core (0.6):** Daily cooperation, shared identity
- **Tribal Periphery (0.3):** Occasional cooperation, weak ties
- **Trade Partners (0.2):** Transactional, conditional on mutual benefit
- **Neutral (0.0):** No relationship, potential for either direction
- **Competitors (-0.3):** Resource rivalry, avoidance
- **Enemies (-0.7):** Active hostility, exclusion

**Dynamic Updating:** Relationship strength changes based on interaction outcomes:
- Successful cooperation → strength increases
- Failed cooperation (free-riding) → strength decreases  
- Resource sharing → strength maintenance cost
- Prolonged absence → strength decays

### 3.2 Homeostatic Pressure Creates Relationship Need

Agents don't form relationships for abstract "utility"—they form them because survival demands it:

- **Hunger** → Need hunting partners, food sharers
- **Shelter** → Need building assistance, territory defense
- **Specialization** → Need complementary skills (toolmaker needs hunter's materials)

Relationships are the solution to homeostatic pressure, not the goal themselves.

### 3.3 Hybrid Decision Architecture

**Rule-based (survival behaviors):**
- Eat when hungry, seek shelter when cold
- Basic movement and resource gathering

**RL-based (strategic relationship decisions):**
- Who to cooperate with?
- How much to share vs. hoard?
- When to join a tribe vs. remain independent?
- Which tribe to ally with for trade?

This allows computational efficiency while enabling emergent relationship strategies.

## 4. Implementation Roadmap

### 4.1 Iteration 1-2: Establishing Baseline (No Relationships)
**Goal:** Prove agents can survive as individualists to establish comparison point

**Metrics:**
- Population stability
- Resource distribution patterns
- Lifespan variance

### 4.2 Iteration 3-4: First Relationship Formation
**Goal:** Observe when/how first partnerships emerge

**New Mechanics:**
- Kinship tracking (parent-child bonds)
- Reciprocity memory (who helped me?)
- Resource sharing mechanics

**Research Focus:**
- What triggers first cooperation?
- Do kin bonds form before non-kin partnerships?
- How quickly do agents learn to detect free-riders?

**Key Metrics:**
- Percentage of agents in cooperative pairs
- Relationship formation rate over time
- Cooperation success rate (mutual benefit vs. exploitation)
- Resource sharing frequency by relationship type

### 4.3 Iteration 5: Tribal Network Formation
**Goal:** Understand how dyads scale into tribes

**New Mechanics:**
- Group identity tags (cultural markers)
- Collective resource pools
- Territory boundaries

**Research Focus:**
- What causes 2-agent partnerships to expand to N-agent tribes?
- How large do tribes grow before splitting?
- Do tribes form from kinship expansion or non-kin aggregation?
- How does resource sharing decay with social distance within tribes?

**Key Metrics:**
- Number and size distribution of tribes
- Within-tribe vs. between-tribe relationship strength
- Tribal membership stability (how often agents switch tribes)
- Resource pooling efficiency

### 4.4 Iteration 6: Inter-Tribal Relationships
**Goal:** Observe trade, alliance, and conflict between tribes

**New Mechanics:**
- Specialization by tribe (fishing village, farming settlement)
- Barter/trade system
- Alliance and rivalry tracking

**Research Focus:**
- Do complementary tribes trade or raid?
- Can trade relationships become exploitative?
- Do alliances stabilize or cycle through formation/dissolution?
- Does inter-tribal competition strengthen within-tribe bonds?

**Key Metrics:**
- Trade volume and frequency
- Price fairness (symmetric vs. asymmetric exchange)
- Alliance stability over time
- Conflict frequency and triggers

## 5. Expected Findings

[This section will be populated after implementation, but we can outline hypotheses:]

**Hypothesis 1:** Relationship formation requires reciprocity tracking—kinship alone insufficient for stable cooperation

**Hypothesis 2:** Tribes emerge when reciprocity networks reach ~15-20 agents (Dunbar's number analog)

**Hypothesis 3:** Inter-tribal trade stabilizes when both tribes have complementary specializations; otherwise raids dominate

**Hypothesis 4:** Relationship strength decay is logarithmic with social distance (steep dropoff after immediate kin, gradual decline for tribe/ally)

## 6. Contributions

**Theoretical:**
- First model tracing relationships from formation to tribal scaling to market complexity
- Identification of minimal conditions for stable cooperation
- Quantification of relationship strength decay across social distance

**Methodological:**
- Hybrid rule-based + RL architecture for relationship modeling
- Explicit relationship dynamics as primary research object
- Framework for testing relationship theories through simulation

**Practical:**
- Predictions about when partnerships stabilize vs. dissolve
- Insights into exploitation emergence from voluntary interaction
- Design patterns for building robust cooperative systems

## 7. Future Extensions

**Cultural Transmission:** How do relationship norms spread beyond direct interaction?

**Governance Emergence:** At what scale do relationship networks require enforcement mechanisms?

**Inequality Dynamics:** How do relationship structures concentrate or distribute wealth?

**Belief Systems:** Can non-economic bonds (shared identity, ritual) strengthen economic relationships?