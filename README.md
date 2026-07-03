 🚦 Traffic Signal Time Optimizer using Genetic Algorithm

An interactive web application that uses a **Genetic Algorithm (GA)** to optimize traffic signal timings at a four-way intersection. The system dynamically allocates green signal durations based on traffic density to minimize overall vehicle waiting time while satisfying timing constraints.

 📌 Overview

Traditional traffic signals use fixed timings that cannot adapt to changing traffic conditions. This project applies a Genetic Algorithm to compute optimal green signal durations for each lane according to traffic density, improving traffic flow and reducing waiting time. :contentReference[oaicite:1]{index=1}

The project includes:
- A Genetic Algorithm implementation
- Interactive web-based visualization
- Multiple predefined traffic scenarios
- Adjustable GA parameters
- Fitness convergence graph


 ✨ Features

- 🚗 Dynamic traffic signal optimization
- 📊 Interactive traffic density input
- ⚙ Adjustable GA parameters
- 📈 Fitness convergence visualization
- 🎯 Constraint-aware optimization
- 🧬 Selection, crossover, mutation, and elitism
- 📱 Responsive web interface

 🧬 Genetic Algorithm Workflow

1. Generate an initial population
2. Evaluate fitness of each solution
3. Select the best-performing individuals
4. Perform crossover
5. Apply mutation
6. Normalize solutions to satisfy constraints
7. Preserve the best individual (elitism)
8. Repeat for multiple generations

 ⚙ Algorithm Parameters

| Parameter | Value |
|-----------|-------|
| Number of Lanes | 4 |
| Total Cycle Time | 120 seconds |
| Population Size | 50 |
| Generations | 100 |
| Mutation Rate | 0.2 |
| Minimum Green Time | 10 seconds |
| Maximum Green Time | 50 seconds |

📂 Traffic Scenarios

The application includes five predefined datasets:

- Normal Traffic
- Lane 1 Heavy
- Balanced Traffic
- Lane 2 Heavy
- Lane 3 Heavy

Users can also manually adjust traffic density values using sliders.

 💻 Technologies Used

- HTML
- CSS
- JavaScript
- Chart.js
- Genetic Algorithm

 📈 Optimization Objective

The goal is to:

- Minimize total vehicle waiting time
- Allocate more green time to high-density lanes
- Maintain a constant signal cycle of 120 seconds
- Ensure every lane receives a safe minimum green duration

 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/tanishkarsh/genetic-algorithm.git
```

2. Open the project folder

3. Open `index.html` in your browser

No installation or dependencies are required.

---

## 📸 Screenshots

Add screenshots of:

- Home Page
- Different Traffic Scenarios
- Optimized Signal Timings
- Fitness Convergence Graph

Example:

```
screenshots/
    home.png
    scenario1.png
    scenario2.png
```

 📁 Project Structure


genetic-algorithm/
│
├── index.html
├── style.css
├── script.js
├── README.md
└── screenshots/



📚 Future Improvements

- Real-time traffic sensor integration
- Machine learning-based traffic prediction
- Multi-intersection optimization
- Emergency vehicle priority
- Adaptive traffic management using IoT


 👩‍💻 Author

Tanishka Kumar

B.Tech Mathematics & Computing  
Netaji Subhas University of Technology (NSUT)

GitHub: https://github.com/tanishkarsh
