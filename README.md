PageRank Simulation

This project demonstrates the *PageRank algorithm* using Python and NetworkX.  
PageRank is the algorithm originally developed by Google to rank web pages, and it works by analyzing the link structure of a graph.


Features
- Implements PageRank using networkx.pagerank
- Works on directed graphs
- Visualizes the graph with node sizes proportional to their PageRank values
- Can be easily extended to random or real-world graphs


Requirements
Install the dependencies:

pip install -r requirements.txt

requirements.txt

networkx==3.1
matplotlib==3.7.1

Usage

Run the simulation with:
python pagerank.py
This will:
	1.	Create a directed graph
	2.	Compute PageRank values
	3.	Print results in the terminal
	4.	Show a graph visualization


Example Output
PageRank Values:
A: 0.3725
B: 0.1958
C: 0.3567
D: 0.0750
And a plot will open showing nodes, where larger nodes represent higher PageRank.


Next Steps
	•	Change edges in pagerank.py to simulate your own networks
	•	Replace with real datasets (e.g., citation networks, website graphs)
	•	Try with random graph generation for larger simulations