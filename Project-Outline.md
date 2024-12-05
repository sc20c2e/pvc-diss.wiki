## Aim ##
This project investigates the Partial Vertex Cover problem which is a computationally challenging problem in graph theory and computer science. This problem is NP-hard, meaning it is unlikely that an exact solution can be achieved efficiently for large graphs. However, certain types of graphs, such as graphs with bounded degeneracy, allow for specialized parameterized and approximation algorithms that can solve the problem more effectively. This project aims to explore and implement two advanced parameterised algorithms for the Partial Vertex Cover (PVC) problem on graphs with bounded degeneracy. The first algorithm solves the weighted PVC problem on 𝑑-degenerate graphs. The second algorithm is a polynomial compression algorithm. This algorithm reduces the PVC problem on 𝑑-degenerate graphs into a smaller instance with a size bounded by a polynomial function.

## Objectives ##
**Objective 1:** I will examine and understand various fixed-parameter tractable (FPT) and approximation algorithms for the Partial Vertex Cover problem, with a focus on those applicable to planar graphs and graphs with bounded treewidth.

**Objective 2:** I will develop implementations of FPT algorithms specifically optimized for planar graphs and graphs with bounded treewidth, using techniques such as kernelization, tree decomposition, and dynamic programming. I will investigate kernelization and polynomial compression methods to reduce the problem size for Partial Vertex Cover on planar graphs, enhancing computational efficiency. The two algorithms that will be implemented are highlighted in the project aim above.

**Objective 3:** Next, I will create a comprehensive set of test cases to rigorously evaluate the performance of the implemented algorithms. Utilising benchmark test available online will be part of the process.

**Objective 4:** Lastly, a detailed performance analysis of the implemented algorithms on different graph classes will be reported by me. The analysis will compare their efficiency, accuracy, and scalability across the developed test cases.

## Deliverables ##
**Deliverable 1:** I will write a detailed report covering the background research, methodology, implementation and analysis of Partial Vertex Cover algorithms on planar and bounded treewidth graphs, providing insights and conclusions drawn from the project. This report supports Objectives 1, 2, and 4.

**Deliverable 2:** I will keep a well-organized repository containing the implemented algorithms and associated scripts for generating and testing on different graph cases. This repository will include code, documentation, and usage instructions, addressing Objectives 2, 3, and 4.

**Deliverable 3:** I will develop a set of test cases to thoroughly assess algorithm performance on planar and bounded treewidth structures. This deliverable addresses Objective 3.

**Delvierable 4:** I will write a concise report with data visualizations summarizing the comparative performance of each algorithm based on key metrics like runtime, accuracy, and scalability, across different graph types. This report relates to Objectives 2 and 4.

## Plan ## 
### Foundation Phase ### 
Goal: Build foundational knowledge.

* Understand the Partial Vertex Cover problem, bounded degeneracy, and planar graphs.
* Read key papers on the algorithms.
* Set up a version-controlled repository.
* Outline the implementation plan for the two algorithms.

Deliverables:
* Basic understanding of PVC and related algorithms.
* Repository set up.

### Implementation of the First Algorithm ### 
Goal: Implement and test the single-exponential parameterised algorithm.

* Implement the first algorithm (weighted PVC on 𝑑-degenerate graphs).
* Test for correctness.
* Evaluate the algorithm on small benchmark datasets.
* Document the implementation process and preliminary results.

Deliverables:
* Code for the first algorithm.
* Initial results from basic test cases.

### Implementation of the Second Algorithm ### 
Goal: Implement the polynomial compression algorithm.

* Implement the polynomial compression algorithm, starting with unweighted instances.
* Extend the implementation to handle weighted instances.
* Test the algorithm on benchmark graphs.

Deliverables:
* Code for the polynomial compression algorithm.
* Validation of both algorithms on simple graphs.

### Testing and Evaluation ###
Goal: Develop test cases and evaluate both algorithms rigorously.

* Generate comprehensive test cases.
* Run the algorithms on all test cases.
* Collect performance metrics (runtime, accuracy, scalability).

Deliverables:
* Comprehensive test suite.
* Data on performance metrics for both algorithms.

### Performance Analysis and Reporting ### 
Goal: Analyse and document the performance of the algorithms.

* Perform detailed performance analysis using collected data.
* Create visualisations (graphs, charts) to compare the algorithms.
* Write the performance analysis section of the report.
* Refine the repository, ensuring all code, test cases, and documentation are organised.

Deliverables:
* Performance analysis section of the report.
* Updated and complete repository.

### Finalisation ### 
Goal: Finalise and submit all deliverables.

* Conduct a review of the report.
* Address any remaining issues in the algorithms or tests.
* Submit the final report, repository, and all deliverables.

Deliverables:
* Final project report.
* Complete, well-documented repository.
