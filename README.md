# Network Analysis of CPI Dynamics in Pakistan 📈🕸️

This project explores city-wise price similarities and market behavior in Pakistan using **Network Theory** and **Discrete Mathematics**. Developed as a final project for the Discrete Structures course at FAST-NUCES.

## 👥 Team Members
- Sukaina Zainab (24I-0566)
- Tahira Tareef Siddiqi (24I-0587)
- Sabiha Abid (24I-0587)

## 📋 Project Overview
The project constructs networks where **cities are nodes** and **edges represent price similarities** (based on CPI data). We analyze how these networks evolve over time and across different commodity categories (Food, Utilities, etc.).

### Key Features:
- **Mathematical Modeling:** Z-score normalization and Cosine Similarity for price vectors.
- **Network Metrics:** Computation of Degree, Closeness, Betweenness, and Eigenvector centralities.
- **Partial Order Analysis:** Verification of Reflexive, Antisymmetric, and Transitive properties across temporal networks.
- **Visualization:** Hasse Diagrams and Centrality Comparison plots.

## 🛠️ Tech Stack
- **Python 3.x**
- **NetworkX:** For graph construction and centrality metrics.
- **Pandas & NumPy:** For data preprocessing and mathematical computation.
- **Matplotlib:** For generating network visualizations and bar charts.

## 📂 Project Structure
- `part1.py`: Data loading, preprocessing, and initial network generation.
- `part2.py`: Graph construction under varying thresholds and centrality analysis.
- `part3.py`: Weighted centrality aggregation and influence score computation.

## 📊 Key Insights
- Identified major economic hubs (Karachi, Lahore, Islamabad) as central nodes in the price network.
- Verified temporal partial orders to see how inflation patterns propagate through the network.
- Used Entropy-based and Correlation-based weighting to find the most "influential" cities.

## 🚀 How to Run
1. Clone the repo: `git clone https://github.com/YOUR_USERNAME/REPO_NAME.git`
2. Install dependencies: `pip install pandas networkx matplotlib numpy`
3. Run the scripts in order: `python part1.py`, `python part2.py`, etc.
