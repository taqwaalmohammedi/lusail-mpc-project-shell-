# Lusail MPC Simulation

Hey everyone ,  
This repo has my work on GPU testing and Model Predictive Control (MPC) for the Lusail Shell Eco Marathon track. I wanted to make sure our code runs properly on GPU and then build a controller that can track speed, respect constraints, and measure energy use.

---

## What's inside

- **gpu_test.ipynb** → a simple notebook to check if the GPU is working. It does some tensor math, matrix multiplication, and even a small velocity simulation just to prove everything runs on CUDA.
- **MPC_Shell.ipynb** → the main notebook where the MPC pipeline lives. It handles:
  - Track preprocessing (geometry, curvature, slope)
  - Speed target shaping
  - Throttle optimization with constraints
  - Energy logging and plots

---

## Goals

- Test GPU performance so we know our environment is ready  
- Build an MPC controller that can follow a target speed while respecting limits  
- Compare MPC results with simpler baseline controllers  
- Track energy usage to see efficiency differences  

---

## Results (example run)

- Average speed: ~36 m/s  
- Average throttle: ~0.28  


The plots show speed tracking vs target, throttle behavior, acceleration limits, and energy usage over the track.

---

## How to run it

1. Clone the repo:
   ```bash
   git clone https://github.com/yourusername/lusail-mpc-simulation.git
   cd lusail-mpc-simulation
