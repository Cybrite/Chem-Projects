# Controller Comparison for Chemical Engineering Processes

A Python-based simulation tool for comparing PI, PD, and PID controllers applied to a first-order chemical process system.

## Overview

This project demonstrates the performance differences between three common feedback control strategies:

- **PI (Proportional-Integral)** - Eliminates steady-state error
- **PD (Proportional-Derivative)** - Improves transient response
- **PID (Proportional-Integral-Derivative)** - Combines benefits of both

The simulation uses a first-order transfer function `G(s) = 1/(10s + 1)` representing a typical chemical process.

## Requirements

```bash
pip install control matplotlib numpy
```

## Controller Parameters

- **Kp** (Proportional gain): 2
- **Ki** (Integral gain): 0.5
- **Kd** (Derivative gain): 1

## Usage

Run the simulation:

```bash
python Controllers.py
```

The script will:

1. Generate a **step response plot** comparing all three controllers
2. Display **performance metrics** (rise time, overshoot, settling time) in the console
3. Show a **bar chart** visualizing the performance comparison

## Output

### Performance Metrics

- **Rise Time**: Time to reach steady state
- **Overshoot**: Peak overshoot percentage
- **Settling Time**: Time to settle within 2% of final value

### Visualizations

- Step response curves for visual comparison
- Bar chart showing quantitative performance differences

## Application

This tool is useful for:

- Chemical engineering process control design
- Understanding controller tuning effects
- Educational demonstrations of control theory
- Selecting appropriate controllers for process applications

## Process Model

**Transfer Function**: `G(s) = 1/(10s + 1)`

- First-order system
- Time constant: 10 seconds
- Gain: 1

## License

Open source - free to use and modify.
