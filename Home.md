# Welcome to our CMPE 492 Senior Project Wiki

**Project Title:** An Experimental Evaluation of LLM-Assisted Hierarchical Reinforcement Learning

**Course:** CMPE 492 - Senior Project, Spring 2026

**Institution:** Boğaziçi University, Department of Computer Engineering

## Project Team

* **Onur Küçük**
* **Yusuf Akdoğan**

**Project Advisor:** **Emre Uğur**

---

## Project Overview

Traditional Reinforcement Learning (RL) frameworks struggle with long-horizon tasks due to sparse rewards and the massive computational burden of managing both high-level planning and low-level execution simultaneously.

This project aims to implement, evaluate, and analyze the **LLM-Guided Reinforcement Learning (LGRL)** framework. LGRL introduces a bi-level architecture that leverages Large Language Models (LLMs) to decompose complex, high-level missions into manageable, sequential subgoals. This approach decouples cognitive planning from grounded action execution.

### Core Objectives

1. **Implementation of the LGRL Architecture:** Develop a dual-stream Actor-Critic (PPO) agent capable of processing both visual observations and LLM-generated textual subgoals.
2. **Integration of Progress-Aware Rewards:** Implement a custom reward scaffolding system that provides partial rewards upon the completion of intermediate subgoals to accelerate agent convergence.
3. **Experimental Evaluation:** Train and test the framework within the interactive `Minigrid` environment across multiple difficulty levels (e.g., `GoToDoor`, `KeyCorridor`, `UnlockPickup`).
4. **Ablation Studies:** Conduct comparative analyses against standard baseline RL agents and "Reasoning-Only" agents to empirically validate the impact of LLM guidance and subgoal-specific rewards on task success rates and efficiency.

---

## Repository Structure & Navigation

This repository is used to manage the versioned code, track progress via issues and milestones, and house all project documentation.

* **[Project Plan](https://github.com/yusufakdogan0/Cmpe492-Senior-Project/wiki/Project-Plan):** General development roadmap for CMPE 492 senior project
* **[Milestone 1 Plan](https://github.com/yusufakdogan0/Cmpe492-Senior-Project/wiki/Milestone-1-Plan):** A detailed breakdown of our planned development timeline before March 30.
* **[Code Repository](https://github.com/yusufakdogan0/Cmpe492-Senior-Project):** The main codebase, including environment wrappers, the PPO agent, and LLM API integrations.

## Reference Papers

* Yang, F.; Liu, J.; Li, K. *LLM-Guided Reinforcement Learning for Interactive Environments*. Mathematics 2025, 13, 1932.