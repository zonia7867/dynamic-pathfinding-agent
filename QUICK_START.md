# Quick Start Guide - Dynamic Pathfinding Agent

## Installation

1. **Navigate to project directory:**
   ```bash
   cd "g:\My projects\Dynamic PathFinding agent"
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application:**
   ```bash
   python main.py
   ```

## Interface Overview

### Main Grid Area (Left Side)
- **Blue Circle (•)**: Start position
- **Orange Circle (•)**: Goal position  
- **Green Path**: Final calculated path
- **Red Cells**: Visited/explored nodes
- **Yellow Cells**: Frontier nodes (in priority queue)
- **Black Cells**: Obstacles/walls
- **Cyan Circle (•)**: Agent position (in dynamic mode)

### Control Buttons (Right Side)
- **Find Path**: Execute the pathfinding algorithm
- **Clear Map**: Remove all obstacles
- **Generate 30%**: Create random obstacles (30% density)
- **Reset**: Clear everything and restart
- **A* ↔ GBFS**: Toggle algorithm
- **Manhattan**: Toggle heuristic
- **Dynamic ON/OFF**: Enable/disable dynamic mode

### Metrics Dashboard (Bottom Right)
- **Algorithm**: Current pathfinding algorithm
- **Heuristic**: Current distance heuristic
- **Nodes Visited**: Number of expanded nodes
- **Path Cost**: Total path length
- **Execution Time**: Computation time in milliseconds
- **Grid**: Current grid dimensions
- **State**: Current application state

## Usage Scenarios

### Scenario 1: Basic Pathfinding

1. **Create obstacles** by middle-clicking on grid cells
2. **Set start node** by left-clicking on the starting position
3. **Set goal node** by right-clicking on the destination
4. **Choose algorithm** using the toggle button (A* recommended)
5. **Choose heuristic** using the Manhattan/Euclidean button
6. **Click "Find Path"** to calculate the route
7. **View results** in the metrics dashboard

**Best For**: Understanding how algorithms explore spaces and find optimal paths

### Scenario 2: Algorithm Comparison

1. **Create a map** with obstacles (use "Generate 30%")
2. **Run with A* and Manhattan** - note execution time and nodes visited
3. **Click Reset** to clear search state
4. **Switch to GBFS** using toggle button
5. **Click "Find Path"** again
6. **Compare metrics** between algorithms

**Key Observations**:
- A* explores fewer nodes (more intelligent)
- GBFS is faster but may give suboptimal paths
- Execution times vary based on heuristic quality

### Scenario 3: Dynamic Obstacle Avoidance

1. **Create a simple map** (you can use "Clear Map" then manually place obstacles)
2. **Set start and goal** nodes
3. **Enable Dynamic Mode** by clicking the "Dynamic OFF" button
4. **Click "Find Path"**
5. **Watch** as:
   - Agent follows the calculated path (cyan circle)
   - New obstacles spawn randomly
   - Agent automatically replans when blocked

**What's Happening**:
- Obstacles spawn with 2% probability each step
- When path is blocked, agent replans from current position
- New path is calculated in real-time

### Scenario 4: Heuristic Evaluation

1. **Generate obstacles** (30% density)
2. **Test Manhattan distance** with A*:
   - Note execution time
3. **Reset** (clear search data)
4. **Switch to Euclidean** distance
5. **Click "Find Path"** again
6. **Compare results**

**Key Insights**:
- Manhattan is more accurate for grid-based movement
- Euclidean is a geometric approximation
- Better heuristics find paths faster with fewer explored nodes

## Mouse Controls

| Action | Effect |
|--------|--------|
| **Left Click** | Set start node (blue) |
| **Right Click** | Set goal node (orange) |
| **Middle Click** | Toggle obstacle at position |

## Tips & Tricks

### Performance
- **Larger grids** (50x50+) take longer to compute
- **A* is optimal** but slower on very dense maps
- **GBFS is faster** if you don't need the shortest path
- **Manhattan distance** is faster than Euclidean

### Grid Design
- **Ensure start ≠ goal** or algorithm will return immediately
- **Keep densities moderate** (20-40%) for realistic scenarios
- **Test on clear grids first** to understand algorithm behavior
- **Use "Generate 30%"** for consistent test conditions

### Dynamic Mode
- **Start with simple maps** to see replanning clearly
- **Increase spawn rate** by modifying `src/gui.py` for more action
- **Watch metrics change** as replanning occurs
- **Enable multiple times** to test different paths

### Learning
1. **Start with A* + Manhattan** - proven optimal combination
2. **Try GBFS** to understand trade-offs
3. **Compare heuristics** to see their impact
4. **Enable dynamic mode** to see real-world challenges
5. **Create different obstacles** to test edge cases

## Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| No path found when one exists | Move start/goal or reduce obstacles |
| Path seems long/inefficient | Check algorithm is A* not GBFS |
| Program is slow | Reduce grid size or obstacle density |
| Obstacles won't place | Make sure you're clicking grid cells, not interface |
| Start/goal keep moving | Remember: left-click for start, right-click for goal |

## Advanced Customization

### Modifying Grid Size
Edit `src/gui.py` in PathFindingGUI.__init__():
```python
self.grid_rows = 30  # Change from 20 to 30
self.grid_cols = 30  # Change from 20 to 30
```

### Changing Spawn Rate (Dynamic Mode)
Edit `src/gui.py` in PathFindingGUI.__init__():
```python
self.dynamic_obstacle_spawn_rate = 0.05  # 5% instead of 2%
```

### Adjusting Colors
Edit `src/gui.py` in the Colors class:
```python
colors = {
    'green': (0, 255, 0),  # Change path color to bright green
    ...
}
```

## Algorithm Complexity

### A* Search
- **Time**: O(b^d) where b=branching factor, d=depth
- **Space**: O(b^d)
- **Optimality**: Yes (with admissible heuristic)
- **Completeness**: Yes

### Greedy Best-First Search
- **Time**: O(b^d) 
- **Space**: O(b^d)
- **Optimality**: No
- **Completeness**: No

### Heuristics
- **Manhattan**: $D = |x_1 - x_2| + |y_1 - y_2|$
- **Euclidean**: $D = \sqrt{(x_1 - x_2)^2 + (y_1 - y_2)^2}$

## Testing Your Implementation

Run the test suite:
```bash
python test_algorithms.py
```

This validates all core functionality:
- Basic pathfinding
- Obstacle avoidance
- GBFS vs A*
- Dynamic replanning
- Unreachable goals

## Next Steps

1. **Master the interface** - try all button combinations
2. **Create custom maps** - place obstacles strategically
3. **Compare algorithms** - understand their trade-offs
4. **Explore dynamic mode** - see real-time replanning
5. **Modify parameters** - customize for your use case
6. **Analyze metrics** - understand performance characteristics

## File Reference

- `main.py` - Application entry point
- `src/grid.py` - Grid and Node classes
- `src/algorithms.py` - A* and GBFS implementations
- `src/heuristics.py` - Distance heuristics
- `src/gui.py` - Pygame interface
- `src/config.py` - Configuration settings
- `src/visualization.py` - Advanced visualization utilities
- `test_algorithms.py` - Test suite
- `requirements.txt` - Python dependencies
- `README.md` - Full documentation

## Support

For questions or issues:
1. Check the docstrings in source files
2. Review the test_algorithms.py for examples
3. Modify config.py for customization
4. Read algorithm comments in algorithms.py

Enjoy exploring pathfinding algorithms! 🎯
