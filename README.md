# Queueing System Simulation & Performance Analysis

## Overview
This project studies how waiting time and service efficiency change under different queue configurations using queueing theory and simulation.  
The goal is to understand how system design choices—such as the number of service counters and queue discipline—affect customer waiting time and congestion in real-world service systems like banks, hospitals, or help desks.

---

## Problem Statement
In many service systems, customers experience long waiting times due to limited service capacity or inefficient queue management.  
This project analyzes such systems by simulating customer arrivals and services and comparing different operational scenarios to identify better management strategies.

---

## Objectives
- Model customer arrival and service processes
- Simulate queue behavior using Python
- Compare:
  - Single-server vs multi-server systems
  - FIFO vs priority-based queues
- Draw managerial insights to reduce waiting time and improve efficiency

---

## Dataset
A **synthetic queueing dataset** was used to ensure internal consistency and correct parameter estimation.

The dataset includes:
- Arrival times
- Service times
- Waiting times
- Queue length at arrival

All time values are measured in **minutes**.

A synthetic dataset was chosen because real-world logs often contain inconsistent timestamps, while simulation studies require clean and reliable arrival and service data.

---

## Methodology
- Inter-arrival times and service times are modeled using **exponential distributions**, which are commonly used to represent random and memoryless processes.
- Arrival rate (λ) is computed from average inter-arrival time.
- Service rate (μ) is computed from average service time.
- A discrete-event simulation is implemented to imitate real queue behavior.

---

## Simulation Scenarios
The following scenarios were analyzed:

1. **Single Server + FIFO**
2. **Two Servers + FIFO**
3. **Single Server + Priority Queue**
4. **Two Servers + Priority Queue**

Each scenario was simulated under identical arrival and service conditions to allow fair comparison.

---

## Key Findings
- Increasing the number of servers significantly reduces average waiting time.
- FIFO queues provide fair service to all customers.
- Priority queues reduce waiting time for critical customers but increase waiting time for regular customers.
- Increasing service capacity has a greater impact on reducing congestion than changing queue discipline alone.

---

## Managerial Insights
- Adding service counters during peak hours is an effective way to reduce congestion.
- A single shared queue feeding multiple servers improves fairness and utilization.
- Priority queues should be used only when customer urgency differs (e.g., hospitals).
- Capacity planning should consider variations in arrival rates across time.

---

## Tools Used
- Python
- NumPy
- Pandas
- Jupyter Notebook

---

## How to Run
1. Open the Jupyter notebook (`Queueing_System_Simulation.ipynb`)
2. Run all cells sequentially
3. View simulation results and comparisons

---

## Conclusion
This project demonstrates how queueing simulation can be used as a decision-support tool for designing efficient service systems.  
By comparing different queue configurations, it highlights the trade-offs between fairness, efficiency, and service prioritization.

---

## Author
Soham Parsai
