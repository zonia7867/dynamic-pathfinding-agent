# API Documentation - Dynamic Pathfinding Agent

## Table of Contents
1. [Grid Module](#grid-module)
2. [Algorithms Module](#algorithms-module)
3. [Heuristics Module](#heuristics-module)
4. [GUI Module](#gui-module)
5. [Configuration Module](#configuration-module)
6. [Visualization Module](#visualization-module)

---

## Grid Module (`src/grid.py`)

### NodeType Enum
Represents the type of a cell in the grid.

```python
class NodeType(Enum):
    EMPTY = 0      # Walkable empty cell
    OBSTACLE = 1   # Wall/impassable
    START = 2      # Starting position
    GOAL = 3       # Target position
```

### Node Class
Represents a single cell in the pathfinding grid.

#### Constructor
```python
Node(x: int, y: int, node_type: NodeType = NodeType.EMPTY)
```

#### Attributes
- `x`, `y` (int): Coordinates in grid
- `node_type` (NodeType): Type of node
- `g` (float): Cost from start node
- `h` (float): Heuristic cost to goal
- `f` (float): Total evaluation (g + h or h)
- `parent` (Node): Previous node in path
- `in_open`, `in_closed` (bool): Open/closed set membership

#### Methods
```python
# Reset all search-related attributes
reset() -> None

# Check equality based on coordinates
__eq__(other: object) -> bool

# Get hash for use in sets/dicts
__hash__(self) -> int

# Compare by f value for priority queue
__lt__(other: Node) -> bool
```

### Grid Class
Represents the complete grid environment.

#### Constructor
```python
Grid(rows: int, cols: int)
```
Initialize a grid with given dimensions.

#### Methods

##### Node Access
```python
get_node(x: int, y: int) -> Optional[Node]
# Get a node by coordinates, returns None if out of bounds

is_walkable(x: int, y: int) -> bool
# Check if a position is walkable (not an obstacle)
```

##### Start/Goal Management
```python
set_start(x: int, y: int) -> bool
# Set the start node, returns False if invalid position

set_goal(x: int, y: int) -> bool
# Set the goal node, returns False if invalid position
```

##### Obstacle Management
```python
set_obstacle(x: int, y: int, is_obstacle: bool) -> bool
# Place or remove obstacle at position
# Returns False if position is start/goal or out of bounds

clear_obstacles() -> None
# Remove all obstacles from grid

generate_random_obstacles(obstacle_density: float = 0.3) -> None
# Create random obstacles (0.0-1.0 density)
# Raises ValueError if density out of range

spawn_random_obstacle() -> Optional[Node]
# Spawn single random obstacle, returns None if no space
```

##### Navigation
```python
get_neighbors(x: int, y: int, diagonal: bool = False) -> List[Node]
# Get walkable neighbors (4-directional or 8-directional)

is_path_blocked(path: List[Tuple[int, int]]) -> bool
# Check if any node in path is obstacle

find_first_blocked_index(path: List[Tuple[int, int]]) -> int
# Find first blocked node in path, returns -1 if none blocked
```

##### State Management
```python
reset_search_state() -> None
# Reset search attributes for all nodes

display() -> str
# Return string representation of grid
# S=start, G=goal, #=obstacle, .=empty
```

#### Properties
- `rows` (int): Number of rows
- `cols` (int): Number of columns
- `grid` (List[List[Node]]): 2D node array
- `start_node` (Optional[Node]): Start position
- `goal_node` (Optional[Node]): Goal position

---

## Algorithms Module (`src/algorithms.py`)

### AlgorithmType Enum
```python
class AlgorithmType(Enum):
    A_STAR = "A* Search"                          # Optimal informed search
    GBFS = "Greedy Best-First Search"             # Faster, non-optimal
```

### SearchMetrics Class
Tracks algorithm performance metrics.

#### Attributes
```python
nodes_visited: int                # Count of explored nodes
nodes_expanded: int               # Count of expanded nodes
start_time: float                 # Unix timestamp at start
end_time: float                   # Unix timestamp at end
path_cost: float                  # Total cost of path
path_length: int                  # Number of nodes in path
```

#### Properties
```python
execution_time: float             # (end_time - start_time) * 1000 (ms)
```

### PathFinder Class
Main pathfinding algorithm implementation.

#### Constructor
```python
PathFinder(grid: Grid, algorithm: AlgorithmType, heuristic: HeuristicType)
```

#### Methods
```python
def find_path() -> Optional[List[Tuple[int, int]]]:
    """
    Find path from start to goal.
    
    Returns:
        List of (x, y) coordinates from start to goal, or None if no path.
    
    Side Effects:
        - Resets grid search state
        - Populates metrics attribute
        - Updates frontier_nodes and visited_nodes sets
    """

def replan_from_position(x: int, y: int) -> Optional[List[Tuple[int, int]]]:
    """
    Replan from current position to goal.
    
    Args:
        x, y: Current agent position
    
    Returns:
        List of (x, y) coordinates from position to goal, or None.
    """
```

#### Attributes
```python
grid: Grid                        # Reference to grid
algorithm: AlgorithmType          # Algorithm type (A_STAR or GBFS)
heuristic: HeuristicType          # Heuristic type
heuristic_fn: Callable            # Heuristic function
metrics: SearchMetrics            # Algorithm metrics
frontier_nodes: set               # Nodes in open set (frontier)
visited_nodes: set                # Nodes in closed set (visited)
```

---

## Heuristics Module (`src/heuristics.py`)

### HeuristicType Enum
```python
class HeuristicType(Enum):
    MANHATTAN = "Manhattan Distance"      # |x1-x2| + |y1-y2|
    EUCLIDEAN = "Euclidean Distance"      # sqrt((x1-x2)^2 + (y1-y2)^2)
```

### Heuristic Functions

```python
def manhattan_distance(x1: float, y1: float, x2: float, y2: float) -> float:
    """
    Calculate Manhattan (taxicab) distance.
    
    Formula: D_manhattan = |x1 - x2| + |y1 - y2|
    
    Better for: Grid-based movement (4-directional)
    Admissible: Yes
    """

def euclidean_distance(x1: float, y1: float, x2: float, y2: float) -> float:
    """
    Calculate Euclidean (straight-line) distance.
    
    Formula: D_euclidean = sqrt((x1 - x2)^2 + (y1 - y2)^2)
    
    Better for: Geometric approximation
    Admissible: Yes (with grid-based movement)
    """

def get_heuristic(heuristic_type: HeuristicType) -> Callable:
    """
    Get heuristic function by type.
    
    Returns:
        A callable heuristic function(x1, y1, x2, y2) -> float
    """
```

---

## GUI Module (`src/gui.py`)

### Colors Class
Color constants for UI elements.

```python
class Colors:
    WHITE = (255, 255, 255)
    BLACK = (0, 0, 0)
    RED = (200, 0, 0)
    GREEN = (0, 200, 0)
    BLUE = (0, 0, 200)
    YELLOW = (255, 255, 0)
    # ... more colors
```

### Button Class
Simple clickable UI element.

#### Constructor
```python
Button(x: int, y: int, width: int, height: int, text: str, color: Tuple)
```

#### Methods
```python
draw(screen: pygame.Surface, font: pygame.font.Font) -> None
    # Draw button on screen

is_clicked(pos: Tuple[int, int]) -> bool
    # Check if position is within button bounds

update_hover(pos: Tuple[int, int]) -> None
    # Update hover state for visual feedback
```

### UIState Enum
```python
class UIState(Enum):
    IDLE = 1            # Waiting for user action
    EDITING = 2         # User editing map
    SEARCHING = 3       # Algorithm running
    FINISHED = 4        # Algorithm completed
    DYNAMIC_MODE = 5    # Dynamic obstacle mode active
```

### PathFindingGUI Class
Main application window and logic.

#### Constructor
```python
PathFindingGUI(width: int = 1200, height: int = 800)
```

#### Main Methods
```python
def run() -> None:
    """Start the main application loop."""

def handle_events() -> bool:
    """
    Process user input.
    
    Returns:
        False if user quit, True otherwise.
    """

def update() -> None:
    """Update game logic (animation, dynamic mode, etc)."""

def draw() -> None:
    """Render graphics to screen."""
```

#### Configuration Attributes
```python
grid_rows: int                    # Grid height in cells
grid_cols: int                    # Grid width in cells
cell_size: int                    # Pixel size of each cell

algorithm: AlgorithmType          # Current algorithm
heuristic: HeuristicType          # Current heuristic

dynamic_mode: bool                # Dynamic obstacle spawning enabled
dynamic_obstacle_spawn_rate: float # Probability per step (0.0-1.0)
```

---

## Configuration Module (`src/config.py`)

### GridConfig Dataclass
```python
@dataclass
class GridConfig:
    default_rows: int = 20
    default_cols: int = 20
    cell_size: int = 24
    allow_diagonal_movement: bool = False
```

### AlgorithmConfig Dataclass
```python
@dataclass
class AlgorithmConfig:
    default_algorithm: str = "A_STAR"
    default_heuristic: str = "MANHATTAN"
```

### DynamicConfig Dataclass
```python
@dataclass
class DynamicConfig:
    enabled_by_default: bool = False
    obstacle_spawn_rate: float = 0.02
    max_obstacles_per_step: int = 1
    respawn_interval: int = 1
```

### Config Management Functions
```python
def get_config() -> Config:
    """Get global configuration instance."""

def set_config(config: Config) -> None:
    """Set global configuration instance."""
```

---

## Visualization Module (`src/visualization.py`)

### PathAnimation Class
Handles smooth path animation.

```python
@dataclass
class PathAnimation:
    path: List[Tuple[int, int]]
    speed: float = 1.0              # Steps per second
    
    def update() -> Optional[Tuple[int, int]]:
        """Get current position, return None if finished."""
    
    def reset() -> None:
        """Reset animation to start."""
    
    def pause() -> None:
        """Pause animation."""
    
    def resume() -> None:
        """Resume animation."""
    
    def get_progress() -> float:
        """Get progress (0.0 to 1.0)."""
```

### StatisticsTracker Class
Tracks algorithm performance history.

```python
class StatisticsTracker:
    def record_execution(algorithm: str, heuristic: str, 
                        nodes_visited: int, path_cost: float,
                        execution_time: float) -> None:
        """Record algorithm execution data."""
    
    def get_average_time(algorithm: Optional[str] = None) -> float:
        """Get average execution time."""
    
    def get_average_nodes_visited(algorithm: Optional[str] = None) -> float:
        """Get average nodes visited."""
    
    def clear() -> None:
        """Clear all statistics."""
```

### HeatmapData Class
Generate exploration heatmaps.

```python
class HeatmapData:
    def __init__(rows: int, cols: int):
        """Create heatmap for grid."""
    
    def record_exploration(x: int, y: int, count: int = 1) -> None:
        """Record node exploration."""
    
    def get_normalized_value(x: int, y: int) -> float:
        """Get normalized value (0.0-1.0)."""
    
    def reset() -> None:
        """Clear heatmap data."""
```

---

## Usage Examples

### Basic Pathfinding
```python
from grid import Grid
from algorithms import PathFinder, AlgorithmType
from heuristics import HeuristicType

# Create grid
grid = Grid(20, 20)
grid.set_start(0, 0)
grid.set_goal(19, 19)
grid.generate_random_obstacles(0.3)

# Find path
pathfinder = PathFinder(grid, AlgorithmType.A_STAR, HeuristicType.MANHATTAN)
path = pathfinder.find_path()

# Access metrics
print(f"Path length: {len(path)}")
print(f"Nodes visited: {pathfinder.metrics.nodes_visited}")
print(f"Time: {pathfinder.metrics.execution_time}ms")
```

### Dynamic Replanning
```python
# After finding initial path
if path and grid.is_path_blocked(path):
    # Replan from agent position
    new_path = pathfinder.replan_from_position(agent_x, agent_y)
```

### GUI Integration
```python
from gui import PathFindingGUI

app = PathFindingGUI()
app.run()
```

---

## Performance Notes

### A* Search
- **Best when**: You need optimal shortest paths
- **Time Complexity**: O(b^d) where b is branching factor
- **Explores**: Fewer nodes than GBFS (more intelligent)
- **Heuristic Impact**: Large - better heuristics = fewer nodes

### GBFS (Greedy Best-First)
- **Best when**: Speed is more important than optimality
- **Time Complexity**: O(b^d)
- **Explores**: Fewer nodes initially but may backtrack
- **Heuristic Impact**: Critical - poor heuristic = poor performance

### Heuristic Quality
- **Manhattan**: Better for grid-based movement
- **Euclidean**: Good geometric approximation
- Manhattan ≈ 1.4x × Euclidean on average

---

## Extension Points

### Adding New Heuristics
```python
# Add to heuristics.py
def diagonal_distance(x1, y1, x2, y2):
    dx = abs(x1 - x2)
    dy = abs(y1 - y2)
    return max(dx, dy)

# Add to HeuristicType enum
DIAGONAL = "Diagonal Distance"
```

### Supporting Diagonal Movement
```python
# In PathFinder.find_path(), change:
neighbors = self.grid.get_neighbors(current.x, current.y, diagonal=True)
```

### Custom Node Costs
```python
# Modify Grid or Node class to support:
# - Terrain types (grass=1, water=2, etc)
# - Movement modifiers
# - Variable movement costs
```

---

## Debugging Tips

### Visualize Search Progress
```python
# In PathFinder, print while searching:
print(f"Expanded {current}, f={current.f}")
```

### Test Heuristics
```python
h_manhattan = manhattan_distance(0, 0, 9, 9)  # Should be 18
h_euclidean = euclidean_distance(0, 0, 9, 9)  # Should be ~12.7
```

### Validate Paths
```python
# Check path continuity
for i in range(len(path)-1):
    x1, y1 = path[i]
    x2, y2 = path[i+1]
    if max(abs(x2-x1), abs(y2-y1)) != 1:
        print(f"Invalid path segment: {path[i]} -> {path[i+1]}")
```

---

## References

- A* Algorithm: https://en.wikipedia.org/wiki/A*_search_algorithm
- Best-First Search: https://en.wikipedia.org/wiki/Best-first_search
- Heuristics: https://en.wikipedia.org/wiki/Heuristic_(computer_science)
- Pathfinding: https://www.redblobgames.com/pathfinding/

---

## Version Info

- **Version**: 1.0
- **Python**: 3.8+
- **Dependencies**: pygame 2.5+
- **Last Updated**: February 2026
