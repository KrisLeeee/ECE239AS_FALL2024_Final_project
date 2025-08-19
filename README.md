# ECE239AS_FALL2024_Final_project

## Virtual Social Network Simulation Project – Summary

A social simulation framework with large language model agents.

We use sqlite3 to record all of our simulated content in a sql database.


### Simulation Engine

- LLM Engine: GPT-4o-mini  
- Multi-agent environment powered by LLM-based generative agents


### Agent Design

- News Agents (2 total): Generate real and fake news  
- User Agents (20 total): Each with persona attributes (gender, age, profession, interests, personal traits), reacting to content via the LLM


### Action Space

- Mimicing text based SNS : X (Twitter)
  - Post, Like, Share, Flag, Follow, Comment


### Diffusion Model

- Independent Cascade Model (ICM)  
  - When content reaches a user, further propagation probability is determined by that user’s influence score  
  - Higher influence → higher exposure reach  
  - Probabilistic propagation at each step controls spread speed and scope


### LLM Utilization

- Behavior Decisions: For each exposed user, the LLM receives persona + past actions and generates realistic next actions (like, share, flag, etc.)  
- Post-Simulation Interviews: After simulation, LLM agents are interviewed with their persona + action logs to explain reasoning, trust, and perceptions


### Result Analysis

- Influence Distribution: A few high-influence agents dominated diffusion (2 agents with scores >0.4 drove nearly half of all reactions)  
- Content Dynamics:  
  - Real news → more direct engagement (likes, comments, shares)  
  - Fake news → spread indirectly via summaries or reposts  
  - Mixed Environment Effect: When real and fake news coexist, overall flagging rates dropped, suggesting confusion in identifying misinformation









