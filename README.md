# Project
## Overview

This project develops a **Mixed Integer Linear Programming (MILP)** optimization model for a Container Freight Station (CFS) consolidation hub in Vietnam. The model optimizes the allocation of pallets from multiple customers into containers for international shipping, maximizing total profit while respecting operational constraints.

## Problem Statement

A Container Freight Station serves as a consolidation hub where pallets from multiple customers are received, stored, and loaded into containers for shipping to international destinations (Singapore, Shanghai, Busan). The facility must optimize:

- **Pallet-to-container allocation** across multiple cargo types and container sizes
- **Container scheduling** to meet customer delivery time windows
- **Warehouse storage capacity** constraints by cargo type
- **Revenue vs. cost trade-offs** for profit maximization

### Key Challenges

1. **Heterogeneous Cargo**: Three types of goods (Cold, Fragile, Normal) with different storage requirements
2. **Multiple Destinations**: Weekly departures to Singapore, Shanghai, and Busan
3. **Container Selection**: Choice between 20ft (8 pallets, 20 tons) and 40ft (20 pallets, 25 tons)
4. **Time Constraints**: Customer-specified shipping weeks with up to 1-week delay tolerance
5. **Warehouse Capacity**: Limited storage space segregated by cargo type

## Methodology

### Model Type
- **Formulation**: Mixed Integer Linear Programming (MILP)
- **Framework**: Pyomo ConcreteModel
- **Solver**: CBC (COIN-OR Branch and Cut)
- **Planning Horizon**: 4 weeks

### Decision Variables

| Variable | Description |
|----------|-------------|
| `x[p,c]` | Binary variable: 1 if pallet p is assigned to container c |
| `n[d,w,s]` | Number of containers of size s shipped to destination d in week w |
| `reject[p]` | Binary variable: 1 if pallet p is rejected |

### Objective Function

```
Maximize: Total Revenue - Container Shipping Costs - Rejection Penalties
```

### Key Constraints

- **Container Capacity**: Physical pallet count and weight limits per container
- **Delivery Time Windows**: Maximum 1-week delay from customer request
- **Warehouse Storage**: Cargo type-specific capacity limits
- **Single Assignment**: Each pallet assigned to at most one container
- **Container Utilization**: Containers only used if pallets assigned

## Project Structure

```
CFS-Optimization/
├── README.md                              # This file
├── CFS_Optimization_Pyomo_CBC_1_2.ipynb  # Main analysis notebook
├── CFS_Optimization_Data_(1).xlsx         # Input data file
└── LICENSE                                 # MIT License
```

## Files Description

### CFS_Optimization_Pyomo_CBC_1_2.ipynb
Comprehensive Jupyter notebook containing:
- Problem formulation and business context
- Data loading and preprocessing
- MILP model implementation in Pyomo
- Constraint definitions
- Optimization execution with CBC solver
- Results analysis and visualization
- Sensitivity analysis on container costs
- Business insights and recommendations

### CFS_Optimization_Data_(1).xlsx
Excel file containing input parameters:
- Pallet details (weight, cargo type, customer, arrival week, destination request)
- Container specifications (capacity, costs)
- Customer-specific revenue rates
- Warehouse capacity constraints
- Shipping costs to each destination

## Requirements

```
Python >= 3.11
pyomo >= 6.0
pyomo-core
cbcpy
pandas
numpy
matplotlib
openpyxl
```

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/CFS-Optimization.git
cd CFS-Optimization

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Alternatively, install packages individually
pip install pyomo pandas numpy matplotlib openpyxl
```

### CBC Solver Installation

```bash
# On macOS with Homebrew
brew install cbc

# On Linux (Ubuntu/Debian)
apt-get install coinor-cbc coinor-libcbc-dev

# On Windows
# Download from: https://github.com/coin-or/Cbc/releases
```

## Usage

### Running the Analysis

1. **Open Jupyter Notebook**:
   ```bash
   jupyter notebook CFS_Optimization_Pyomo_CBC_1_2.ipynb
   ```

2. **Run All Cells**: Execute all cells sequentially (or Cell → Run All)

3. **View Results**: The notebook produces:
   - Optimization status and solve time
   - Optimal profit value
   - Pallet allocation details
   - Container utilization by destination/week
   - Sensitivity analysis plots

### Key Output Metrics

| Metric | Interpretation |
|--------|-----------------|
| **Total Profit** | Revenue minus all costs and penalties |
| **Utilization Rate** | Percentage of container capacity used |
| **Rejection Rate** | Percentage of pallets rejected |
| **Service Level** | Percentage of on-time deliveries |

## Results & Insights

### Scenario 1: Base Case
- **Objective**: Maximize profit with standard operational constraints
- **Optimal Profit**: Revenue - shipping costs - rejection penalties
- **Key Finding**: Model identifies optimal balance between acceptance/rejection

### Scenario 2: Sensitivity Analysis
- **Parameter**: Container shipping costs (±50% variation)
- **Analysis**: Profit sensitivity to cost changes
- **Business Value**: Informs pricing and sourcing decisions

### Performance Metrics
- CBC solver efficiently finds optimal/near-optimal solutions
- All operational constraints respected (capacity, time windows, storage)
- Model robust to cost variations
- Solution time typically < 30 seconds

## Key Findings

1. **Container Type Trade-off**: 40ft containers more profitable despite higher base costs due to superior capacity utilization
2. **Destination Optimization**: Some destinations more profitable than others based on revenue-to-cost ratio
3. **Time Window Flexibility**: 1-week delay tolerance significantly improves profit by enabling better consolidation
4. **Warehouse Capacity**: Cold storage is typically the binding constraint

## Future Extensions

- [ ] Stochastic demand modeling
- [ ] Multi-objective optimization (profit vs. service level)
- [ ] Environmental impact assessment of shipping routes
- [ ] Real-time booking system integration
- [ ] Machine learning demand forecasting
- [ ] Network optimization across multiple CFS facilities

## Model Assumptions

1. Pallet characteristics are fixed and known
2. Container costs are constant regardless of utilization
3. Customers allow maximum 1-week shipping delay
4. Cargo type segregation is mandatory (no mixing)
5. Loading/unloading times are negligible
6. Shipping routes and costs are predetermined

## Limitations & Considerations

- **Scale**: Model tested with realistic but moderate data volume
- **Uncertainty**: Deterministic model; doesn't account for demand variability
- **Dynamics**: Static optimization; doesn't adapt to new arriving pallets
- **Quality**: Simplifications made for container packing (treats as homogeneous units)

## Contributing

Contributions are welcome! Please feel free to:
- Report issues and bugs
- Suggest improvements and new features
- Submit pull requests with enhancements

## Author

**Van Duc Dao**
- Email: 908607@stud.com.it
- Course: Managerial Decision Making & Modeling
- Institution: Ca' Foscari University of Venice
- Date: January 23, 2026

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Citation

If you use this project in your research or work, please cite:

```bibtex
@misc{dao2026cfs,
  author = {Dao, Van Duc},
  title = {Container Freight Station Optimization in Vietnam},
  year = {2026},
  howpublished = {\url{https://github.com/yourusername/CFS-Optimization}},
  note = {Course Project - Ca' Foscari University of Venice}
}
```

## References

- Pyomo Documentation: https://pyomo.readthedocs.io/
- COIN-OR CBC Solver: https://github.com/coin-or/Cbc
- MILP Optimization: Hart et al. (2011) - Pyomo: Modeling and Solving Mathematical Programs in Python
