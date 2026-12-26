# Landscape analysis

Survey date: 2026-12-24. Trimmed edition of 2026-12-26.

This document records what existing graph and hypergraph libraries
offer, and what the field of algorithmic graph theory contains, as
evidence for Graphmatter's roadmap. It decides nothing. How another
library chose is evidence and never the source of a decision here
(`.claude/rules/project/domain-decisions.md`).

This is the trimmed edition. It keeps what the roadmap cites and what
stays useful once the roadmap is written: how the survey was made and
its labels, QuikGraph's inventory, the two sets of cross-cutting
observations, a taxonomy of the field drawn from textbooks and surveys
instead of from software, and the [synthesis](#synthesis) that closes
the document. A reader who wants the conclusions first should start at
the synthesis.

It leaves out the inventories and profiles of every other library and
the NuGet sweep, which were a snapshot of versions, dates and download
counts on the survey date and are not kept. The synthesis still names
the inventory each statement rests on. It was checked against those
inventories before they were removed, as [Limits of this
survey](#limits-of-this-survey) records, and the links that supported
them went with them.

## How this survey was made

- **One inventory per library, in one template.** Each inventory records the
  graph models, the admitted structures and identity rules, the storage
  representations, the shape of the API, the algorithm families with their
  individual algorithms, the generators, the I/O formats, the documented
  pain points, the license, and the maintenance state with the version and
  the date checked.
- **Evidence, not recall.** Each claim comes from a page opened on the
  survey date: the library's official documentation, its repository, its
  issue tracker or its package registry. Each claim carries a link.
- **Markers.** `[unverified]` marks a claim that could not be confirmed on
  an official page that day. `[secondary]` marks a claim that rests on a
  secondary source, such as an encyclopaedia page or a machine-generated
  abstract summary. `[inference]` marks a conclusion drawn from what was
  read and not stated by a source. Every inventory ends with a list of what
  could not be checked.
- **No code.** Features and documented behaviour were surveyed. No source
  code was copied from any library. Names of functions, classes and modules
  appear as facts.
- **Who wrote what.** The inventories and the two field taxonomies were
  compiled by research agents working in parallel from one written brief,
  one agent per library or small cluster. The synthesis was written
  afterwards from the inventories. The agents' depth judgements were not
  calibrated against each other: see
  [Limits of this survey](#limits-of-this-survey).
- **What was checked afterwards.** Every link in the document was requested
  to see that it resolves, and the synthesis was compared statement by
  statement with the inventories by a reviewer who had not written it.
  Both results are in [Limits of this survey](#limits-of-this-survey). The
  inventories' own claims were not verified a second time against their
  sources.

### Libraries surveyed

The survey started from the set named for it and dropped none of them.

| Group | Libraries |
|---|---|
| .NET | QuikGraph and the QuickGraph lineage, MSAGL, Satsuma, Advanced.Algorithms, the graph module of Google OR-Tools, and a sweep of everything else on NuGet |
| Other ecosystems | NetworkX, igraph, Boost Graph Library, LEMON, JGraphT, petgraph, rustworkx, Graphs.jl with the JuliaGraphs packages, SageMath's graph module, NetworKit, graph-tool, OGDF |
| Hypergraphs | HyperNetX, XGI, SimpleHypergraphs.jl, SageMath's hypergraph and incidence-structure support, KaHyPar with Mt-KaHyPar |

Additions, each with its reason:

| Added | Reason |
|---|---|
| Hypergraphx | The third major Python library for higher-order networks, and the one that documents directed, temporal and multiplex hypergraphs |
| halp | The best-known implementation of directed-hypergraph algorithms, a family the other hypergraph libraries leave empty |
| A scan of other hypergraph software in every ecosystem | To test whether any statically typed, garbage-collected language has a general-purpose hypergraph library |
| Guava `common.graph`, gonum `graph` | Graph APIs in statically typed, garbage-collected languages whose design rationale is documented: evidence for the API shape of a C# library |
| SuiteSparse:GraphBLAS with LAGraph, cuGraph, GBBS and Ligra | Evidence for the question of whether parallel or GPU execution belongs in scope |
| SNAP, LEDA | Historically influential comprehensive libraries, and what became of them |
| Wolfram Language, Maple GraphTheory, MATLAB, Neo4j Graph Data Science | Breadth benchmarks: documented function catalogues that show how wide "comprehensive" can be |
| nauty and Traces, bliss, saucy, METIS, KaHIP, Scotch, and other specialist solvers | Tools that general-purpose libraries wrap instead of reimplementing, which marks where a new library must choose between writing its own and leaving a gap |

Findings about the set itself:

- Satsuma has no NuGet package of its own. Its only NuGet presence is a
  community port.
- LEMON and QuikGraph are dormant. They stay in the survey as design
  references.
- saucy is obtainable only by request, and one travelling-salesman solver's
  site could not be reached. Both are recorded as such.

Candidates the surveys named and this pass did not inventory in full:
SimpleDirectedHypergraphs.jl and CPP-GL (both profiled briefly in the scan
of other hypergraph software), the Rust port of JGraphT by one of its
committers, the graph concepts that CGAL adds to the Boost Graph Library,
and the Hypergraph Interchange Format as a standard in its own right (the
hypergraph taxonomy names it under exchange formats and storage).

## Labels used

The inventories map each library's algorithms onto one set of family
labels, so that they can be compared. The labels were fixed before the
survey. The two field taxonomies tested them and propose splits and
additions, which the synthesis takes up in
[Cross-check against the field](#cross-check-against-the-field).

| Label | Family | Typical members |
|---|---|---|
| F01 | Traversal and search | BFS, DFS, lexicographic BFS, iterative deepening, bidirectional search, visitors |
| F02 | Shortest paths | Dijkstra, Bellman-Ford, DAG paths, A*, Floyd-Warshall, Johnson, k shortest paths, speed-up techniques |
| F03 | Connectivity and components | connected, strong, weak, biconnected, bridges, articulation points, k-connectivity, reachability, transitive closure, dominators, union-find |
| F04 | Spanning trees, arborescences, Steiner trees | Kruskal, Prim, Boruvka, Edmonds/Chu-Liu, Steiner approximations |
| F05 | Flows and cuts | maximum flow, minimum cut, Gomory-Hu, minimum-cost flow, circulation, multicommodity |
| F06 | Matching and assignment | Hopcroft-Karp, Hungarian, blossom, weighted matching, stable matching, b-matching |
| F07 | Cycles, Eulerian and Hamiltonian structures, tours | cycle detection, cycle bases, cycle enumeration, Euler tours, Chinese postman, Hamiltonian paths, minimum mean cycle, feedback sets |
| F08 | DAGs and orderings | topological sort, longest path, transitive reduction, critical path |
| F09 | Tree algorithms | lowest common ancestor, tree isomorphism, centroids, Prufer codes |
| F10 | Colouring | greedy, DSATUR, edge colouring, exact chromatic number, chromatic polynomial |
| F11 | Cliques, independent sets, covers, domination, cores | Bron-Kerbosch, maximum clique, independent set, vertex cover, dominating set, k-core |
| F12 | Planarity and embeddings | planarity tests, embeddings, Kuratowski subgraphs, faces, planar separators |
| F13 | Isomorphism, automorphism, morphisms, edit distance | VF2, canonical labelling, automorphism groups, subgraph isomorphism, Weisfeiler-Leman, graph edit distance |
| F14 | Centrality and link analysis | degree, closeness, betweenness, eigenvector, PageRank, HITS, Katz |
| F15 | Community detection and clustering | Louvain, Leiden, label propagation, Girvan-Newman, Infomap, modularity |
| F16 | Distance and structural measures | diameter, eccentricity, assortativity, clustering coefficient, density, efficiency |
| F17 | Graph classes and recognition | bipartite, chordal, interval, cograph, perfect, split, threshold, series-parallel, line graphs |
| F18 | Decompositions and width parameters | tree decomposition, treewidth, modular and split decomposition, ear decomposition, SPQR trees, degeneracy orderings |
| F19 | Operators, products, transformations, views | complement, union, products, line graph, contraction, minors, subgraph and reversed views |
| F20 | Link prediction and vertex similarity | Jaccard, Adamic-Adar, SimRank |
| F21 | Spectral and random-walk methods | adjacency and Laplacian matrices, spectra, algebraic connectivity, random walks, resistance distance |
| F22 | Partitioning | Kernighan-Lin, multilevel, spectral bisection, balanced k-way |
| F23 | Hard optimisation and approximation | travelling salesman, maximum cut, Steiner problems, approximation algorithms |
| F24 | Dynamic, temporal and streaming algorithms | incremental or fully dynamic connectivity and paths, temporal paths |
| F25 | Layout and drawing | force-directed, layered, orthogonal, planar, tree and circular layouts, edge routing |
| F26 | Enumeration and counting | motifs, triangles, subgraph counts, path and spanning-tree enumeration |
| F27 | Hypergraph-specific algorithms | the H labels below |
| F28 | Other | anything else, named |

Hypergraph sub-families:

| Label | Sub-family |
|---|---|
| H01 | Representations and conversions: incidence matrix, bipartite (star) expansion, clique expansion (2-section), line or intersection graph, dual |
| H02 | Walks, connectivity and distance, including s-walks and s-components |
| H03 | Centrality |
| H04 | Clustering, community detection, modularity |
| H05 | Degrees, cores and structural statistics, including assortativity, nestedness and motifs |
| H06 | Matrices, Laplacians, spectral methods |
| H07 | Transversals, covers, matchings, colourings, independent sets |
| H08 | Acyclicity, decompositions and width |
| H09 | Cuts and partitioning |
| H10 | Directed-hypergraph algorithms: hyperpaths, B-connectivity |
| H11 | Dynamics and processes: contagion, synchronisation, random walks |
| H12 | Simplicial complexes and topology |
| H13 | Generators, random models and null models |
| H14 | Drawing |
| H15 | I/O |
| H16 | Isomorphism, enumeration, design-theoretic properties |

Depth levels, used in every `Depth` column and in the feature matrix:

- `partial`: one or two basic algorithms.
- `substantial`: the standard algorithms a practitioner expects.
- `extensive`: beyond the standard, with several alternative algorithms,
  variants or research-grade methods.

## Contents

- [.NET libraries](#net-libraries)
  - [QuikGraph and the QuickGraph lineage](#quikgraph-and-the-quickgraph-lineage)
- [Supplementary systems](#supplementary-systems)
  - [Cross-cutting observations: typed APIs and
    scale](#cross-cutting-observations-typed-apis-and-scale)
  - [Cross-cutting observations: catalogues and
    specialists](#cross-cutting-observations-catalogues-and-specialists)
- [The field itself](#the-field-itself)
  - [Field taxonomy: algorithmic graph theory](#field-taxonomy-algorithmic-graph-theory)
  - [Field taxonomy: hypergraph theory and
    algorithms](#field-taxonomy-hypergraph-theory-and-algorithms)
- [Synthesis](#synthesis)
  - [Feature matrix](#feature-matrix)
  - [Table stakes](#table-stakes)
  - [Rare and valuable](#rare-and-valuable)
  - [Where the .NET ecosystem is weakest](#where-the-net-ecosystem-is-weakest)
  - [What the design mistakes of existing libraries
    teach](#what-the-design-mistakes-of-existing-libraries-teach)
  - [Cross-check against the field](#cross-check-against-the-field)
  - [Limits of this survey](#limits-of-this-survey)

## .NET libraries

The survey inventoried the five libraries named for it and swept
everything else NuGet holds. This edition keeps QuikGraph's inventory,
the deepest of them, because its users are Graphmatter's likeliest
adopters: its section on documented pain points rests on every issue,
pull request and discussion in its tracker.

One package in the sweep, Graph1x, is published from the account that
owns this repository. It is left out of the feature matrix and of the
synthesis's conclusions, because it is not independent evidence.

### QuikGraph and the QuickGraph lineage

| | |
|---|---|
| Ecosystem | C# / .NET. NuGet: `QuikGraph` (core), `QuikGraph.Serialization`, `QuikGraph.Graphviz`, `QuikGraph.Data`, `QuikGraph.MSAGL`, `QuikGraph.Petri` ([README, Packages](https://github.com/KeRNeLith/QuikGraph/blob/master/README.md#packages)) |
| Version checked | 2.5.0, released 2022-07-04, all six packages ([NuGet](https://www.nuget.org/packages/QuikGraph/2.5.0), [GitHub release](https://github.com/KeRNeLith/QuikGraph/releases/tag/2.5.0), [release notes](https://github.com/KeRNeLith/QuikGraph/blob/master/RELEASE_NOTES.md)) |
| Date checked | 2026-12-24 |
| License | MS-PL ([LICENSE](https://github.com/KeRNeLith/QuikGraph/blob/master/LICENSE), [NuGet license expression](https://www.nuget.org/packages/QuikGraph/2.5.0)) |
| Maintenance | **Dormant**, not archived. Last release 2022-07-04 ([releases](https://github.com/KeRNeLith/QuikGraph/releases)). Last commit on `master` 2022-07-04 ([commits](https://github.com/KeRNeLith/QuikGraph/commits/master)); last commit on `develop` 2024-01-07, 12 unreleased commits that touch CI, dependencies and static-analysis findings only ([develop](https://github.com/KeRNeLith/QuikGraph/commits/develop)). Maintainer's last comment in the tracker 2022-09-20 ([PR 66](https://github.com/KeRNeLith/QuikGraph/pull/66)). 33 open issues, 5 open pull requests; no issue or pull request opened after 2022-09 has a maintainer reply ([issues](https://github.com/KeRNeLith/QuikGraph/issues), [pulls](https://github.com/KeRNeLith/QuikGraph/pulls)). Single maintainer ([README, Maintainer(s)](https://github.com/KeRNeLith/QuikGraph/blob/master/README.md#maintainers)) |
| Lineage | QuickGraph (Jonathan "Peli" de Halleux, 2003, CodePlex) → YC.QuickGraph (YaccConstructor fork, first tagged release 2015-01, last commit 2019-12) → QuikGraph (KeRNeLith fork of YC.QuickGraph, repository created 2019-04, first release 2019-12) ([library history](https://kernelith.github.io/QuikGraph/documentation/history.html)). Design follows the Boost Graph Library's concepts ([wiki, Graph Concepts](https://github.com/KeRNeLith/QuikGraph/wiki/Graph-Concepts)). See `Lineage and forks` below |
| Adopter base | Total NuGet downloads on the date checked: `QuikGraph` 18,949,436; `QuikGraph.Graphviz` 2,367,515; `QuikGraph.Serialization` 1,083,855; `QuikGraph.Data` 134,175; `QuikGraph.MSAGL` 90,223; `QuikGraph.Petri` 86,321 ([NuGet search API](https://azuresearch-usnc.nuget.org/query?q=quikgraph&take=50&prerelease=true)). The package page shows about 7.4K downloads a day, 48 dependent NuGet packages and 14 dependent GitHub repositories, MassTransit among them ([NuGet page](https://www.nuget.org/packages/QuikGraph)). 560 stars, 80 forks ([repository](https://github.com/KeRNeLith/QuikGraph)) |

#### Graph models

| Model | Supported | How | Source |
|---|---|---|---|
| Directed | yes | `AdjacencyGraph` (out-edges), `BidirectionalGraph` (in- and out-edges), `BidirectionalMatrixGraph`, `EdgeListGraph`, array and delegate variants; `IGraph.IsDirected` flag | [wiki, Representations](https://github.com/KeRNeLith/QuikGraph/wiki/Representations) |
| Undirected | yes | `UndirectedGraph`, `ArrayUndirectedGraph`, `DelegateUndirectedGraph`, and `UndirectedBidirectionalGraph` (undirected view of a directed graph). A separate interface family (`IUndirectedGraph`, adjacent edges) and separate algorithm classes (`UndirectedBreadthFirstSearchAlgorithm`, `UndirectedDijkstraShortestPathAlgorithm`, ...) | [wiki, UndirectedGraph](https://github.com/KeRNeLith/QuikGraph/wiki/UndirectedGraph), [API, Search namespace](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.Search.html) |
| Mixed | no | A graph is directed or undirected as a whole (`IsDirected`); no type holds both edge kinds | [IGraph source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IGraph.cs) |
| Multigraph | yes | `AllowParallelEdges` constructor flag, default true on `AdjacencyGraph`; when false a parallel edge is refused by returning false. `BidirectionalMatrixGraph` never allows them and throws `ParallelEdgeNotAllowedException` | [AdjacencyGraph source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Structures/Graphs/AdjacencyGraph.cs), [wiki, BidirectionalMatrixGraph](https://github.com/KeRNeLith/QuikGraph/wiki/BidirectionalMatrixGraph) |
| Self-loops | yes, implicitly | No flag forbids them; `EdgeExtensions.IsSelfEdge` tests for one; `RandomGraphFactory.Create` takes a `selfEdges` switch | [API, EdgeExtensions](https://kernelith.github.io/QuikGraph/api/QuikGraph.EdgeExtensions.html), [API, RandomGraphFactory](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.RandomGraphFactory.html) |
| Weighted | external only | No weight on the graph. Each algorithm takes a `Func<TEdge, double>`; a `TaggedEdge<TVertex, TTag>` can carry the value | [wiki, Shortest Path](https://github.com/KeRNeLith/QuikGraph/wiki/Shortest-Path), [wiki, Edges](https://github.com/KeRNeLith/QuikGraph/wiki/Edges) |
| Attributed | by user types | Vertex is any type, edge any `IEdge<TVertex>` implementation, so attributes are fields of the caller's classes; `ITagged<TTag>` gives one mutable tag per edge with a `TagChanged` event. No property maps | [wiki, Using QuikGraph](https://github.com/KeRNeLith/QuikGraph/wiki/Using-Quikgraph), [ITagged source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/ITagged.cs) |
| Dynamic | mutation yes; temporal no | Mutable graphs raise `VertexAdded`, `VertexRemoved`, `EdgeAdded`, `EdgeRemoved`. One incremental algorithm (connected components under additions) | [wiki, Mutation Concepts](https://github.com/KeRNeLith/QuikGraph/wiki/Mutation-Concepts), [wiki, Incremental Connected Components](https://github.com/KeRNeLith/QuikGraph/wiki/Incremental-Connected-Components) |
| Hypergraph | no | No type, issue or wiki page mentions hypergraphs | [source tree](https://github.com/KeRNeLith/QuikGraph/tree/master/src/QuikGraph/Structures/Graphs), [wiki contents](https://github.com/KeRNeLith/QuikGraph/wiki/README) |
| Other | implicit, immutable, views, clustered, ported | Delegate-backed implicit graphs; immutable `Array*` graphs and `CompressedSparseRowGraph`; predicate-filtered views (`Filtered*Graph`); `ReversedBidirectionalGraph`; `ClusteredAdjacencyGraph` (nested clusters); `ITermBidirectionalGraph` with `TermEdge` (edges attached to numbered terminals of a vertex; interfaces and edge types only, no implementing graph class in the core tree); Petri nets in `QuikGraph.Petri` | [API, QuikGraph namespace](https://kernelith.github.io/QuikGraph/api/QuikGraph.html), [API, Predicates](https://kernelith.github.io/QuikGraph/api/QuikGraph.Predicates.html), [API, Petri](https://kernelith.github.io/QuikGraph/api/QuikGraph.Petri.html) |

#### Admitted structures and identity

- Vertex identity: an unconstrained generic parameter `TVertex`;
  identity is the type's own equality, since graphs key dictionaries by
  vertex ([wiki,
  AdjacencyGraph](https://github.com/KeRNeLith/QuikGraph/wiki/AdjacencyGraph)).
  A null vertex is rejected with `ArgumentNullException`
  ([IMutableVertexSet
  source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IMutableVertexSet.cs)).
  `BidirectionalMatrixGraph` fixes vertices to the integers 0 to n-1
  ([wiki](https://github.com/KeRNeLith/QuikGraph/wiki/BidirectionalMatrixGraph)).
  Two instances that compare equal are one vertex, and which instance
  the graph keeps differs between `Vertices` and `TryGetOutEdges`
  ([issue 45](https://github.com/KeRNeLith/QuikGraph/issues/45), open).
- Removal: `RemoveVertex` returns a bool and removes the vertex with its
  edges; no index is invalidated because there are no indices
  ([IMutableVertexSet
  source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IMutableVertexSet.cs)).
- Edge identity: a first-class object of type `TEdge : IEdge<TVertex>`
  (`Source`, `Target`), created by the caller and handed to the graph.
  `Edge<TVertex>` is a class compared by reference; `EquatableEdge` and
  the `S*` structs compare by endpoints, so two parallel equatable edges
  are indistinguishable ([wiki,
  Edges](https://github.com/KeRNeLith/QuikGraph/wiki/Edges)).
- Undirected edges still expose `Source` and `Target`. `UndirectedEdge`
  requires `Source <= Target` under `Comparer<TVertex>.Default` and its
  constructor throws `ArgumentException` otherwise, so the vertex type
  must be comparable ([wiki,
  Edges](https://github.com/KeRNeLith/QuikGraph/wiki/Edges), [issue
  32](https://github.com/KeRNeLith/QuikGraph/issues/32)).
- Weights: always `double`, supplied per call as `Func<TEdge, double>`;
  a dictionary is adapted with `AlgorithmExtensions.GetIndexer` ([wiki,
  Dijkstra
  example](https://github.com/KeRNeLith/QuikGraph/wiki/Dijkstra-Shortest-Distance-Example)).
  Negative weights: Dijkstra and A* throw `NegativeWeightException` when
  a negative edge is examined; Bellman-Ford accepts them and reports a
  `FoundNegativeCycle` flag; Floyd-Warshall throws
  `NegativeCycleGraphException` ([API, ShortestPath
  namespace](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.ShortestPath.html),
  [exceptions](https://github.com/KeRNeLith/QuikGraph/tree/master/src/QuikGraph/Exceptions)).
  Capacities: `NegativeCapacityException`
  ([same](https://github.com/KeRNeLith/QuikGraph/tree/master/src/QuikGraph/Exceptions)).
  Infinite and NaN weights: not documented. Non-numeric weights: not
  supported; the only extension point is `IDistanceRelaxer`, which still
  combines doubles ([IDistanceRelaxer
  source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Algorithms/IDistanceRelaxer.cs)).
- Unreachable vertices: shortest-path algorithms pre-fill the distance
  of every vertex, with `double.MaxValue` in most and
  `double.PositiveInfinity` in Bellman-Ford, so an unreachable vertex
  has a distance entry ([issue
  13](https://github.com/KeRNeLith/QuikGraph/issues/13)).
- Graph with no vertices: `IsVerticesEmpty` and `IsEdgesEmpty` exist;
  behaviour of each algorithm on it is not documented.
  `BidirectionalMatrixGraph` requires a positive vertex count
  ([source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Structures/Graphs/BidirectionalMatrixGraph.cs)).
- Isolated vertices: admitted (`AddVertex`);
  `AlgorithmExtensions.IsolatedVertices` lists them. Transitive closure
  and reduction dropped them until 1.0.1 ([release
  notes](https://github.com/KeRNeLith/QuikGraph/blob/master/RELEASE_NOTES.md)).
- Adding an edge whose endpoints are absent: `AddEdge` throws
  `VertexNotFoundException`; `AddVerticesAndEdge` adds the endpoints
  first ([wiki, Creating
  Graphs](https://github.com/KeRNeLith/QuikGraph/wiki/Creating-Graphs),
  [AdjacencyGraph
  source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Structures/Graphs/AdjacencyGraph.cs)).
- Self-loops and parallel edges per algorithm: not documented in the
  [API
  reference](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.html);
  one open defect concerns parallel edges ([issue
  21](https://github.com/KeRNeLith/QuikGraph/issues/21)).

#### Storage representations

- Dictionary from vertex to a list of out-edges: `AdjacencyGraph`
  ([wiki](https://github.com/KeRNeLith/QuikGraph/wiki/AdjacencyGraph)).
- Two such dictionaries, in-edges and out-edges, at twice the memory:
  `BidirectionalGraph`
  ([wiki](https://github.com/KeRNeLith/QuikGraph/wiki/BidirectionalGraph)).
- Dictionary from vertex to a list of adjacent edges: `UndirectedGraph`
  ([wiki](https://github.com/KeRNeLith/QuikGraph/wiki/UndirectedGraph)).
- Fixed-size two-dimensional array of edge references, dense:
  `BidirectionalMatrixGraph`
  ([wiki](https://github.com/KeRNeLith/QuikGraph/wiki/BidirectionalMatrixGraph)).
- Dictionary from vertex to an edge array, read-only:
  `ArrayAdjacencyGraph`, `ArrayBidirectionalGraph`,
  `ArrayUndirectedGraph`
  ([wiki](https://github.com/KeRNeLith/QuikGraph/wiki/ArrayAdjacencyGraph)).
- Compressed sparse row, read-only, edge type fixed to
  `SEquatableEdge<TVertex>`: `CompressedSparseRowGraph`
  ([wiki](https://github.com/KeRNeLith/QuikGraph/wiki/CompressedSparseRowGraph)).
- Edge list with vertices computed on demand: `EdgeListGraph`
  ([source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Structures/Graphs/EdgeListGraph.cs)).
- Delegates that produce edges on request, nothing stored:
  `DelegateImplicitGraph`, `DelegateIncidenceGraph`,
  `DelegateVertexAndEdgeListGraph`,
  `DelegateBidirectionalIncidenceGraph`,
  `DelegateImplicitUndirectedGraph`, `DelegateUndirectedGraph`; an
  existing dictionary can be wrapped without copying ([wiki, Creating
  Graphs](https://github.com/KeRNeLith/QuikGraph/wiki/Creating-Graphs)).
- Adapters over another graph: `BidirectionalAdapterGraph` (caches
  in-edges), `ReversedBidirectionalGraph`,
  `UndirectedBidirectionalGraph`, nine `Filtered*Graph` views ([wiki,
  Representations](https://github.com/KeRNeLith/QuikGraph/wiki/Representations),
  [API,
  Predicates](https://kernelith.github.io/QuikGraph/api/QuikGraph.Predicates.html)).
- No dense-integer or struct-of-arrays representation for arbitrary
  vertex types; every general-purpose graph hashes vertices ([source
  tree](https://github.com/KeRNeLith/QuikGraph/tree/master/src/QuikGraph/Structures/Graphs)).
- Supporting collections shipped as public API: `FibonacciHeap`,
  `FibonacciQueue`, `BinaryHeap`, `BinaryQueue`, `SoftHeap`,
  `ForestDisjointSet` ([API,
  Collections](https://kernelith.github.io/QuikGraph/api/QuikGraph.Collections.html)).

#### API shape

Interface hierarchy (27 graph interfaces;
[Interfaces/Graphs](https://github.com/KeRNeLith/QuikGraph/tree/master/src/QuikGraph/Interfaces/Graphs),
described in [wiki, Traversal
Concepts](https://github.com/KeRNeLith/QuikGraph/wiki/Traversal-Concepts)
and [wiki, Mutation
Concepts](https://github.com/KeRNeLith/QuikGraph/wiki/Mutation-Concepts)):

| Interface | Extends | Adds | Source |
|---|---|---|---|
| `IGraph<TVertex,TEdge>` | none | `IsDirected`, `AllowParallelEdges` | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IGraph.cs) |
| `IImplicitVertexSet<TVertex>` | none | `ContainsVertex` | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IImplicitVertexSet.cs) |
| `IVertexSet<TVertex>` | `IImplicitVertexSet` | `Vertices`, `VertexCount`, `IsVerticesEmpty` | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IVertexSet.cs) |
| `IEdgeSet<TVertex,TEdge>` | none | `Edges`, `EdgeCount`, `IsEdgesEmpty`, `ContainsEdge(edge)` | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IEdgeSet.cs) |
| `IImplicitGraph` | `IGraph`, `IImplicitVertexSet` | `OutEdges`, `OutDegree`, `IsOutEdgesEmpty`, `TryGetOutEdges`, `OutEdge(vertex, index)` | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IImplicitGraph.cs) |
| `IIncidenceGraph` | `IImplicitGraph` | `ContainsEdge(source, target)`, `TryGetEdge`, `TryGetEdges` | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IIncidenceGraph.cs) |
| `IVertexListGraph` | `IIncidenceGraph`, `IVertexSet` | nothing (a combination) | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IVertexListGraph.cs) |
| `IEdgeListGraph` | `IGraph`, `IEdgeSet`, `IVertexSet` | nothing | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IEdgeListGraph.cs) |
| `IVertexAndEdgeListGraph` | `IVertexListGraph`, `IEdgeListGraph` | nothing | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IVertexAndEdgeListGraph.cs) |
| `IEdgeListAndIncidenceGraph` | `IEdgeListGraph`, `IIncidenceGraph` | nothing | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IEdgeListAndIncidenceGraph.cs) |
| `IBidirectionalIncidenceGraph` | `IIncidenceGraph` | `InEdges`, `InDegree`, `IsInEdgesEmpty`, `TryGetInEdges`, `InEdge`, `Degree` | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IBidirectionalIncidenceGraph.cs) |
| `IBidirectionalGraph` | `IVertexAndEdgeListGraph`, `IBidirectionalIncidenceGraph` | nothing | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IBidirectionalGraph.cs) |
| `IImplicitUndirectedGraph` | `IImplicitVertexSet`, `IGraph` | `AdjacentEdges`, `AdjacentDegree`, `IsAdjacentEdgesEmpty`, `AdjacentEdge`, `TryGetEdge`, `ContainsEdge(source, target)`, `EdgeEqualityComparer` | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IImplicitUndirectedGraph.cs) |
| `IUndirectedGraph` | `IImplicitUndirectedGraph`, `IEdgeListGraph` | nothing | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IUndirectedGraph.cs) |
| `ITermBidirectionalGraph` | `IBidirectionalGraph`, `TEdge : ITermEdge` | per-terminal in- and out-edge access; no implementing class in the core tree | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/ITermBidirectionalGraph.cs) |
| `IClusteredGraph` (not generic) | none | `Clusters`, `ClustersCount`, `Collapsed`, `AddCluster`, `RemoveCluster` | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IClusteredGraph.cs) |
| `IHierarchy` | `IMutableVertexAndEdgeListGraph` | `Root`, `GetParent`, `GetParentEdge`, `ChildrenEdges`, `ChildrenVertices`, and five predicates; no implementing class in the core tree | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IHierarchy.cs) |
| `IMutableGraph` | `IGraph` | `Clear` | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IMutableGraph.cs) |
| `IMutableVertexSet` | `IVertexSet` | `AddVertex`, `AddVertexRange`, `RemoveVertex`, `RemoveVertexIf`, events `VertexAdded`, `VertexRemoved` | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IMutableVertexSet.cs) |
| `IMutableIncidenceGraph` | `IMutableGraph`, `IIncidenceGraph` | `RemoveOutEdgeIf`, `ClearOutEdges`, `TrimEdgeExcess` | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IMutableIncidenceGraph.cs) |
| `IMutableVertexListGraph` | `IMutableIncidenceGraph`, `IMutableVertexSet` | nothing | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IMutableVertexListGraph.cs) |
| `IMutableEdgeListGraph` | `IMutableGraph`, `IEdgeListGraph` | `AddEdge`, `AddEdgeRange`, `RemoveEdge`, `RemoveEdgeIf`, events `EdgeAdded`, `EdgeRemoved` | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IMutableEdgeListGraph.cs) |
| `IMutableVertexAndEdgeSet` | `IMutableVertexSet`, `IMutableEdgeListGraph` | `AddVerticesAndEdge`, `AddVerticesAndEdgeRange` | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IMutableVertexAndEdgeSet.cs) |
| `IMutableVertexAndEdgeListGraph` | `IMutableVertexListGraph`, `IMutableVertexAndEdgeSet`, `IVertexAndEdgeListGraph` | nothing | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IMutableVertexAndEdgeListGraph.cs) |
| `IMutableBidirectionalGraph` | `IMutableVertexAndEdgeListGraph`, `IBidirectionalGraph` | `RemoveInEdgeIf`, `ClearInEdges`, `ClearEdges` | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IMutableBidirectionalGraph.cs) |
| `IMutableUndirectedGraph` | `IUndirectedGraph`, `IMutableVertexAndEdgeSet` | `RemoveAdjacentEdgeIf`, `ClearAdjacentEdges` | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IMutableUndirectedGraph.cs) |
| `IMutableTermBidirectionalGraph` | `ITermBidirectionalGraph`, `IMutableBidirectionalGraph` | nothing | [source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IMutableTermBidirectionalGraph.cs) |

- Directed and undirected hierarchies are disjoint above
  `IEdgeListGraph`: an undirected graph has no out-edges, so every
  traversal algorithm exists twice ([API,
  Search](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.Search.html)).
- Constraints on type parameters: `TVertex` has none (nullness by
  JetBrains `[NotNull]` annotation and a runtime check); `TEdge :
  IEdge<TVertex>` everywhere ([wiki, Traversal
  Concepts](https://github.com/KeRNeLith/QuikGraph/wiki/Traversal-Concepts)).
  Individual algorithms add their own: `KernighanLinAlgorithm` needs
  `TEdge : IUndirectedEdge<TVertex>, ITagged<double>`
  ([source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Algorithms/GraphPartition/KernighanLinAlgorithm.cs));
  `TSP` needs `TEdge : EquatableEdge<TVertex>` and the concrete class
  `BidirectionalGraph` ([issue
  68](https://github.com/KeRNeLith/QuikGraph/issues/68));
  `YenShortestPathsAlgorithm<TVertex>` fixes the edge to
  `EquatableTaggedEdge<TVertex, double>` ([PR
  84](https://github.com/KeRNeLith/QuikGraph/pull/84));
  `CloneableVertexGraphExplorerAlgorithm` needs `TVertex : ICloneable`;
  `BidirectionalMatrixGraph<TEdge>` needs `TEdge : class, IEdge<int>`
  ([API, QuikGraph
  namespace](https://kernelith.github.io/QuikGraph/api/QuikGraph.html)).
- Edge types, sixteen of them, as a class and struct matrix over plain,
  equatable, tagged, undirected and terminal: `Edge`, `EquatableEdge`,
  `TaggedEdge`, `EquatableTaggedEdge`, `TermEdge`, `EquatableTermEdge`,
  `UndirectedEdge`, `EquatableUndirectedEdge`, `TaggedUndirectedEdge`,
  `SEdge`, `SEquatableEdge`, `STaggedEdge`, `SEquatableTaggedEdge`,
  `SUndirectedEdge`, `STaggedUndirectedEdge`, `SReversedEdge`
  ([Structures/Edges](https://github.com/KeRNeLith/QuikGraph/tree/master/src/QuikGraph/Structures/Edges),
  [wiki, Edges](https://github.com/KeRNeLith/QuikGraph/wiki/Edges)).
- Concrete graph types and what each stores: see `Storage
  representations`; nineteen classes in
  [Structures/Graphs](https://github.com/KeRNeLith/QuikGraph/tree/master/src/QuikGraph/Structures/Graphs)
  plus nine filtered views in
  [Predicates/Graphs](https://github.com/KeRNeLith/QuikGraph/tree/master/src/QuikGraph/Predicates/Graphs).
- Construction and mutation: a public constructor, then `AddVertex`,
  `AddEdge`, `AddVerticesAndEdge` and their `Range` forms; or
  `ToAdjacencyGraph`, `ToBidirectionalGraph`, `ToUndirectedGraph`,
  `ToArray*Graph`, `ToCompressedRowGraph`, `ToDelegate*Graph` extension
  methods on edge sequences, vertex-pair sequences or dictionaries
  ([wiki, Creating
  Graphs](https://github.com/KeRNeLith/QuikGraph/wiki/Creating-Graphs),
  [API,
  GraphExtensions](https://kernelith.github.io/QuikGraph/api/QuikGraph.GraphExtensions.html)).
  Add and remove methods return a bool or a count instead of throwing on
  a duplicate ([IMutableEdgeListGraph
  source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Interfaces/Graphs/IMutableEdgeListGraph.cs)).
- Algorithm invocation, primary form: a stateful object per algorithm
  (the wiki names the command pattern). The caller constructs the class
  with the graph and its delegates, optionally attaches observers, calls
  `Compute()` or `Compute(root)`, then reads results from properties of
  the algorithm or of the observers ([wiki, Algorithm
  Concepts](https://github.com/KeRNeLith/QuikGraph/wiki/Algorithm-Concepts),
  [wiki, Observer
  Concepts](https://github.com/KeRNeLith/QuikGraph/wiki/Observer-Concepts)).
- Algorithm base: `IComputation` (`Compute`, `Abort`, `State`,
  `SyncRoot`, events `Started`, `Finished`, `Aborted`, `StateChanged`) →
  `IAlgorithm<TGraph>` (`VisitedGraph`) → `AlgorithmBase<TGraph>` →
  `RootedAlgorithmBase` (`SetRootVertex`, `Compute(root)`) →
  `RootedSearchAlgorithmBase` (target vertex, `TargetReached`).
  `ComputationState` is `NotRunning`, `Running`, `PendingAbortion`,
  `Finished`, `Aborted` ([API,
  IComputation](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.IComputation.html),
  [API, Algorithms
  namespace](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.html)).
- Algorithm invocation, secondary form: `AlgorithmExtensions`, 36
  extension-method names that build the object, attach a recorder, run
  it and return a result. The wiki states that not every algorithm has
  one ([wiki, Algorithm
  Concepts](https://github.com/KeRNeLith/QuikGraph/wiki/Algorithm-Concepts),
  [API,
  AlgorithmExtensions](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.AlgorithmExtensions.html)).
  Without a wrapper: Floyd-Warshall, Yen, Kernighan-Lin, vertex
  colouring, vertex cover, TSP, PageRank, Hungarian, bipartite matching,
  Eulerian trail, random walk, best-first frontier search.
- Classes outside the pattern: `YenShortestPathsAlgorithm`
  (`Execute()`), `HungarianAlgorithm` (`Compute()` returns an array),
  `IsEulerianGraphAlgorithm`, `IsHamiltonianGraphAlgorithm`,
  `GraphBalancerAlgorithm`, `ReversedEdgeAugmentorAlgorithm`; none
  derives from `AlgorithmBase` ([Algorithms
  tree](https://github.com/KeRNeLith/QuikGraph/tree/master/src/QuikGraph/Algorithms)).
- Extension points: .NET events per algorithm, modelled on Boost
  visitors. Depth-first search raises `InitializeVertex`, `StartVertex`,
  `DiscoverVertex`, `ExamineEdge`, `TreeEdge`, `BackEdge`,
  `ForwardOrCrossEdge`, `FinishVertex`; breadth-first adds
  `ExamineVertex`, `NonTreeEdge`, `GrayTarget`, `BlackTarget`; Dijkstra
  adds `EdgeNotRelaxed` ([wiki, Depth First Search
  Example](https://github.com/KeRNeLith/QuikGraph/wiki/Depth-First-Search-Example),
  [API,
  Search](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.Search.html)).
  Role interfaces group the events an observer needs:
  `ITreeBuilderAlgorithm`, `IVertexPredecessorRecorderAlgorithm`,
  `IDistanceRecorderAlgorithm`, `IVertexTimeStamperAlgorithm`,
  `IEdgePredecessorRecorderAlgorithm`, `IVertexColorizerAlgorithm`,
  `IEdgeColorizerAlgorithm`
  ([Interfaces/Algorithms](https://github.com/KeRNeLith/QuikGraph/tree/master/src/QuikGraph/Interfaces/Algorithms)).
- Observers, nine: `VertexPredecessorRecorderObserver`,
  `VertexPredecessorPathRecorderObserver`,
  `VertexDistanceRecorderObserver`, `VertexRecorderObserver`,
  `VertexTimeStamperObserver`, `EdgeRecorderObserver`,
  `EdgePredecessorRecorderObserver`, and two undirected twins.
  `Attach(algorithm)` returns an `IDisposable` that detaches ([API,
  Observers](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.Observers.html)).
- Other extension points: `outEdgesFilter` delegate on the search
  algorithms ([wiki, Depth First Search
  Example](https://github.com/KeRNeLith/QuikGraph/wiki/Depth-First-Search-Example));
  `IDistanceRelaxer` with four built-ins, shortest, critical (longest),
  edge-shortest and Prim ([API,
  DistanceRelaxers](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.DistanceRelaxers.html));
  a pluggable queue on breadth-first search ([issue
  29](https://github.com/KeRNeLith/QuikGraph/issues/29)); an
  `IAlgorithmComponent` service locator used for cancellation ([API,
  Services](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.Services.html)).
- Weights reach an algorithm as a constructor argument `Func<TEdge,
  double>` (weights, capacities, heuristics as `Func<TVertex, double>`);
  Kernighan-Lin and Yen instead read `ITagged<double>.Tag`;
  `HungarianAlgorithm` takes an `int[,]` cost matrix and no graph
  ([wiki, Shortest
  Path](https://github.com/KeRNeLith/QuikGraph/wiki/Shortest-Path),
  [API,
  Assignment](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.Assignment.html)).
- Result shapes are not uniform: a returned `TryFunc<TVertex,
  IEnumerable<TEdge>>` delegate that the caller invokes per target
  (shortest paths, search trees, offline LCA); an `IDictionary` that the
  caller allocates and the method fills, with the component count as
  return value (components); public mutable `IDictionary` properties on
  the algorithm (`Ranks`, `Colors`, `Components`, and the distance
  dictionaries, obsolete since 2.3.0 in favour of
  `IDistancesCollection`); `IEnumerable<TEdge>` (spanning trees) or
  `IEnumerable<TVertex>` (topological order); an `out` delegate plus a
  returned `double` (maximum flow); a new `BidirectionalGraph`
  (transitive closure and reduction, condensation); a `Func` returning
  `KeyValuePair<int, IDictionary<TVertex,int>>` (incremental components)
  ([API,
  AlgorithmExtensions](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.AlgorithmExtensions.html),
  [wiki, Incremental Connected
  Components](https://github.com/KeRNeLith/QuikGraph/wiki/Incremental-Connected-Components)).
- A path is an `IEnumerable<TEdge>`; there is no path, walk or tree type
  ([wiki, Shortest
  Path](https://github.com/KeRNeLith/QuikGraph/wiki/Shortest-Path)).
- Failure signalling mixes four mechanisms: `Try` methods and `TryFunc`
  delegates (no path); bool or count returns (mutations);
  `QuikGraphException` subclasses, `VertexNotFoundException`,
  `NegativeWeightException`, `NegativeCycleGraphException`,
  `NegativeCapacityException`, `NoPathFoundException`,
  `NonAcyclicGraphException`, `NonStronglyConnectedGraphException`,
  `ParallelEdgeNotAllowedException`
  ([Exceptions](https://github.com/KeRNeLith/QuikGraph/tree/master/src/QuikGraph/Exceptions));
  and a flag property (`FoundNegativeCycle`). Preconditions are listed
  as XML `exception` tags, more fully since 2.4.0 ([release
  notes](https://github.com/KeRNeLith/QuikGraph/blob/master/RELEASE_NOTES.md)).
- Cancellation: `Abort()` sets a flag in an `ICancelManager` service;
  the running algorithm polls it and unwinds with an exception that
  `Compute()` swallows, so the call returns normally and the caller must
  read `State`. There is no `CancellationToken` ([release notes,
  2.1.0](https://github.com/KeRNeLith/QuikGraph/blob/master/RELEASE_NOTES.md),
  [AlgorithmBase
  source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Algorithms/AlgorithmBase.cs)).
- Mutation during an algorithm: not documented and not guarded; graphs
  keep no version stamp. The exception is
  `IncrementalConnectedComponentsAlgorithm`, which subscribes to the
  graph's events and throws `InvalidOperationException` on a removal
  ([source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Algorithms/ConnectedComponents/IncrementalConnectedComponentsAlgorithm.cs)).
- Algorithms that mutate their input: maximum flow requires
  `IMutableVertexAndEdgeListGraph`, and the caller must add reversed
  edges before and remove them after through
  `ReversedEdgeAugmentorAlgorithm`, supplying an `EdgeFactory`;
  bipartite matching adds a super source and sink through a
  `VertexFactory` and removes them before returning;
  `EulerianTrailAlgorithm` also takes a mutable graph ([wiki, Maximum
  Flow](https://github.com/KeRNeLith/QuikGraph/wiki/Maximum-Flow),
  [wiki, Maximum Bipartite
  Matching](https://github.com/KeRNeLith/QuikGraph/wiki/Maximum-Bipartite-Matching),
  [API,
  EulerianTrailAlgorithm](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.EulerianTrailAlgorithm-2.html)).
- Concurrency: data structures are documented as not thread safe ([wiki,
  Representations](https://github.com/KeRNeLith/QuikGraph/wiki/Representations)).
  No parallel algorithm; requests for one were answered with the absence
  of a reference ([issue
  24](https://github.com/KeRNeLith/QuikGraph/issues/24)).
- Complexity: not documented per algorithm. The only bound in the core
  sources is on a `FibonacciHeap` operation
  ([Collections](https://github.com/KeRNeLith/QuikGraph/tree/master/src/QuikGraph/Collections)).
  No benchmark project in the repository
  ([tree](https://github.com/KeRNeLith/QuikGraph/tree/master)).
- Serialization coupling: the core graph classes are marked serializable
  and implement `ISerializable` and `ICloneable` behind per-target
  compile constants, and `IVertexEdgeDictionary` extends `ISerializable`
  ([QuikGraph.csproj](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/QuikGraph.csproj),
  [wiki,
  Representations](https://github.com/KeRNeLith/QuikGraph/wiki/Representations)).
  The serializers moved to `QuikGraph.Serialization` in 2.0.0 ([release
  notes](https://github.com/KeRNeLith/QuikGraph/blob/master/RELEASE_NOTES.md)).
  The binary format is `BinaryFormatter`, which the maintainer names as
  the blocker for a .NET 5 target ([discussion
  25](https://github.com/KeRNeLith/QuikGraph/discussions/25)). GraphML
  maps vertex, edge and graph properties marked `XmlAttribute`, of six
  primitive types, through IL generated at run time ([wiki, GraphML
  Serialization](https://github.com/KeRNeLith/QuikGraph/wiki/GraphML-Serialization)).
- Target frameworks of the core: `net35`, `net40`, `net45`,
  `netstandard1.3`, `netstandard2.0`; no `net5.0` or later target
  ([QuikGraph.csproj](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/QuikGraph.csproj)).
  Language version 7, so no nullable reference type annotations;
  nullness is expressed with JetBrains annotations compiled in as
  internal types
  ([Directory.Build.props](https://github.com/KeRNeLith/QuikGraph/blob/master/Directory.Build.props),
  [release notes,
  2.0.0](https://github.com/KeRNeLith/QuikGraph/blob/master/RELEASE_NOTES.md)).
  No generic math, spans or `IReadOnly*` collections follow from those
  targets.
- Dependencies of the core: none, except `NETStandard.Library` on
  `netstandard1.3`. Strong-named since 2.2.0, CLS compliant since 2.5.0,
  Source Link symbols
  ([NuGet](https://www.nuget.org/packages/QuikGraph/2.5.0), [release
  notes](https://github.com/KeRNeLith/QuikGraph/blob/master/RELEASE_NOTES.md)).
- Tests: NUnit 3; the generated, parameterised PEX tests of the original
  were dropped ([README,
  Notes](https://github.com/KeRNeLith/QuikGraph/blob/master/README.md#notes)).

Satellite packages:

| Package | Adds | Targets and dependencies | Source |
|---|---|---|---|
| `QuikGraph.Serialization` | GraphML read and write, a custom XML format read and write, binary read and write (obsolete below .NET Framework 4.6.1), DGML write | `net35`, `net40`, `net461`, `netstandard1.3`, `netstandard2.0`, `netstandard2.1`; `System.Reflection.Emit.Lightweight` on `netstandard2.0` | [NuGet](https://www.nuget.org/packages/QuikGraph.Serialization), [API](https://kernelith.github.io/QuikGraph/api/QuikGraph.Serialization.html) |
| `QuikGraph.Graphviz` | DOT text generation with formatting events and a typed model of DOT attributes; `ToSvg`, obsolete since 2.5.0 | same five targets as the core | [NuGet](https://www.nuget.org/packages/QuikGraph.Graphviz), [wiki](https://github.com/KeRNeLith/QuikGraph/wiki/Visualization-Using-Graphviz) |
| `QuikGraph.Data` | `DataSetGraph`: tables as vertices, relations as edges, with a DOT renderer | `net35`, `netstandard2.0`; depends on `QuikGraph.Graphviz` | [NuGet](https://www.nuget.org/packages/QuikGraph.Data), [wiki](https://github.com/KeRNeLith/QuikGraph/wiki/DataSetGraph) |
| `QuikGraph.MSAGL` | Populators that convert a graph into an MSAGL graph for layout | `netstandard2.0`; `AutomaticGraphLayout` and `AutomaticGraphLayout.Drawing` 1.1.11 | [NuGet](https://www.nuget.org/packages/QuikGraph.MSAGL), [wiki](https://github.com/KeRNeLith/QuikGraph/wiki/Visualization-Using-MSAGL) |
| `QuikGraph.Petri` | Petri net model (`PetriNet`, places, transitions, arcs) and `PetriNetSimulator` | `net35`, `net40`, `netstandard1.3`, `netstandard2.0` | [NuGet](https://www.nuget.org/packages/QuikGraph.Petri), [API](https://kernelith.github.io/QuikGraph/api/QuikGraph.Petri.html) |
| `GraphShape`, `GraphShape.Controls` (same author, separate repository) | Layout algorithms and a WPF control over QuikGraph graphs; 237,186 and 38,499 downloads | MIT; last push 2024-01-07 | [repository](https://github.com/KeRNeLith/GraphShape), [wiki](https://github.com/KeRNeLith/QuikGraph/wiki/Visualization-Using-GraphShape) |

#### Algorithm families

| Family | Algorithms | Depth | Notes | Source |
|---|---|---|---|---|
| F01 Traversal and search | `BreadthFirstSearchAlgorithm`, `UndirectedBreadthFirstSearchAlgorithm`, `DepthFirstSearchAlgorithm`, `UndirectedDepthFirstSearchAlgorithm`, `EdgeDepthFirstSearchAlgorithm` (colours edges, not vertices), `ImplicitDepthFirstSearchAlgorithm`, `ImplicitEdgeDepthFirstSearchAlgorithm`, `BidirectionalDepthFirstSearchAlgorithm` (documented as searching in depth and in height, on a bidirectional graph), `BestFirstFrontierSearchAlgorithm` (frontier search, Korf et al.), `CloneableVertexGraphExplorerAlgorithm` (state-space exploration through transition factories); extensions `TreeBreadthFirstSearch`, `TreeDepthFirstSearch`, `Roots`, `Sinks` | substantial | Event-based visitors; depth limit and `ProcessAllComponents` on depth-first search; out-edge filter. No lexicographic BFS, iterative deepening, bidirectional BFS or lazy enumeration. Multi-source BFS only by pre-loading the queue ([issue 29](https://github.com/KeRNeLith/QuikGraph/issues/29)) | [API, Search](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.Search.html), [API, Exploration](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.Exploration.html) |
| F02 Shortest paths | `DijkstraShortestPathAlgorithm`, `UndirectedDijkstraShortestPathAlgorithm`, `AStarShortestPathAlgorithm`, `BellmanFordShortestPathAlgorithm`, `DagShortestPathAlgorithm`, `FloydWarshallAllShortestPathAlgorithm`, `YenShortestPathsAlgorithm` (k shortest loopless paths), `HoffmanPavleyRankedShortestPathAlgorithm` (k shortest paths, 1959 method) | substantial | Weights `double` by delegate; Fibonacci-heap queue. No Johnson, bidirectional Dijkstra, speed-up technique, all-shortest-paths or early exit at the target ([issue 62](https://github.com/KeRNeLith/QuikGraph/issues/62)). Yen and Hoffman-Pavley have different input constraints | [API, ShortestPath](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.ShortestPath.html), [API, RankedShortestPath](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.RankedShortestPath.html) |
| F03 Connectivity and components | `ConnectedComponentsAlgorithm` (undirected), `StronglyConnectedComponentsAlgorithm` (DFS-based), `WeaklyConnectedComponentsAlgorithm`, `IncrementalConnectedComponentsAlgorithm` (union-find), `TransitiveClosureAlgorithm`, `ForestDisjointSet` with `ComputeDisjointSet`, `IsolatedVertices` | substantial | No biconnected components, bridges, articulation points, k-connectivity or reachability index. Dominators removed as unfinished ([issue 3](https://github.com/KeRNeLith/QuikGraph/issues/3), open since 2020) | [API, ConnectedComponents](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.ConnectedComponents.html), [wiki, Strongly Connected Components](https://github.com/KeRNeLith/QuikGraph/wiki/Strongly-Connected-Components) |
| F04 Spanning trees | `PrimMinimumSpanningTreeAlgorithm`, `KruskalMinimumSpanningTreeAlgorithm`, `CyclePoppingRandomTreeAlgorithm` (Wilson-Propp uniform random tree) | partial | Prim and Kruskal take undirected graphs only. No Borůvka, arborescence or Steiner tree | [API, MinimumSpanningTree](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.MinimumSpanningTree.html), [wiki](https://github.com/KeRNeLith/QuikGraph/wiki/Minimum-Spanning-Tree) |
| F05 Flows and cuts | `EdmondsKarpMaximumFlowAlgorithm`; helpers `ReversedEdgeAugmentorAlgorithm`, `MultiSourceSinkGraphAugmentorAlgorithm`, `AllVerticesGraphAugmentorAlgorithm`, `GraphBalancerAlgorithm` | partial | One maximum-flow algorithm; caller manages reversed edges. No minimum cut API ([issue 92](https://github.com/KeRNeLith/QuikGraph/issues/92)), minimum-cost flow ([issue 64](https://github.com/KeRNeLith/QuikGraph/issues/64)), push-relabel or Gomory-Hu | [API, MaximumFlow](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.MaximumFlow.html), [wiki](https://github.com/KeRNeLith/QuikGraph/wiki/Maximum-Flow) |
| F06 Matching and assignment | `MaximumBipartiteMatchingAlgorithm` (reduction to maximum flow), `HungarianAlgorithm` (assignment on an integer cost matrix, with step-by-step iterations) | partial | Caller passes the two vertex sets. No Hopcroft-Karp, general (blossom) matching, weighted graph matching or stable matching | [wiki, Maximum Bipartite Matching](https://github.com/KeRNeLith/QuikGraph/wiki/Maximum-Bipartite-Matching), [API, Assignment](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.Assignment.html) |
| F07 Cycles, Eulerian and Hamiltonian | `IsDirectedAcyclicGraph`, `IsUndirectedAcyclicGraph` (cycle detection), `EulerianTrailAlgorithm`, `IsEulerianGraphAlgorithm`, `IsHamiltonianGraphAlgorithm`, `OddVertices` | partial | No cycle enumeration ([issue 72](https://github.com/KeRNeLith/QuikGraph/issues/72)), cycle basis, Chinese postman, minimum mean cycle or feedback set. The method behind the Hamiltonian test is not documented | [API, Algorithms](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.html), [API, AlgorithmExtensions](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.AlgorithmExtensions.html) |
| F08 DAGs and orderings | `TopologicalSortAlgorithm` (DFS-based), `SourceFirstTopologicalSortAlgorithm` (by in-degree), `SourceFirstBidirectionalTopologicalSortAlgorithm` (forward or backward), `UndirectedTopologicalSortAlgorithm`, `UndirectedFirstTopologicalSortAlgorithm`, `DagShortestPathAlgorithm`, `TransitiveReductionAlgorithm`, critical-distance relaxer for longest paths | substantial | `NonAcyclicGraphException` on a cycle. No layering or level decomposition ([issue 77](https://github.com/KeRNeLith/QuikGraph/issues/77)); no ready longest-path call ([issue 39](https://github.com/KeRNeLith/QuikGraph/issues/39)) | [API, TopologicalSort](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.TopologicalSort.html), [wiki](https://github.com/KeRNeLith/QuikGraph/wiki/Topological-Sort) |
| F09 Tree algorithms | `TarjanOfflineLeastCommonAncestorAlgorithm` (offline LCA with union-find) | partial | Nothing else for trees | [wiki](https://github.com/KeRNeLith/QuikGraph/wiki/Tarjan-Offline-Least-Common-Ancestor) |
| F10 Colouring | `VertexColoringAlgorithm` | partial | A greedy heuristic whose summary speaks of the minimum number of colours; two pull requests to rename it `GreedyVertexColoringAlgorithm` were closed unmerged ([PR 66](https://github.com/KeRNeLith/QuikGraph/pull/66), [PR 67](https://github.com/KeRNeLith/QuikGraph/pull/67)). No DSATUR, edge colouring or exact method | [API, VertexColoring](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.VertexColoring.html) |
| F11 Cliques, covers | `MinimumVertexCoverApproximationAlgorithm` (randomised; documented as a modified version of the Gavril and Yannakakis algorithm); `MaximumCliqueAlgorithmBase` (abstract, no concrete subclass) | partial | Bron-Kerbosch removed as a draft ([issue 2](https://github.com/KeRNeLith/QuikGraph/issues/2), open since 2020). No independent set, dominating set or k-core | [API, VertexCover](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.VertexCover.html), [API, Cliques](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.Cliques.html) |
| F14 Centrality and link analysis | `PageRankAlgorithm` (damping, tolerance, iteration cap) | partial | Requires `IBidirectionalGraph`. Centrality approximation removed as a draft ([issue 1](https://github.com/KeRNeLith/QuikGraph/issues/1)). No degree, closeness, betweenness or eigenvector centrality | [API, Ranking](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.Ranking.html) |
| F19 Operators, transformations, views | `CondensationGraphAlgorithm` (`CondensateStronglyConnected`, `CondensateWeaklyConnected`), `EdgeMergeCondensationGraphAlgorithm` (`CondensateEdges`), `ReversedBidirectionalGraph`, `UndirectedBidirectionalGraph`, `BidirectionalAdapterGraph`, nine `Filtered*Graph` views with vertex and edge predicates, `Clone` | partial | Views and condensation only. No complement, union, product, line graph, contraction or induced-subgraph call | [API, Condensation](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.Condensation.html), [API, Predicates](https://kernelith.github.io/QuikGraph/api/QuikGraph.Predicates.html) |
| F21 Spectral and random-walk methods | `RandomWalkAlgorithm` with edge chains `NormalizedMarkovEdgeChain`, `WeightedMarkovEdgeChain`, `VanishingWeightedMarkovEdgeChain`, `RoundRobinEdgeChain` | partial | Random walks only; no matrices or spectra | [API, RandomWalks](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.RandomWalks.html) |
| F22 Partitioning | `KernighanLinAlgorithm` (bisection) | partial | Needs tagged undirected edges; two parts only | [API, GraphPartition](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.GraphPartition.html) |
| F23 Hard optimisation and approximation | `TSP` (travelling salesman; method not documented), vertex-cover approximation (listed under F11) | partial | `TSP` is bound to the concrete `BidirectionalGraph` class ([issue 68](https://github.com/KeRNeLith/QuikGraph/issues/68)) | [API, TSP](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.TSP.html) |
| F24 Dynamic algorithms | `IncrementalConnectedComponentsAlgorithm` | partial | Additions only; a removal throws | [wiki](https://github.com/KeRNeLith/QuikGraph/wiki/Incremental-Connected-Components) |
| F28 Other: Petri nets | `PetriNet`, `PetriNetSimulator` in `QuikGraph.Petri` | partial | A model and a token simulator, no analysis | [API, Petri](https://kernelith.github.io/QuikGraph/api/QuikGraph.Petri.html) |
| F28 Other: relational schema graphs | `DataSetGraph` in `QuikGraph.Data` | partial | Adapter, used with topological sort | [wiki, DataSetGraph](https://github.com/KeRNeLith/QuikGraph/wiki/DataSetGraph) |

Families with no support found: F12, F13, F15, F16, F17, F18, F20, F26,
F27, and F25 in the core (layout is delegated to GraphShape, MSAGL and
Graphviz through bridges, [wiki,
Visualization](https://github.com/KeRNeLith/QuikGraph/wiki/Visualization)).
Checked against the [API namespace
list](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.html),
the [Algorithms source
tree](https://github.com/KeRNeLith/QuikGraph/tree/master/src/QuikGraph/Algorithms)
and the [wiki
contents](https://github.com/KeRNeLith/QuikGraph/wiki/README).

Inherited but not shipped: F# sources carried over from YC.QuickGraph
sit in a `Tmp` folder outside every package, covering bipartite
dimension, complete colouring, chromatic polynomial, domatic partition,
a genetic minimum dominating set, edge colouring, a Berger-Shor feedback
arc set, maximum independent set, induced paths and maximum cardinality
([src/Tmp/QuickGraphFS](https://github.com/KeRNeLith/QuikGraph/tree/master/src/Tmp/QuickGraphFS/Algorithms)).
The package description says the F# parts and adapters of the original
are left out ([NuGet
description](https://www.nuget.org/packages/QuikGraph/2.5.0)).

#### Generators

| Kind | Generators | Source |
|---|---|---|
| Classic and named graphs | none | [API, Algorithms](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.html) |
| Random models | `RandomGraphFactory.Create`: fills a directed or an undirected graph with a given number of vertices and of random edges, with a self-edge switch, vertex and edge factories and a caller-supplied `Random`; `GetVertex` and `GetEdge` pick a random element. No named model (Erdős-Rényi G(n,p), Barabási-Albert, Watts-Strogatz) | [API, RandomGraphFactory](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.RandomGraphFactory.html) |
| Other | `CyclePoppingRandomTreeAlgorithm` draws a random spanning tree of an existing graph; `TransitionFactoryImplicitGraph` grows a graph from transition factories | [API, RandomWalks](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.RandomWalks.html), [API, Exploration](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.Exploration.html) |

#### I/O formats

| Format | Read | Write | Source |
|---|---|---|---|
| GraphML | yes | yes | `QuikGraph.Serialization`; attribute-mapped properties of six primitive types; optional schema validation; tagged-edge data is not written ([issue 31](https://github.com/KeRNeLith/QuikGraph/issues/31), open). [wiki](https://github.com/KeRNeLith/QuikGraph/wiki/GraphML-Serialization) |
| Custom XML (caller names the elements) | yes | yes | [wiki, Xml Serialization](https://github.com/KeRNeLith/QuikGraph/wiki/Xml-Serialization) |
| .NET binary (`BinaryFormatter`) | yes | yes | Obsolete below .NET Framework 4.6.1 since 2.5.0; a custom binder to control the deserialized types was added in 2.2.2. [wiki](https://github.com/KeRNeLith/QuikGraph/wiki/.NET-Serialization), [release notes](https://github.com/KeRNeLith/QuikGraph/blob/master/RELEASE_NOTES.md) |
| DGML (Visual Studio directed graph markup) | no | yes | `ToDirectedGraphML`, `WriteXml`; no custom property values ([issue 93](https://github.com/KeRNeLith/QuikGraph/issues/93)). [API](https://kernelith.github.io/QuikGraph/api/QuikGraph.Serialization.DirectedGraphMLExtensions.html) |
| DOT (Graphviz) | no | yes | `QuikGraph.Graphviz`; a DOT reader was removed and has been an open request since 2020 ([issue 4](https://github.com/KeRNeLith/QuikGraph/issues/4)). [wiki](https://github.com/KeRNeLith/QuikGraph/wiki/Visualization-Using-Graphviz) |
| SVG | no | obsolete | `ToSvg` called a public web service that shut down ([issue 48](https://github.com/KeRNeLith/QuikGraph/issues/48)) |
| MSAGL graph object | no | yes | `ToMsaglGraph`. [wiki](https://github.com/KeRNeLith/QuikGraph/wiki/Visualization-Using-MSAGL) |
| ADO.NET `DataSet` | yes | no | `ToGraph`. [wiki](https://github.com/KeRNeLith/QuikGraph/wiki/DataSetGraph) |
| Edge list, adjacency list, GML, GEXF, JSON, Matrix Market, DIMACS, graph6 | no | no | not in any package ([API, Serialization](https://kernelith.github.io/QuikGraph/api/QuikGraph.Serialization.html)) |

#### Documented pain points and design lessons

Sources read: all 81 issues and pull requests of the QuikGraph tracker
(63 issues, 18 pull requests; the 45 most-commented threads in full),
its 11 discussions, the 100 most-commented items of
YaccConstructor/QuickGraph and the three issues of pelikhan/quickgraph
([QuikGraph issues by
comments](https://github.com/KeRNeLith/QuikGraph/issues?q=sort%3Acomments-desc),
[discussions](https://github.com/KeRNeLith/QuikGraph/discussions), [YC
issues by
comments](https://github.com/YaccConstructor/QuickGraph/issues?q=sort%3Acomments-desc)).

Why the fork exists (stated reasons):
- To offer the library as clean NuGet packages built with current .NET
  tooling, with fixes for defects of the original and wide target
  support
  ([README](https://github.com/KeRNeLith/QuikGraph/blob/master/README.md#what-is-quikgraph)).
- YC.QuickGraph could not reach .NET Core: it was tied to Code
  Contracts, PEX-generated tests and F# sources; the request stayed open
  from 2016 with 17 comments ([YC issue
  149](https://github.com/YaccConstructor/QuickGraph/issues/149)). The
  fork replaced Code Contracts with annotations, asserts and explicit
  throws, and PEX with NUnit ([library
  history](https://kernelith.github.io/QuikGraph/documentation/history.html)).
- The fork author reported that the contracts in the published YC
  package were not enforced, so calls that should have failed went
  through ([YC issue 149, comment of
  2019-12-30](https://github.com/YaccConstructor/QuickGraph/issues/149)).
- 1.0.0 removed algorithms judged wrong or unfinished from the public
  API; they became issues 1 to 4 and are still open ([release notes,
  1.0.0](https://github.com/KeRNeLith/QuikGraph/blob/master/RELEASE_NOTES.md),
  [issue 1](https://github.com/KeRNeLith/QuikGraph/issues/1), [issue
  2](https://github.com/KeRNeLith/QuikGraph/issues/2), [issue
  3](https://github.com/KeRNeLith/QuikGraph/issues/3), [issue
  4](https://github.com/KeRNeLith/QuikGraph/issues/4)).

Result shapes and algorithm objects:
- Algorithm objects expose their working dictionaries as public mutable
  properties; the maintainer agreed this leaks implementation detail and
  that the API needs harmonising. The follow-up to add `TryGet` and
  `Get` accessors everywhere is open since 2020; only distances got an
  interface (`IDistancesCollection`, 2.3.0) ([issue
  13](https://github.com/KeRNeLith/QuikGraph/issues/13), [issue
  15](https://github.com/KeRNeLith/QuikGraph/issues/15), [PR
  22](https://github.com/KeRNeLith/QuikGraph/pull/22)).
- Shortest-path algorithms return a distance for unreachable vertices,
  and the sentinel differs between algorithms (`double.MaxValue` or
  positive infinity) ([issue
  13](https://github.com/KeRNeLith/QuikGraph/issues/13)).
- Constructors take no options object, so behaviour such as eager
  initialisation cannot be switched without a breaking change; request
  open since 2020 ([issue
  14](https://github.com/KeRNeLith/QuikGraph/issues/14)).
- Getting a result takes a constructor, an observer, a `using` block,
  `Compute` and a `Try` call; users ask for plain examples and report
  failing to run a depth-first search for cycle detection ([discussion
  60](https://github.com/KeRNeLith/QuikGraph/discussions/60), [issue
  71](https://github.com/KeRNeLith/QuikGraph/issues/71), [YC issue
  189](https://github.com/YaccConstructor/QuickGraph/issues/189)).
- Everything runs eagerly; a request for lazy traversal sequences usable
  in LINQ is unanswered ([issue
  76](https://github.com/KeRNeLith/QuikGraph/issues/76)).
- A user expected the Dijkstra extension to return several paths and
  found one; all shortest paths are not available ([issue
  69](https://github.com/KeRNeLith/QuikGraph/issues/69), [YC issue
  195](https://github.com/YaccConstructor/QuickGraph/issues/195)).
- A method named `HasCycles` tests an edge sequence, not a graph, and
  was reported as a wrong result ([issue
  55](https://github.com/KeRNeLith/QuikGraph/issues/55)).
- A member users had overridden in QuickGraph
  (`EdgeDepthFirstSearchAlgorithm.Visit`) became private in the fork,
  removing an extension point ([issue
  39](https://github.com/KeRNeLith/QuikGraph/issues/39)).

Naming and the model:
- `BidirectionalGraph` is read as undirected (one user got no path from
  Dijkstra for that reason) or as a graph of two-way arcs; it means a
  directed graph with in-edge access ([issue
  8](https://github.com/KeRNeLith/QuikGraph/issues/8), [issue
  46](https://github.com/KeRNeLith/QuikGraph/issues/46)).
- `Edge` is directed, which newcomers do not expect; the class comment
  was amended after a report ([issue
  18](https://github.com/KeRNeLith/QuikGraph/issues/18)).
- Undirected edges keep `Source` and `Target` and the constructor throws
  unless the endpoints arrive sorted; reported as surprising in 2021,
  and a pull request to sort them in the constructor has waited since
  2023 ([issue 32](https://github.com/KeRNeLith/QuikGraph/issues/32),
  [PR 70](https://github.com/KeRNeLith/QuikGraph/pull/70)).
- The edge is a caller-defined generic type, and algorithms assume more
  than `IEdge` promises: value-type edges broke maximum flow through
  null comparisons ([YC issue
  186](https://github.com/YaccConstructor/QuickGraph/issues/186));
  struct edges were removed in 1.0.0 and restored in 2.0.0 ([release
  notes](https://github.com/KeRNeLith/QuikGraph/blob/master/RELEASE_NOTES.md));
  Yen and TSP demand specific concrete edge or graph classes ([PR
  84](https://github.com/KeRNeLith/QuikGraph/pull/84), [issue
  68](https://github.com/KeRNeLith/QuikGraph/issues/68)).
- Equal but distinct vertex instances leave the graph holding different
  instances in different places ([issue
  45](https://github.com/KeRNeLith/QuikGraph/issues/45), open).
- Parallel edges are admitted by default, yet the edge depth-first
  search and its predecessor recorder lose paths through them; open
  since 2020 after nine comments and an abandoned fix branch ([issue
  21](https://github.com/KeRNeLith/QuikGraph/issues/21)). A hang in path
  reconstruction on a graph with two-way edges is also open ([issue
  57](https://github.com/KeRNeLith/QuikGraph/issues/57)).
- Algorithms are bound to narrow interfaces that common graphs do not
  implement: `ComputeDisjointSet` needs `IUndirectedGraph`,
  Hoffman-Pavley and PageRank need `IBidirectionalGraph`, so an
  `AdjacencyGraph` user must convert first ([discussion
  82](https://github.com/KeRNeLith/QuikGraph/discussions/82),
  [discussion
  86](https://github.com/KeRNeLith/QuikGraph/discussions/86)). The
  reversed view changes the edge type to `SReversedEdge`, so results no
  longer match the caller's edges ([issue
  59](https://github.com/KeRNeLith/QuikGraph/issues/59)).
- Maximum flow and bipartite matching mutate the caller's graph and need
  vertex and edge factories ([wiki, Maximum
  Flow](https://github.com/KeRNeLith/QuikGraph/wiki/Maximum-Flow)).
- One concrete graph throws `NotSupportedException` from an interface
  member (`BidirectionalMatrixGraph.RemoveEdgeIf`)
  ([source](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/Structures/Graphs/BidirectionalMatrixGraph.cs)).

Performance and memory:
- Removing 0.3 million of 1.3 million vertices with `RemoveVertexIf` had
  not finished after twelve hours; fixed in 2.4.0 ([issue
  40](https://github.com/KeRNeLith/QuikGraph/issues/40)).
- Shortest-path algorithms initialise colour and distance dictionaries
  for every vertex before starting, which makes a local query cost the
  whole graph ([issue
  13](https://github.com/KeRNeLith/QuikGraph/issues/13), [issue
  14](https://github.com/KeRNeLith/QuikGraph/issues/14)). There is no
  early exit at the target and no edge filter on shortest paths ([issue
  62](https://github.com/KeRNeLith/QuikGraph/issues/62)).
- Allocation pressure: boxing of struct vertices through `object.Equals`
  (fixed in 2.1.0, [issue
  5](https://github.com/KeRNeLith/QuikGraph/issues/5)); boxed
  enumerators, closures and disposables in observers, where a pull
  request with ten comments was closed unmerged ([PR
  42](https://github.com/KeRNeLith/QuikGraph/pull/42)); garbage on every
  path search in a game loop, unanswered ([issue
  73](https://github.com/KeRNeLith/QuikGraph/issues/73)). A third party
  published a fork in 2026 to tune memory use in shortest paths
  ([opticfluorine.QuikGraph](https://www.nuget.org/packages/opticfluorine.QuikGraph)).
- `AddEdge` looks up both endpoints on each call; an unchecked path was
  requested and left open ([issue
  47](https://github.com/KeRNeLith/QuikGraph/issues/47)). The
  `edgeCapacity` constructor argument allocates per vertex, which the
  documentation does not say ([issue
  79](https://github.com/KeRNeLith/QuikGraph/issues/79)). Priority
  queues cannot be cleared for reuse ([issue
  78](https://github.com/KeRNeLith/QuikGraph/issues/78)).
- Serialization of large graphs: a user reported about 5 GB of memory to
  write a 250 MB stream for 500 thousand vertices, later attributing
  part of it to their own edge type and measuring 170 MB of working
  memory for a 12 MB stream at 50 thousand vertices; another reports
  minutes to read a graph of 100 thousand vertices ([issue
  19](https://github.com/KeRNeLith/QuikGraph/issues/19), [discussion
  49](https://github.com/KeRNeLith/QuikGraph/discussions/49)).
- No parallel algorithm; a request for parallel k shortest paths on 600
  thousand edges was closed ([issue
  24](https://github.com/KeRNeLith/QuikGraph/issues/24)).
- No way to switch vertices or edges off for one query without
  rebuilding the graph was found by a user, although filtered views
  exist ([issue 80](https://github.com/KeRNeLith/QuikGraph/issues/80)).

Missing algorithms that users asked for, all open:
- Graph isomorphism ([issue
  44](https://github.com/KeRNeLith/QuikGraph/issues/44)); enumeration of
  simple cycles ([issue
  72](https://github.com/KeRNeLith/QuikGraph/issues/72), [YC issue
  188](https://github.com/YaccConstructor/QuickGraph/issues/188));
  minimum-cost flow ([issue
  64](https://github.com/KeRNeLith/QuikGraph/issues/64)); minimum cut
  and all edge cuts, which older versions had ([issue
  92](https://github.com/KeRNeLith/QuikGraph/issues/92));
  resource-constrained shortest paths ([issue
  43](https://github.com/KeRNeLith/QuikGraph/issues/43)); dominators,
  with a community patch posted in 2025 and not merged ([issue
  3](https://github.com/KeRNeLith/QuikGraph/issues/3)); maximum clique
  ([issue 2](https://github.com/KeRNeLith/QuikGraph/issues/2));
  centrality ([issue
  1](https://github.com/KeRNeLith/QuikGraph/issues/1)); layering of a
  DAG ([issue 77](https://github.com/KeRNeLith/QuikGraph/issues/77));
  longest paths ([issue
  39](https://github.com/KeRNeLith/QuikGraph/issues/39)); all paths
  between two vertices with a length bound ([discussion
  86](https://github.com/KeRNeLith/QuikGraph/discussions/86));
  multi-source BFS ([issue
  29](https://github.com/KeRNeLith/QuikGraph/issues/29)); bidirectional
  BFS ([YC issue
  141](https://github.com/YaccConstructor/QuickGraph/issues/141));
  better colouring than greedy ([PR
  66](https://github.com/KeRNeLith/QuikGraph/pull/66)); a DOT reader
  ([issue 4](https://github.com/KeRNeLith/QuikGraph/issues/4), [YC issue
  190](https://github.com/YaccConstructor/QuickGraph/issues/190)).
- Correctness defects found in inherited algorithms: A* did not apply
  the heuristic on tree edges, a fault traced back to the CodePlex code
  ([PR 12](https://github.com/KeRNeLith/QuikGraph/pull/12)); Yen
  returned wrong paths ([YC issue
  178](https://github.com/YaccConstructor/QuickGraph/issues/178));
  transitive reduction dropped isolated vertices ([YC issue
  198](https://github.com/YaccConstructor/QuickGraph/issues/198)). The
  maintainer noted that the existing tests were generic and did not
  check algorithm output in depth ([PR
  12](https://github.com/KeRNeLith/QuikGraph/pull/12)).
- Missing graph models: no request for hypergraphs or mixed graphs
  appears in either tracker; requests concern views (a reversed view of
  a non-bidirectional graph, [issue
  46](https://github.com/KeRNeLith/QuikGraph/issues/46)) and undirected
  support in serializers ([issue
  10](https://github.com/KeRNeLith/QuikGraph/issues/10)).

Serialization, platforms and dependencies:
- GraphML generates IL at run time, which fails where dynamic code is
  unavailable (Unity release builds, .NET Standard profiles) ([issue
  33](https://github.com/KeRNeLith/QuikGraph/issues/33), [wiki,
  Unity](https://github.com/KeRNeLith/QuikGraph/wiki/Unity3D-Integration)).
- Binary serialization failed on .NET Core because graphs held delegates
  ([issue 19](https://github.com/KeRNeLith/QuikGraph/issues/19)), and
  `BinaryFormatter` together with the serializable marking of core types
  is the stated reason no .NET 5 target shipped ([discussion
  25](https://github.com/KeRNeLith/QuikGraph/discussions/25)). A user
  asked whether serialization belongs in the core at all ([discussion
  49](https://github.com/KeRNeLith/QuikGraph/discussions/49)).
- `ToSvg` depended on a public web service that closed; users had not
  known a network call was involved ([issue
  48](https://github.com/KeRNeLith/QuikGraph/issues/48), [discussion
  49](https://github.com/KeRNeLith/QuikGraph/discussions/49)).
- GraphML drops the tag of tagged edges ([issue
  31](https://github.com/KeRNeLith/QuikGraph/issues/31), open); control
  of GraphML ids needed a documentation request ([issue
  30](https://github.com/KeRNeLith/QuikGraph/issues/30)).
- The MSAGL bridge has had strong-name and package-identity conflicts
  three times ([issue
  9](https://github.com/KeRNeLith/QuikGraph/issues/9), [issue
  23](https://github.com/KeRNeLith/QuikGraph/issues/23), [issue
  91](https://github.com/KeRNeLith/QuikGraph/issues/91)); a vulnerable
  transitive `System.Drawing.Common` is reported and unanswered ([issue
  90](https://github.com/KeRNeLith/QuikGraph/issues/90)).
- Game developers on Unity are a visible share of reporters and need
  allocation-free hot paths and no run-time code generation ([PR
  42](https://github.com/KeRNeLith/QuikGraph/pull/42), [issue
  62](https://github.com/KeRNeLith/QuikGraph/issues/62), [issue
  73](https://github.com/KeRNeLith/QuikGraph/issues/73), [PR
  50](https://github.com/KeRNeLith/QuikGraph/pull/50)).

Documentation:
- Requests for documentation recur in every generation: [YC issue
  148](https://github.com/YaccConstructor/QuickGraph/issues/148) (14
  comments, the CodePlex manual was nearly lost), [issue
  7](https://github.com/KeRNeLith/QuikGraph/issues/7), [issue
  18](https://github.com/KeRNeLith/QuikGraph/issues/18), [discussion
  60](https://github.com/KeRNeLith/QuikGraph/discussions/60).
- The wiki is the manual and is hard to navigate; a user missed most of
  its pages ([issue
  8](https://github.com/KeRNeLith/QuikGraph/issues/8)). Five pages
  listed in its contents do not exist, such as
  [DelegateImplicitGraph](https://github.com/KeRNeLith/QuikGraph/wiki/DelegateImplicitGraph).
  The README still links the closed CodePlex documentation
  ([README](https://github.com/KeRNeLith/QuikGraph/blob/master/README.md#where-to-go-next)).
- The API reference is generated from XML comments, mostly one-line
  summaries; no page states complexity, and few state the method used
  ([API,
  ShortestPath](https://kernelith.github.io/QuikGraph/api/QuikGraph.Algorithms.ShortestPath.html)).
- Two documentation pull requests wait unreviewed since 2024 ([PR
  83](https://github.com/KeRNeLith/QuikGraph/pull/83), [PR
  88](https://github.com/KeRNeLith/QuikGraph/pull/88)).

Release cadence and stewardship:
- Release dates of the core: 1.0.0 2019-12-11, 1.0.1 2020-01-20, 2.0.0
  2020-02-16, 2.1.0 2020-05-11, 2.2.0 2020-06-06, 2.3.0 2021-02-04,
  2.4.0 2022-07-03, 2.5.0 2022-07-04 ([NuGet
  versions](https://www.nuget.org/packages/QuikGraph#versions-body-tab),
  [registration
  index](https://api.nuget.org/v3/registration5-gz-semver2/quikgraph/index.json)).
- Satellites: Serialization 2.0.0 2020-02-16, 2.1.0 2020-05-11, 2.2.0
  2020-06-06, 2.2.1 2020-06-19, 2.2.2 2020-07-18, then 2.3.0, 2.4.0,
  2.5.0 with the core; Graphviz 2.1.0 2020-06-03, 2.1.1 and 2.2.0
  2020-06-06, 2.3.0 2021-02-04, 2.3.1 2021-08-30, 2.4.0, 2.5.0; Data
  2.2.0 2020-06-11; MSAGL 2.2.0 2020-06-18; Petri 2.2.0 2020-06-24,
  2.2.1 2020-06-25; each then 2.3.0, 2.4.0 and 2.5.0 with the core
  ([GitHub releases](https://github.com/KeRNeLith/QuikGraph/releases),
  [Serialization](https://www.nuget.org/packages/QuikGraph.Serialization#versions-body-tab),
  [Graphviz](https://www.nuget.org/packages/QuikGraph.Graphviz#versions-body-tab)).
- 2.0.0 followed 1.0.0 by two months and split serialization out of the
  core package. The 1.0.0 notes announce public API breaks against
  YC.QuickGraph, and so do the first releases of the Graphviz (2.1.0),
  MSAGL and Petri (2.2.0) packages; later notes list obsoletions (2.3.0
  distances, 2.5.0 `ToSvg` and binary serialization) but no section
  named as a break ([release
  notes](https://github.com/KeRNeLith/QuikGraph/blob/master/RELEASE_NOTES.md)).
- Seventeen months between 2.3.0 and 2.4.0; nothing since 2022-07-04,
  over four years on the date checked
  ([releases](https://github.com/KeRNeLith/QuikGraph/releases)).
- A modern target was discussed from 2020-12, has a branch last touched
  2022-07-03, and never shipped; third parties published
  `VirtualQuikGraph5` (net5.0) and `FastGraph` (net6.0) instead
  ([discussion
  25](https://github.com/KeRNeLith/QuikGraph/discussions/25),
  [branch](https://github.com/KeRNeLith/QuikGraph/tree/features/net5_support),
  [discussion
  54](https://github.com/KeRNeLith/QuikGraph/discussions/54)).
- Pull requests: 18 in total, 7 merged, 6 closed unmerged, 5 open since
  2023-03 to 2024-08 with no human reply
  ([pulls](https://github.com/KeRNeLith/QuikGraph/pulls?q=is%3Apr)).
- Of 33 open issues, 16 have no comment at all; the oldest date from
  2020-02 ([open
  issues](https://github.com/KeRNeLith/QuikGraph/issues)).
- Users keep asking which fork is the real one ([YC issue
  173](https://github.com/YaccConstructor/QuickGraph/issues/173),
  [pelikhan issue 3](https://github.com/pelikhan/quickgraph/issues/3),
  [discussion
  54](https://github.com/KeRNeLith/QuikGraph/discussions/54)).

#### Lineage and forks

History of the line:
- QuickGraph 1.0 was published by Jonathan de Halleux on 2003-12-08; 2.0
  moved to generics, 3.0 to extension methods, 3.1 added the Fibonacci
  heap, 3.2 Code Contracts, 3.3 delegate graphs, 3.6 a portable class
  library build
  ([history](https://kernelith.github.io/QuikGraph/documentation/history.html)).
- YC.QuickGraph 3.7.1 added algorithms and a DOT parser and dropped the
  portable build
  ([history](https://kernelith.github.io/QuikGraph/documentation/history.html)).
- QuikGraph dropped Code Contracts and PEX, kept the C# core and split
  the rest into packages
  ([history](https://kernelith.github.io/QuikGraph/documentation/history.html),
  [README](https://github.com/KeRNeLith/QuikGraph/blob/master/README.md#packages)).

Downloads are NuGet totals on 2026-12-24 ([search API,
quickgraph](https://azuresearch-usnc.nuget.org/query?q=quickgraph&take=50&prerelease=true&semVerLevel=2.0.0),
[search API,
quikgraph](https://azuresearch-usnc.nuget.org/query?q=quikgraph&take=50&prerelease=true&semVerLevel=2.0.0)).

| Package or repository | Last release | Status | What distinguishes it | Downloads | Source |
|---|---|---|---|---|---|
| `QuickGraph` (original, Jonathan de Halleux, CodePlex) | 3.6.61119.7, 2011-11-20 | Dead on NuGet since 2011; the CodePlex archive address now redirects away | The root of the line; .NET Framework only | 5,021,995 | [NuGet](https://www.nuget.org/packages/QuickGraph) |
| `pelikhan/quickgraph` (the original author's GitHub copy) | no package | Dormant; last push 2019-04-02; the author wrote in 2019 that it is dormant and that pull requests are taken | Described as a migration from CodePlex in progress; MIT, unlike the MS-PL of YC.QuickGraph and QuikGraph | none | [repository](https://github.com/pelikhan/quickgraph), [issue 3](https://github.com/pelikhan/quickgraph/issues/3) |
| `YC.QuickGraph` (`YaccConstructor/QuickGraph`) | 3.7.4, 2018-08-27 (stable); 3.7.5-deta, 2019-01-17 (pre-release) | Abandoned; last commit 2019-12-29; 558 stars, 205 forks | A copy of the CodePlex sources continued by an unrelated team; added F# algorithms (Yen, TSP, colouring, DOT loader); depends on Code Contracts and FSharp.Core; never reached .NET Core | 129,296 | [repository](https://github.com/YaccConstructor/QuickGraph), [NuGet](https://www.nuget.org/packages/YC.QuickGraph), [issue 173](https://github.com/YaccConstructor/QuickGraph/issues/173) |
| `QuickGraphPCL` | 3.6.61114.2, 2015-06-08 | Dead | Portable class library repackaging, published for the GraphX layout library | 357,050 | [NuGet](https://www.nuget.org/packages/QuickGraphPCL) |
| `QuickGraphCore` (`mokeyish/QuickGraph`) | 1.0.0, 2017-08-17 | Dead | Repackaging under a `Core` name; its description is the original's and what it changed was not checked | 572,569 | [NuGet](https://www.nuget.org/packages/QuickGraphCore) |
| `QuickGraph.All` (`hcoona/quickgraph`) | 3.6.61119.8, 2017-12-15 | Repository archived | Repackaging of 3.6 | 318,688 | [NuGet](https://www.nuget.org/packages/QuickGraph.All) |
| `Sandwych.QuickGraph.Core` (`oldrev/Sandwych.QuickGraph`) | 1.0.0, 2018-03-01 | Dead; last push 2020-07-29 | Described as a port of QuickGraph to .NET Standard (1.6 and 2.0); the most downloaded port before QuikGraph | 4,146,988 | [NuGet](https://www.nuget.org/packages/Sandwych.QuickGraph.Core) |
| `Cogito.QuickGraph` | 0.1.0-unstable0012, 2018-11-03 | Dead | Described as new algorithms for QuickGraph | 3,987 | [NuGet](https://www.nuget.org/packages/Cogito.QuickGraph) |
| `Xenko.QuickGraph`, `Stride.QuickGraph` | 3.7.0, 2019-10-28 and 3.7.0, 2020-03-04 | Dead | Builds of 3.7.0 for .NET Standard 2.0, republished under two other package names | 357,283 and 106,166 | [NuGet](https://www.nuget.org/packages/Xenko.QuickGraph), [NuGet](https://www.nuget.org/packages/Stride.QuickGraph) |
| `QuickGraph.NETStandard` (`deepakkumar1984/QuickGraph.NETStandard`) | 4.0.0, 2025-12-21 (before it 3.8.0, 2019-08-07) | The only member of the line with a release in 2025; one release in six years | .NET Standard 2.1 port of the QuickGraph code, not of QuikGraph | 501,976 | [NuGet](https://www.nuget.org/packages/QuickGraph.NETStandard), [repository](https://github.com/deepakkumar1984/QuickGraph.NETStandard) |
| `FastGraph` and five satellites (`FastGraph/FastGraph`) | 3.0.0-alpha.1630, 2022-01-23; pre-releases only | Stalled; last push 2022-01-23; 13 stars | Fork of YC.QuickGraph and QuikGraph aimed at .NET 6 and C# 10, declared to trade API stability for that; made without notice to QuikGraph's maintainer | 12,069 (core) | [repository](https://github.com/FastGraph/FastGraph), [NuGet](https://www.nuget.org/packages/FastGraph), [discussion 54](https://github.com/KeRNeLith/QuikGraph/discussions/54) |
| `VirtualQuikGraph5` | 2.3.0, 2022-06-23 | One release | QuikGraph rebuilt with `net5.0` and `netstandard2.1` targets added | 3,951 | [NuGet](https://www.nuget.org/packages/VirtualQuikGraph5) |
| `HIT.QuickGraph` (`highway-it/graphsharp`) | 3.0.2, 2023-04-06 | Unknown | Described as a fork of QuickGraph for .NET 7.0; Apache-2.0; published from a Graph# repository | 11,533 | [NuGet](https://www.nuget.org/packages/HIT.QuickGraph) |
| `opticfluorine.QuikGraph` | 2.5.0, 2026-05-27 | New in 2026 | Fork of QuikGraph described as tuning memory use and garbage-collection pressure | 209 | [NuGet](https://www.nuget.org/packages/opticfluorine.QuikGraph) |
| `Metis.Net.QuikGraph` (`ComplexBits/metis-dotnet`) | 0.2.0, 2026-12-24 | New, published on the date checked | Not a fork: a bridge that runs METIS partitioning on QuikGraph graphs; `net8.0` and `net10.0` | 0 | [NuGet](https://www.nuget.org/packages/Metis.Net.QuikGraph) |

- The nine pre-QuikGraph package ids above total about 11.5 million
  downloads, against 18.9 million for `QuikGraph`; the family is spread
  over at least fifteen package ids ([search
  API](https://azuresearch-usnc.nuget.org/query?q=quickgraph&take=50&prerelease=true&semVerLevel=2.0.0)).
- No member of the line has a maintained release on a current .NET
  target: QuikGraph stops at `netstandard2.0`, FastGraph never left
  alpha, QuickGraph.NETStandard targets `netstandard2.1`
  ([QuikGraph.csproj](https://github.com/KeRNeLith/QuikGraph/blob/master/src/QuikGraph/QuikGraph.csproj),
  [FastGraph](https://www.nuget.org/packages/FastGraph),
  [QuickGraph.NETStandard](https://www.nuget.org/packages/QuickGraph.NETStandard)).
- Dependents that carried the line forward: GraphX (432,615 downloads),
  GraphShape (237,186), MassTransit's state-machine visualizer
  ([GraphX](https://www.nuget.org/packages/GraphX),
  [GraphShape](https://www.nuget.org/packages/GraphShape), [QuikGraph,
  Used By](https://www.nuget.org/packages/QuikGraph#usedby-body-tab)).

#### Unverified or could not check

- Time and space complexity of each algorithm: no API page or wiki page
  that was read states one, so none is recorded.
- Behaviour of each algorithm on a graph with no vertices, with
  self-loops or with parallel edges: not documented; the only evidence
  is defect reports ([issue
  21](https://github.com/KeRNeLith/QuikGraph/issues/21)).
- Behaviour when a graph is mutated while an algorithm runs: not
  documented. That graphs keep no version stamp is an observation from
  the graph sources, not a documented statement.
- Infinite and NaN weights: not documented.
- The method behind `TSP` and behind `IsHamiltonianGraphAlgorithm`: the
  reference gives one-line summaries only.
- Which strongly-connected-components method is used (Tarjan or
  another): the wiki names none `[unverified]`.
- Whether DGML can be read back: no reader was found in the API pages;
  not confirmed absent in the sources.
- Whether core graph types are serializable on every target: the marking
  depends on per-target compile constants and was not checked target by
  target.
- The body of [issue
  87](https://github.com/KeRNeLith/QuikGraph/issues/87) (serialization
  failure, 2024) was not read; only its title and dates.
- The repository's last-push timestamp is 2024-08-20, but no branch
  shows a commit after 2024-01-07; what was pushed could not be
  determined ([repository
  API](https://api.github.com/repos/KeRNeLith/QuikGraph)).
- The original CodePlex site and its documentation: the archive address
  redirects to a Microsoft page, so nothing of the original project's
  own pages could be read; its history is taken from QuikGraph's history
  page `[secondary]`.
- What the `Xenko.QuickGraph`, `Stride.QuickGraph`, `QuickGraphPCL`,
  `QuickGraphCore`, `QuickGraph.All` and `HIT.QuickGraph` packages
  changed in the code: only package metadata was read.
- GraphShape's algorithms: only its repository and package metadata were
  read; layout belongs to another inventory.
- NuGet figures for "downloads per day", "dependent packages" and
  "dependent repositories" come from the package page and were not
  cross-checked against the API.
- No test of any package was run; nothing here is an observation of
  behaviour, only of documentation, source layout and tracker content.

## Supplementary systems

The survey profiled, briefly, systems added for a specific reason: graph
APIs in statically typed, garbage-collected languages, systems built for
parallel or GPU execution, proprietary and product-bound catalogues as
breadth benchmarks, and the specialist tools that general-purpose
libraries wrap. This edition keeps the observations drawn across each
group and leaves the profiles out.

### Cross-cutting observations: typed APIs and scale

- Vertex identity takes five forms across the seven systems: a user
  object used as a map key
  ([Guava](https://github.com/google/guava/wiki/GraphsExplained#graph-elements-nodes-and-edges)),
  an interface carrying an integer ID
  ([gonum](https://github.com/gonum/gonum/blob/master/graph/graph.go)),
  an arbitrary integer
  ([SNAP](https://snap.stanford.edu/snap/quick.html)), an opaque handle
  owned by the graph
  ([LEDA](https://leda.uni-trier.de/leda/manual/graph.html)), and a
  dense index
  ([LAGraph](https://lagraph.readthedocs.io/en/latest/graph.html),
  [cuGraph](https://github.com/rapidsai/cugraph/blob/main/python/cugraph/cugraph/structure/graph_classes.py),
  [GBBS](https://github.com/ParAlg/gbbs/blob/master/README.md)).
- Every parallel or GPU system uses the dense index and translates at
  the boundary; cuGraph renumbers by default and offers the reverse
  mapping ([loader
  documentation](https://github.com/rapidsai/cugraph/blob/main/python/cugraph/cugraph/structure/graph_classes.py)).
- The typed-language API that fixed an integer identity now refuses type
  parameters and leaves the key-to-ID map to its users ([gonum
  #1854](https://github.com/gonum/gonum/issues/1854)); the one that took
  user objects pays in rules about equality and hashing instead
  ([Guava](https://github.com/google/guava/wiki/GraphsExplained#graph-elements-nodes-and-edges)).
- Edge identity is what splits the type hierarchies: three sibling types
  in
  [Guava](https://github.com/google/guava/wiki/GraphsExplained#graph-types),
  `Edge` against `Line` in
  [gonum](https://github.com/gonum/gonum/blob/master/graph/multigraph.go),
  and placeholder edge-ID methods retrofitted in
  [SNAP](https://github.com/snap-stanford/snap/blob/master/Release.txt).
  Guava documents the price: one implementation per type for anything
  that returns a graph ([Graph types for
  algorithms](https://github.com/google/guava/wiki/GraphsExplained#graph-types-for-algorithms)).
- Read-only use and mutation are kept apart in different ways:
  `Mutable*` and `Immutable*` types
  ([Guava](https://github.com/google/guava/wiki/GraphsExplained#mutable-and-immutable-graphs)),
  role interfaces
  ([gonum](https://github.com/gonum/gonum/blob/master/graph/graph.go)),
  a separate frozen type
  ([LEDA](https://leda.uni-trier.de/leda/manual/static_graph.html)), API
  tiers that do or do not touch the graph
  ([LAGraph](https://lagraph.readthedocs.io/en/latest/algorithms.html)),
  load-once construction
  ([cuGraph](https://github.com/rapidsai/cugraph/blob/main/python/cugraph/cugraph/structure/graph_classes.py)).
- Both typed-language APIs let an algorithm ask for the least capability
  it needs, a successor function in
  [Guava](https://github.com/google/guava/wiki/GraphsExplained#graph-types-for-algorithms)
  and `traverse.Graph` in
  [gonum](https://github.com/gonum/gonum/tree/master/graph/traverse),
  which admits graphs that are never materialised.
- Every system built for scale runs on a static, compressed
  representation that is filled before the algorithms start ([GraphBLAS
  formats](https://github.com/DrTimothyAldenDavis/GraphBLAS/blob/stable/Doc/UserGuide/GrB_objects_formats.tex),
  [cuGraph](https://github.com/rapidsai/cugraph/blob/main/python/cugraph/cugraph/structure/graph_classes.py),
  [GBBS](https://github.com/ParAlg/gbbs/blob/master/README.md)).
- The parallel and GPU catalogues are one recurring set of analytics
  kernels: BFS, single-source shortest paths, components, PageRank,
  betweenness, triangle counting, cores, Louvain or Leiden
  ([LAGraph](https://lagraph.readthedocs.io/en/latest/algorithms.html),
  [cuGraph](https://docs.nvidia.com/cugraph/latest/graph_support/algorithms/),
  [GBBS](https://github.com/ParAlg/gbbs/blob/master/README.md)).
  Minimum-cost flow, general matching, planarity and isomorphism are
  absent from cuGraph and GBBS and at most experimental in LAGraph,
  while the sequential
  [LEDA](https://leda.uni-trier.de/leda/manual/index.html) covers all
  four.
- Sustaining acceleration is hard on the evidence here: `nx-cugraph` was
  retired with no successor ([notice RSN
  66](https://docs.nvidia.com/datascience/notices/rsn0066/)), the
  GraphBLAS GPU backend is still a draft
  ([README](https://github.com/DrTimothyAldenDavis/GraphBLAS/blob/stable/README.md)),
  Ligra's last release is from 2016
  ([release](https://github.com/jshun/ligra/releases/tag/v.1.5)), and
  cuGraph keeps several algorithms on a single GPU
  ([algorithms](https://docs.nvidia.com/cugraph/latest/graph_support/algorithms/)).
- Kernels and algorithms are separate layers wherever performance is the
  goal: GraphBLAS under LAGraph
  ([introduction](https://github.com/GraphBLAS/LAGraph/blob/stable/rtdocs/introduction.rst)),
  Ligra under GBBS ([GBBS
  README](https://github.com/ParAlg/gbbs/blob/master/README.md)),
  `libcugraph` under `pylibcugraph` under `cugraph`
  ([README](https://github.com/rapidsai/cugraph/blob/main/README.md)).
- Mixed graphs are refused by both typed-language APIs
  ([Guava](https://github.com/google/guava/wiki/GraphsExplained#capabilities),
  [gonum #1997](https://github.com/gonum/gonum/issues/1997)), and no
  system in this group offers them.
- Hypergraphs are first-class nowhere in this group. The exceptions are
  Hygra inside
  [Ligra](https://github.com/jshun/ligra/tree/master/apps/hyper), whose
  two-sided incidence arrays separate incoming from outgoing membership,
  and an experimental incidence-matrix utility in
  [LAGraph](https://github.com/GraphBLAS/LAGraph/tree/stable/experimental/utility);
  Guava leaves them to be modelled with its three types
  ([Capabilities](https://github.com/google/guava/wiki/GraphsExplained#capabilities)).
- A broken precondition is signalled in four ways: exceptions
  ([Guava](https://github.com/google/guava/wiki/GraphsExplained#accessor-methods),
  [cuGraph](https://docs.nvidia.com/cugraph/latest/graph_support/cugraph_cpp_support/)),
  panics with booleans for data-dependent outcomes
  ([gonum](https://github.com/gonum/gonum/issues/717)), error codes
  ([LAGraph](https://lagraph.readthedocs.io/en/latest/algorithms.html)),
  and a boolean result paired with a checker
  ([LEDA](https://leda.uni-trier.de/leda/manual/shortest_path.html)).
- Weights range from `float64` only
  ([gonum](https://github.com/gonum/gonum/blob/master/graph/path/weight.go)),
  through a template number type with stated exactness limits
  ([LEDA](https://leda.uni-trier.de/leda/manual/shortest_path.html)), to
  any type under a chosen semiring ([LAGraph
  introduction](https://github.com/GraphBLAS/LAGraph/blob/stable/rtdocs/introduction.rst));
  Guava stores edge values and has no algorithm that reads them
  ([Graphs](https://guava.dev/releases/snapshot-jre/api/docs/com/google/common/graph/Graphs.html)).
- Definitions left open at first release return as breaking changes, and
  freezing takes years: Guava's transitive-closure self-loops and its
  decade under `@Beta`
  ([#2778](https://github.com/google/guava/issues/2778),
  [33.6.0](https://github.com/google/guava/releases/tag/v33.6.0)), gonum
  still at v0.x
  ([release](https://github.com/gonum/gonum/releases/tag/v0.18.0)),
  LAGraph's experimental tier with no stability promise ([Experimental
  Algorithms](https://github.com/GraphBLAS/LAGraph/blob/stable/rtdocs/experimental.rst)).

### Cross-cutting observations: catalogues and specialists

Group A is the breadth benchmarks, read as documented catalogues only,
with nothing about internals. Group B is the specialist tools that
general-purpose libraries wrap instead of reimplementing. Both were
checked on 2026-12-24. Labels F01 to F28 and depth levels are this
survey's.

- Scale of "comprehensive": Maple lists 267 command entries in its main
  package and 164 more in three sub-packages
  ([overview](https://www.maplesoft.com/support/help/Maple/view.aspx?path=GraphTheory));
  the survey's Wolfram profile held roughly 280 names drawn from
  17 guide pages
  ([guide](https://reference.wolfram.com/language/guide/GraphsAndNetworks.html));
  MATLAB stops at about 55 functions
  ([list](https://www.mathworks.com/help/matlab/graph-and-network-algorithms.html));
  Neo4j GDS has 58 production-tier entries
  ([reference](https://neo4j.com/docs/graph-data-science/current/operations-reference/algorithm-references/)).
  In the two symbolic systems most of the count is predicates, invariants,
  operators and generators, not heavy algorithms.
- No Group A catalogue has hypergraphs: Wolfram has no hypergraph
  symbol, and Maple, MATLAB and GDS list none. Hypergraphs appear only
  in specialists, by reduction (nauty's incidence-graph recipe,
  [guide](https://users.cecs.anu.edu.au/~bdm/nauty/nug29.pdf)) or for
  partitioning (Scotch, hMETIS, Mt-KaHyPar:
  [Scotch](https://gitlab.inria.fr/scotch/scotch/-/blob/master/README.md),
  [METIS
  overview](http://papers.karypis.org/glaros/software/metis/overview.html),
  [Mt-KaHyPar](https://github.com/kahypar/mt-kahypar)).
- Families the F taxonomy lacks and at least two catalogues list: graph
  polynomials (Wolfram, Maple); generators and named-graph collections
  as catalogue sections (Wolfram, Maple, nauty's gtools); proximity
  graphs of point sets (Maple GeometricGraphs, Wolfram
  NearestNeighborGraph); generation of graphs up to isomorphism (Maple
  NonIsomorphicGraphs, nauty geng); topological indices (Wolfram
  GraphData, Maple WienerIndex).
- Families listed by one catalogue only, still outside the taxonomy:
  clique relaxations (Wolfram k-clan, k-club, k-plex), circular
  colouring (Maple), node embeddings, influence maximisation and graph
  sampling (GDS).
- F18 (decompositions and width) and F24 (dynamic) are empty in all four
  Group A catalogues; treewidth and rank-width exist only as specialists
  that SageMath wraps ([tree
  decomposition](https://doc.sagemath.org/html/en/reference/graphs/sage/graphs/graph_decompositions/tree_decomposition.html),
  [rank-width](https://doc.sagemath.org/html/en/reference/graphs/sage/graphs/graph_decompositions/rankwidth.html)).
- Where general systems decline to write their own: canonical labelling
  and automorphism groups (Maple calls nauty, igraph and Sage embed
  bliss), exact maximum clique (Cliquer), planarity with obstruction
  isolation (Boyer's suite), exact travelling salesman (Concorde in
  Maple), treewidth and rank-width (tdlib, RW), multilevel partitioning
  (METIS family, KaHIP, Scotch), map-equation clustering (Infomap),
  subgraph isomorphism (LAD in igraph).
- Yet the same systems keep a plain version beside the wrapped one:
  Maple's IsIsomorphic is its own backtracking search while
  CanonicalGraph calls nauty, and TravelingSalesman keeps a legacy
  solver beside Concorde
  ([IsIsomorphic](https://www.maplesoft.com/support/help/Maple/view.aspx?path=GraphTheory/IsIsomorphic),
  [TravelingSalesman](https://www.maplesoft.com/support/help/Maple/view.aspx?path=GraphTheory/TravelingSalesman)).
- Licenses split the specialists in two. Permissive: nauty and Traces
  (Apache-2.0 since 2.6), METIS (Apache-2.0), KaHIP and Mt-KaHyPar
  (MIT), the planarity suite (BSD-3-Clause). Restrictive: Cliquer, tdlib
  and Infomap (GPL), bliss (LGPL-3.0), Scotch (CeCILL-C), saucy
  (non-commercial, on request), Concorde (academic only), ParMETIS and
  hMETIS (research and education). All are C or C++; none is managed
  code.
- Several reference implementations are frozen: Concorde's source dates
  from 2003, Cliquer from 2010, saucy from 2012, bliss from 2021,
  METIS's last tag from 2022. nauty, KaHIP, Scotch, Infomap and the
  planarity suite all released in 2026.
- Canonical-labelling engines all take a vertex-coloured simple graph;
  edge colours, hypergraphs and designs are reached by reduction, and
  Traces excludes digraphs and loops
  ([guide](https://users.cecs.anu.edu.au/~bdm/nauty/nug29.pdf), [bliss
  definitions](https://users.aalto.fi/~tjunttil/bliss/definitions.html)).
- One entry point per problem with a method selector is the common API
  shape: Wolfram's Method option
  ([FindShortestPath](https://reference.wolfram.com/language/ref/FindShortestPath.html),
  [FindSpanningTree](https://reference.wolfram.com/language/ref/FindSpanningTree.html)),
  MATLAB's 'auto' rule that picks breadth-first, Dijkstra or
  Bellman-Ford from the weights
  ([shortestpath](https://www.mathworks.com/help/matlab/ref/graph.shortestpath.html)),
  Maple's seven chromatic-number methods
  ([ChromaticNumber](https://www.maplesoft.com/support/help/Maple/view.aspx?path=GraphTheory/ChromaticNumber)).
- Each function states its position on awkward inputs: Wolfram's flows
  ignore self-loops and merge parallel edges, FindGraphPartition treats
  input as undirected and simple, MATLAB refuses negative weights on
  undirected graphs and limits two max-flow algorithms to digraphs
  without antiparallel edge pairs ([Wolfram
  flow](https://reference.wolfram.com/language/ref/FindMaximumFlow.html),
  [partition](https://reference.wolfram.com/language/ref/FindGraphPartition.html),
  [MATLAB
  paths](https://www.mathworks.com/help/matlab/ref/graph.shortestpath.html),
  [MATLAB
  flow](https://www.mathworks.com/help/matlab/ref/graph.maxflow.html)).
- Hard problems are routed to general solvers: SAT encodings in Maple,
  Boolean and optimisation frameworks listed as graph programming routes
  in Wolfram, integer programming in KaHIP
  ([Maple](https://www.maplesoft.com/support/help/Maple/view.aspx?path=GraphTheory/MaximumClique),
  [Wolfram](https://reference.wolfram.com/language/guide/GraphProgramming.html),
  [KaHIP](https://github.com/KaHIP/KaHIP/blob/master/README.md)).
- Industry demand as GDS's production tier records it: path finding in
  many variants, centrality, community detection, similarity and link
  prediction, embeddings, with spanning and Steiner trees and flows also
  promoted; nothing for matching, isomorphism, planarity, Eulerian or
  Hamiltonian structures. Its API adds memory estimation, four result
  modes and declared input traits per algorithm
  ([reference](https://neo4j.com/docs/graph-data-science/current/operations-reference/algorithm-references/),
  [syntax](https://github.com/neo4j/graph-data-science/blob/master/doc/modules/ROOT/pages/algorithms/syntax.adoc)).
- Partitioning is a dozen problems, not one: edge-cut or communication
  volume, multi-constraint balance, target weights, contiguity (METIS);
  node separators, node ordering, edge partitioning, process mapping,
  connected blocks (KaHIP); mapping onto a target architecture and block
  orderings (Scotch); cut-net, connectivity and sum-of-external-degrees
  for hypergraphs (Mt-KaHyPar).

## The field itself

Libraries show what has been implemented, not what the field contains.
The two taxonomies below were derived from the tables of contents of
textbooks, monographs and handbooks and from the section structure of
surveys, without looking at any library. They are the yardstick against
which the synthesis compares the inventories, and they test the family
labels: each ends with the areas the labels miss or blur.

Publisher pages for several books refused automated access, so some
chapter lists come from bibliographic records, and many classical bounds
rest on encyclopaedia pages. Both are marked where they occur, and each
taxonomy ends with the sources that could not be opened.

### Field taxonomy: algorithmic graph theory

Date checked: 2026-12-24. Derived from tables of contents and survey
structure, not from software. Hypergraphs are out of scope here. A bold
key (for example **KV**) names a row of the sources table, which holds
the link for every chapter title cited under that key. `[secondary]`
marks a claim that rests on Wikipedia only; `[unverified]` marks one not
found on a page opened today. Where a Crossref record or a book site
carries no chapter numbers (Golumbic, Cygan, Hell–Nešetřil,
Williamson–Shmoys, Klein–Mozes), a chapter number here is the chapter's
position in page order.

#### Sources consulted

| Source | Kind | What was read today | Link |
|---|---|---|---|
| **Erickson** Erickson, "Algorithms" (open access) | algorithms text | chapter list and extra notes list | [page](https://jeffe.cs.illinois.edu/teaching/algorithms/) |
| **CLRS** Cormen et al., "Introduction to Algorithms" | algorithms text | 2nd ed. parts and chapters (publisher site); 4th ed. statement of new chapters only | [2e contents](https://highered.mheducation.com/sites/0070131511/information_center_view0/table_of_contents.html), [4e blurb](https://www.penguinrandomhouse.com/books/704214/introduction-to-algorithms-fourth-edition-by-thomas-h-cormen-charles-e-leiserson-ronald-l-rivest-and-clifford-stein/) |
| **KT** Kleinberg and Tardos, "Algorithm Design" | algorithms text | chapter and section list on the official slides page | [page](https://www.cs.princeton.edu/~wayne/kleinberg-tardos/) |
| **SW** Sedgewick and Wayne, "Algorithms" 4th ed. | algorithms text | chapter 4 index; sections 4.1 to 4.4 and 6.4 with their stated bounds | [ch. 4](https://algs4.cs.princeton.edu/40graphs/), [4.1](https://algs4.cs.princeton.edu/41graph/), [4.2](https://algs4.cs.princeton.edu/42digraph/), [4.3](https://algs4.cs.princeton.edu/43mst/), [4.4](https://algs4.cs.princeton.edu/44sp/), [6.4](https://algs4.cs.princeton.edu/64maxflow/) |
| **Even** Even, "Graph Algorithms" 2nd ed. (2011) | algorithms text | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9781139015165&rows=200&select=title,type,page) |
| **Tarjan** Tarjan, "Data Structures and Network Algorithms" (1983) | monograph | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9781611970265&rows=200&select=title,type,page) |
| **LEDA** Mehlhorn and Näher, LEDA book (1999) | algorithms text | chapter titles on the authors' page | [page](https://people.mpi-inf.mpg.de/~mehlhorn/LEDAbook.html) |
| **MS** Mehlhorn and Sanders, "Algorithms and Data Structures: The Basic Toolbox" (2008) | algorithms text | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9783540779773&rows=200&select=title,type,page) |
| **Valiente** Valiente, "Algorithms on Trees and Graphs" 2nd ed. (2021) | algorithms text | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9783030818845&rows=200&select=title,type,page) |
| **Jungnickel** Jungnickel, "Graphs, Networks and Algorithms" 4th ed. (2013) | algorithms text | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9783642322778&rows=200&select=title,type,page) |
| **Repo** Skiena, Stony Brook Algorithm Repository | problem catalogue | all category and problem names | [page](https://www.algorist.com/algorist.html) |
| **Schrijver** Schrijver, "Combinatorial Optimization: Polyhedra and Efficiency" (2003) | monograph | parts I to VIII and chapters 1 to 83 from the author's contents file | [contents PDF](https://homepages.cwi.nl/~lex/files/book.pdf) |
| **KV** Korte and Vygen, "Combinatorial Optimization" 6th ed. (2018) | text | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9783662560396&rows=200&select=title,type,page) |
| **AMO** Ahuja, Magnanti, Orlin, "Network Flows" (1993) | text | chapters 1 to 19 and appendices on the publisher page | [Pearson](https://www.pearson.com/en-us/subject-catalog/p/nonlinear-systems/P200000003456) |
| **CCPS** Cook, Cunningham, Pulleyblank, Schrijver, "Combinatorial Optimization" (1997) | text | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9780471558941&rows=200&select=title,type,page) |
| **LP** Lovász and Plummer, "Matching Theory" (1986; AMS 2009) | monograph | chapter titles (Crossref, both editions) | [Crossref 1986](https://api.crossref.org/works?filter=isbn:9780444879165&rows=200&select=title,type,page), [Crossref 2009](https://api.crossref.org/works?filter=isbn:9780821847596&rows=200&select=title,type,page) |
| **LRS** Lau, Ravi, Singh, "Iterative Methods in Combinatorial Optimization" (2011) | monograph | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9780511977152&rows=200&select=title,type,page) |
| **Burkard** Burkard, Dell'Amico, Martello, "Assignment Problems" (2012) | monograph | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9781611972238&rows=200&select=title,type,page) |
| **Manlove** Manlove, "Algorithmics of Matching Under Preferences" (2012) | monograph | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9789814425247&rows=200&select=title,type,page) |
| **NI** Nagamochi and Ibaraki, "Algorithmic Aspects of Graph Connectivity" (2008) | monograph | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9780511721649&rows=200&select=title,type,page) |
| **ArcRouting** Corberán and Laporte (eds.), "Arc Routing" (2015) | edited volume | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9781611973662&rows=200&select=title,type,page) |
| **Diestel** Diestel, "Graph Theory" 6th ed. (2025) | graph theory text | all chapter and section titles from the author's contents file | [contents PDF](https://diestel-graph-theory.com/Contents.pdf) |
| **BM** Bondy and Murty, "Graph Theory" GTM 244 (2008) | graph theory text | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9781846289705&rows=200&select=title,type,page) |
| **Bollobás** Bollobás, "Modern Graph Theory" (1998) | graph theory text | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9780387984889&rows=200&select=title,type,page) |
| **BJG** Bang-Jensen and Gutin, "Digraphs" 2nd ed. (2009) | monograph | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9781848009981&rows=200&select=title,type,page) |
| **BJG-C** Bang-Jensen and Gutin (eds.), "Classes of Directed Graphs" (2018) | edited volume | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9783319718392&rows=200&select=title,type,page) |
| **Golumbic** Golumbic, "Algorithmic Graph Theory and Perfect Graphs" 2nd ed. (2004) | monograph | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9780444515308&rows=200&select=title,type,page) |
| **BLS** Brandstädt, Le, Spinrad, "Graph Classes: A Survey" (1999) | monograph | chapter and appendix titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9780898719796&rows=200&select=title,type,page) |
| **Spinrad** Spinrad, "Efficient Graph Representations" (2003) | monograph | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9780821828151&rows=200&select=title,type,page) |
| **ISGCI** Information System on Graph Classes and their Inclusions | database | front page (1695 classes, 30 problems, 35 parameters, updated 2026-10-22) and the Recognition problem page | [front page](https://www.graphclasses.org/), [Recognition](https://www.graphclasses.org/classes/problem_Recognition.html) |
| **TopicsAGT** Beineke, Golumbic, Wilson (eds.), "Topics in Algorithmic Graph Theory" (2021) | edited volume | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9781108592376&rows=200&select=title,type,page) |
| **HGT** Gross, Yellen, Zhang (eds.), "Handbook of Graph Theory" 2nd ed. | handbook | all chapter and section titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9781439880180&rows=200&select=title,type,page) |
| **HGTCOA** Thulasiraman et al. (eds.), "Handbook of Graph Theory, Combinatorial Optimization, and Algorithms" (2016) | handbook | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9780429150234&rows=200&select=title,type,page) |
| **HGD** Tamassia (ed.), "Handbook of Graph Drawing and Visualization" (2013) | handbook | chapters 1 to 26 on the editor's page | [page](https://cs.brown.edu/people/rtamassi/gdhandbook/) |
| **KW** Kaufmann and Wagner (eds.), "Drawing Graphs" LNCS 2025 (2001) | edited volume | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9783540420620&rows=200&select=title,type,page) |
| **Cygan** Cygan et al., "Parameterized Algorithms" (2015) | text | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9783319212753&rows=200&select=title,type,page) |
| **Kernel** Fomin, Lokshtanov, Saurabh, Zehavi, "Kernelization" (2018) | text | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9781107415157&rows=200&select=title,type,page) |
| **FK** Fomin and Kratsch, "Exact Exponential Algorithms" (2010) | text | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9783642165337&rows=200&select=title,type,page) |
| **WS** Williamson and Shmoys, "The Design of Approximation Algorithms" (2011) | text | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9780511921735&rows=200&select=title,type,page) |
| **Vazirani** Vazirani, "Approximation Algorithms" (2001) | text | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9783662045657&rows=200&select=title,type,page) |
| **CK** Crescenzi and Kann, "A compendium of NP optimization problems" (last updated 2000) | problem catalogue | category structure; problem names of all ten Graph Theory and Network Design sub-lists | [index](https://www.csc.kth.se/tcs/compendium/), [GT1](https://www.csc.kth.se/~viggo/wwwcompendium/node9.html), [GT2](https://www.csc.kth.se/~viggo/wwwcompendium/node32.html), [GT3](https://www.csc.kth.se/~viggo/wwwcompendium/node52.html), [GT4](https://www.csc.kth.se/~viggo/wwwcompendium/node57.html), [GT5](https://www.csc.kth.se/~viggo/wwwcompendium/node62.html), [ND1](https://www.csc.kth.se/~viggo/wwwcompendium/node70.html), [ND2](https://www.csc.kth.se/~viggo/wwwcompendium/node84.html), [ND3](https://www.csc.kth.se/~viggo/wwwcompendium/node103.html), [ND4](https://www.csc.kth.se/~viggo/wwwcompendium/node119.html) |
| **KM** Klein and Mozes, "Optimization Algorithms for Planar Graphs" (draft) | monograph | chapter list on the book site | [page](https://planarity.org/) |
| **NC** Nishizeki and Chiba, "Planar Graphs: Theory and Algorithms" (1988) | monograph | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9780444702128&rows=200&select=title,type,page) |
| **Newman** Newman, "Networks" 2nd ed. (2018) | network science text | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9780198805090&rows=200&select=title,type,page) |
| **BE** Brandes and Erlebach (eds.), "Network Analysis: Methodological Foundations" (2005) | edited volume | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9783540249795&rows=200&select=title,type,page) |
| **AW** Aggarwal and Wang (eds.), "Managing and Mining Graph Data" (2010) | edited volume | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9781441960443&rows=200&select=title,type,page) |
| **KG** Kepner and Gilbert (eds.), "Graph Algorithms in the Language of Linear Algebra" (2011) | edited volume | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9780898719901&rows=200&select=title,type,page) |
| **FKar** Frieze and Karoński, "Introduction to Random Graphs" (2015) | text | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9781316339831&rows=200&select=title,type,page) |
| **HN** Hell and Nešetřil, "Graphs and Homomorphisms" (2004) | monograph | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9780198528173&rows=200&select=title,type,page) |
| **Lewis** Lewis, "Guide to Graph Colouring" 2nd ed. (2021) | text | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9783030810535&rows=200&select=title,type,page) |
| **HHH** Haynes, Hedetniemi, Henning, "Domination in Graphs: Core Concepts" (2023) | monograph | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9783031094958&rows=200&select=title,type,page) |
| **Riesen** Riesen, "Structural Pattern Recognition with Graph Edit Distance" (2015) | monograph | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9783319272511&rows=200&select=title,type,page) |
| **Jerrum** Jerrum, "Counting, Sampling and Integrating" (2003) | lecture notes | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9783764369460&rows=200&select=title,type,page) |
| **Peleg** Peleg, "Distributed Computing: A Locality-Sensitive Approach" (2000) | monograph | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9780898719772&rows=200&select=title,type,page) |
| **Goldreich** Goldreich, "Introduction to Property Testing" (2017) | text | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9781108135252&rows=200&select=title,type,page) |
| **MSS** Meyer, Sanders, Sibeyn (eds.), "Algorithms for Memory Hierarchies" LNCS 2625 (2003) | edited volume | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9783540008835&rows=200&select=title,type,page) |
| **NS** Narasimhan and Smid, "Geometric Spanner Networks" (2007) | monograph | chapter titles (Crossref) | [Crossref](https://api.crossref.org/works?filter=isbn:9780511546884&rows=200&select=title,type,page) |
| **HIK** Hammack, Imrich, Klavžar, "Handbook of Product Graphs" 2nd ed. | handbook | the subset of chapter titles Crossref holds | [Crossref](https://api.crossref.org/works?filter=isbn:9781439813041&rows=200&select=title,type,page) |
| **S-dyn** Hanauer, Henzinger, Schulz, "Recent Advances in Fully Dynamic Graph Algorithms" (2021) | survey | sections 1 to 3.10 and the bounds they state (first 100k characters) | [ar5iv](https://ar5iv.labs.arxiv.org/html/2102.11169) |
| **S-route** Bast et al., "Route Planning in Transportation Networks" (2015) | survey | sections 1 to 4.1 and named techniques (first 100k characters) | [ar5iv](https://ar5iv.labs.arxiv.org/html/1504.05140) |
| **S-sp** Madkour et al., "A Survey of Shortest-Path Algorithms" (2017) | survey | abstract | [arXiv](https://arxiv.org/abs/1705.02044) |
| **S-comm** Fortunato, "Community detection in graphs" (2009) | survey | all section titles | [ar5iv](https://ar5iv.labs.arxiv.org/html/0906.0612) |
| **S-part** Buluç et al., "Recent Advances in Graph Partitioning" (2013) | survey | section titles 1 to 10 and the hardness statement | [ar5iv](https://ar5iv.labs.arxiv.org/html/1311.3144) |
| **S-md** Habib and Paul, "A survey on algorithmic aspects of modular decomposition" (2009) | survey | abstract | [arXiv](https://arxiv.org/abs/0912.1457) |
| **S-gi** McKay and Piperno, "Practical graph isomorphism, II" (2013) | survey | abstract | [arXiv](https://arxiv.org/abs/1301.1493) |
| **S-temp** Michail, "An Introduction to Temporal Graphs: An Algorithmic Perspective" (2015) | survey | sections 1 to 8 and stated complexity results | [ar5iv](https://ar5iv.labs.arxiv.org/html/1503.00278) |
| **S-count** Ribeiro et al., "A Survey on Subgraph Counting" (2019) | survey | abstract | [arXiv](https://arxiv.org/abs/1910.13011) |
| **S-gen** Penschuck et al., "Recent Advances in Scalable Network Generation" (2020) | survey | section titles 1 to 6.4 | [ar5iv](https://ar5iv.labs.arxiv.org/html/2003.00736) |
| **S-span** Ahmed et al., "Graph Spanners: A Tutorial Review" (2019) | survey | all section titles and the main stated bounds | [ar5iv](https://ar5iv.labs.arxiv.org/html/1909.03152) |
| **S-compress** Besta and Hoefler, "Survey and Taxonomy of Lossless Graph Compression and Space-Efficient Graph Representations" (2018) | survey | abstract | [arXiv](https://arxiv.org/abs/1806.01799) |
| **S-par** Dhulipala, Blelloch, Shun, "Theoretically Efficient Parallel Graph Algorithms Can Be Fast and Scalable" (2018) | paper | abstract | [arXiv](https://arxiv.org/abs/1805.05208) |
| **S-enum** Wasa, "Enumeration of Enumeration Algorithms" (2016) | catalogue | abstract | [arXiv](https://arxiv.org/abs/1605.05102) |
| **S-dense** Lanciano et al., "A Survey on the Densest Subgraph Problem and Its Variants" (2023) | survey | abstract | [arXiv](https://arxiv.org/abs/2303.14467) |
| **S-multi** Kivelä et al., "Multilayer Networks" (2013) | survey | abstract | [arXiv](https://arxiv.org/abs/1309.7233) |
| **S-kernel** Kriege, Johansson, Morris, "A Survey on Graph Kernels" (2019) | survey | abstract | [arXiv](https://arxiv.org/abs/1903.11835) |
| **S-link** Lü and Zhou, "Link Prediction in Complex Networks: A Survey" (2010) | survey | abstract | [arXiv](https://arxiv.org/abs/1010.0725) |
| arXiv abstracts of individual results | papers | abstracts only; each is linked where it is cited | linked in place |
| Wikipedia overview pages | secondary | algorithm tables and complexity statements; every use is marked `[secondary]` and linked in place | linked in place |

#### Taxonomy

##### 1. Graph representations and supporting data structures
- Scope: how a graph is stored and accessed, and the auxiliary
  structures the classical algorithms depend on.
- Canonical problems: adjacency lists against adjacency matrix; memory
  cost; disjoint sets; heaps; linking and cutting trees; sparse-matrix
  storage.
- Landmark algorithms: adjacency lists as the main representation, the
  matrix as the alternative ([SW
  4.1](https://algs4.cs.princeton.edu/41graph/)); disjoint sets giving
  online biconnectivity in O(m α(m,n)) total (Westbrook and Tarjan, 1992)
  ([Wikipedia](https://en.wikipedia.org/wiki/Biconnected_component))
  `[secondary]`.
- Complexity status of the main problems: polynomial; infrastructure,
  not a problem class.
- Sources that give it a chapter or a part: **Tarjan** ch. 2 to 5;
  **MS** "Graph Representation"; **LEDA** ch. 6; **HGT** "Computer
  Representations of Graphs"; **Repo** "Graph Data Structures"; **KG**
  ch. 13; **S-part** 9.1; **KM** appendix (splay and link-cut trees).
- Survey labels: no label (this survey records storage in the inventory
  template, not as a family).
##### 2. Succinct, compressed and implicit representations
- Scope: storing a graph near the information-theoretic minimum, or by
  labels or a geometric model, while still answering adjacency queries.
- Canonical problems: lossless compression of large graphs; implicit
  (adjacency-labelling) representation; intersection and containment
  models; elimination schemes.
- Landmark algorithms: a three-axis taxonomy of lossless schemes by
  application domain, technique and feature (Besta and Hoefler, 2018)
  ([arXiv](https://arxiv.org/abs/1806.01799)); no single landmark bound
  was read today.
- Complexity status of the main problems: not a complexity question in
  the usual sense; representation questions are posed per graph class
  (**Spinrad** chapter titles).
- Sources that give it a chapter or a part: **Spinrad** (whole
  monograph: "Implicit representation", "Intersection and containment
  representations", "Elimination schemes"); **S-compress**; **Peleg**
  ch. 14 and 19.
- Survey labels: no label.
##### 3. Traversal and search
- Scope: systematic exploration of a graph and the orders it yields.
- Canonical problems: BFS; DFS; preorder, postorder and reverse
  postorder; cycle detection; bipartiteness; lexicographic BFS; maximum
  adjacency ordering.
- Landmark algorithms: DFS marks everything connected to a source in
  time proportional to the sum of the degrees, BFS finds fewest-edge
  paths in time proportional to V+E ([SW
  4.1](https://algs4.cs.princeton.edu/41graph/)); LexBFS as the engine
  of linear-time modular decomposition (Corneil, Habib, Paul, Tedder, 2007)
  ([arXiv](https://arxiv.org/abs/0710.3901)).
- Complexity status of the main problems: linear time.
- Sources that give it a chapter or a part: **Erickson** ch. 5 and 6;
  **CLRS** ch. 22; **KT** 3.2 to 3.4; **SW** 4.1 and 4.2; **Even**
  "Depth-First Search"; **BM** "Tree-Search Algorithms"; **MS** "Graph
  Traversal"; **Valiente** "Graph Traversal"; **HGT** "Searching";
  **HGTCOA** "Depth-First Search and Applications"; **BLS** ch. 5;
  **NI** "Maximum Adjacency Ordering and Forest Decompositions".
- Survey labels: F01.
##### 4. Connectivity structure of undirected graphs
- Scope: components and the low orders of vertex and edge connectivity.
- Canonical problems: connected components; bridges; articulation
  points; biconnected and 2-edge-connected components; block-cut tree;
  triconnected components; chain and ear decompositions.
- Landmark algorithms: biconnected components by DFS with lowpoints,
  linear (Hopcroft and Tarjan, 1973), and a linear 2-connectivity test
  by chain decomposition (Schmidt, 2013)
  ([Wikipedia](https://en.wikipedia.org/wiki/Biconnected_component))
  `[secondary]`; cycle, bipartite, bridge and biconnectivity tests in
  time proportional to V+E ([SW
  4.1](https://algs4.cs.princeton.edu/41graph/)).
- Complexity status of the main problems: linear time.
- Sources that give it a chapter or a part: **Diestel** ch. 3; **BM**
  "Connected Graphs", "Nonseparable Graphs", "Connectivity";
  **Jungnickel** "Connectivity and Depth First Search"; **Repo**
  "Connected Components", "Edge and Vertex Connectivity"; **HGT**
  "Connectivity"; **HGTCOA** "Connectivity", "Connectivity Algorithms";
  **BE** "Connectivity".
- Survey labels: F03 (triconnected components and ears sit in F18).
##### 5. Digraph structure: strong components, reachability, closure, dominators
- Scope: the reachability structure of directed graphs.
- Canonical problems: strong components; reachability; transitive
  closure; transitive reduction; dominator tree; 2-satisfiability;
  reachability indexing.
- Landmark algorithms: strong components in linear time by Tarjan
  (1972), Kosaraju and Sharir (1978, 1981) and the path-based method
  (Dijkstra, 1976)
  ([Wikipedia](https://en.wikipedia.org/wiki/Strongly_connected_component))
  `[secondary]`; transitive closure by one DFS per vertex in time V(V+E)
  and space V² ([SW 4.2](https://algs4.cs.princeton.edu/42digraph/));
  dominators in almost linear time (Lengauer and Tarjan, 1979)
  ([Wikipedia](https://en.wikipedia.org/wiki/Dominator_(graph_theory)))
  `[secondary]`.
- Complexity status of the main problems: polynomial; strong components linear.
- Sources that give it a chapter or a part: **KT** 3.5; **SW** 4.2;
  **Erickson** ch. 6; **BJG** "Connectivity of Digraphs"; **HGT** "Basic
  Digraph Models and Properties"; **Repo** "Transitive Closure and
  Reduction"; **AW** "Graph Reachability Queries: A Survey"; **HGTCOA**
  "Program Graphs".
- Survey labels: F03, with transitive reduction in F08.
##### 6. Acyclic digraphs, orderings and precedence
- Scope: algorithms that exploit the absence of directed cycles, and the
  poset view of a DAG.
- Canonical problems: topological ordering; shortest and longest paths
  in a DAG; critical path scheduling; minimum path cover and Dilworth
  decomposition; counting paths.
- Landmark algorithms: topological sort by DFS in time linear in V+E
  ([SW 4.2](https://algs4.cs.princeton.edu/42digraph/)); shortest and
  longest paths in an edge-weighted DAG in time E+V, with critical-path
  scheduling reduced to the longest-path case ([SW
  4.4](https://algs4.cs.princeton.edu/44sp/)).
- Complexity status of the main problems: linear or polynomial; longest
  path is polynomial here although NP-hard in general (it is listed in
  **CK** "Routing Problems").
- Sources that give it a chapter or a part: **KT** 3.6; **SW** 4.2 and
  4.4; **Repo** "Topological Sorting"; **HGT** "Directed Acyclic
  Graphs"; **Schrijver** ch. 14; **BJG-C** "Acyclic Digraphs"; **BLS**
  ch. 6 "Posets"; **Diestel** 2.5.
- Survey labels: F08.
##### 7. Trees and tree algorithms
- Scope: algorithms whose input is a tree or a forest, and dynamic-tree data structures.
- Canonical problems: tree traversal; lowest common ancestor; tree
  isomorphism; centre and diameter; ordered trees; link and cut
  operations.
- Landmark algorithms: constant-time lowest-common-ancestor queries
  after preprocessing (Harel and Tarjan; Bender and Farach-Colton), as
  named in the exercises of [SW
  4.2](https://algs4.cs.princeton.edu/42digraph/); tree isomorphism is
  among the polynomial special cases of graph isomorphism
  ([Wikipedia](https://en.wikipedia.org/wiki/Graph_isomorphism_problem))
  `[secondary]`.
- Complexity status of the main problems: polynomial, mostly linear;
  many problems that are NP-hard in general are polynomial on trees
  (**KT** 10.2).
- Sources that give it a chapter or a part: **Tarjan** ch. 5 "Linking
  and Cutting Trees"; **Valiente** "Tree Traversal", "Tree Isomorphism";
  **Even** "Trees", "Ordered Trees"; **KM** ch. 1; **BM** "Trees";
  **Diestel** 1.5; **HHH** "Domination in Trees".
- Survey labels: F09.
##### 8. Minimum spanning trees
- Scope: a minimum-weight spanning tree or forest of a weighted undirected graph.
- Canonical problems: minimum spanning tree; single-link clustering;
  updating the tree after an edge is added or deleted; uniformly random
  spanning trees.
- Landmark algorithms: Borůvka (1926), Prim/Jarník and Kruskal at O(m
  log n); randomised linear time (Karger, Klein, Tarjan, 1995); O(m
  α(m,n)) (Chazelle, 2000); a provably optimal comparison algorithm of
  unknown running time (Pettie and Ramachandran, 2002)
  ([Wikipedia](https://en.wikipedia.org/wiki/Minimum_spanning_tree))
  `[secondary]`; eager Prim at E log V and Kruskal at E log E ([SW
  4.3](https://algs4.cs.princeton.edu/43mst/)).
- Complexity status of the main problems: polynomial; the exact
  deterministic comparison complexity is open `[secondary]`.
- Sources that give it a chapter or a part: **CLRS** ch. 23;
  **Erickson** ch. 7; **KT** ch. 4; **SW** 4.3; **Tarjan** ch. 6; **KV**
  "Spanning Trees and Arborescences"; **Schrijver** ch. 50; **AMO** ch.
  13; **CCPS** "Optimal Trees and Paths"; **Jungnickel** "Spanning
  Trees"; **MS**; **Repo**.
- Survey labels: F04.
##### 8a. Arborescences, branchings and tree packing
- Scope: directed analogues of spanning trees, and packing or covering a
  graph with trees.
- Canonical problems: minimum-cost arborescence and branching; packing
  and covering by spanning trees or arborescences; arboricity;
  degree-bounded, k-spanning and maximum-leaf spanning trees.
- Landmark algorithms: minimum-cost arborescence in O(EV) (Chu and Liu,
  1965; Edmonds, 1967), O(E log V) or O(V²) (Tarjan), O(E + V log V)
  (Gabow, Galil, Spencer, Tarjan, 1986)
  ([Wikipedia](https://en.wikipedia.org/wiki/Edmonds%27_algorithm))
  `[secondary]`.
- Complexity status of the main problems: arborescences and tree packing
  polynomial; the constrained spanning-tree variants are NP optimisation
  problems (**CK** "Spanning Trees").
- Sources that give it a chapter or a part: **KT** 4.9; **KV** "Spanning
  Trees and Arborescences"; **Schrijver** ch. 51 to 53; **Diestel** 2.4;
  **BJG** "Branchings"; **LRS** "Spanning trees", "Arborescence and
  rooted connectivity".
- Survey labels: F04.
##### 9. Single-source shortest paths
- Scope: distances and paths from one vertex under unit, non-negative or
  arbitrary weights.
- Canonical problems: BFS distances; non-negative weights; negative
  weights and negative-cycle detection; integer weights; single-pair
  queries.
- Landmark algorithms: Dijkstra (1959) at O(V²), with Fibonacci heaps
  O(E + V log V) (Fredman and Tarjan, 1984); Bellman–Ford O(VE); O(E)
  for undirected integer weights (Thorup, 1999)
  ([Wikipedia](https://en.wikipedia.org/wiki/Shortest_path_problem))
  `[secondary]`; O(m log^(2/3) n) deterministic for non-negative real
  weights (Duan et al., 2025)
  ([arXiv](https://arxiv.org/abs/2504.17033)); O(m log^8 n log W)
  randomised for negative integer weights (Bernstein, Nanongkai,
  Wulff-Nilsen, 2022) ([arXiv](https://arxiv.org/abs/2203.03456)).
- Complexity status of the main problems: polynomial; the 2025 result
  shows Dijkstra's bound is not optimal on sparse graphs.
- Sources that give it a chapter or a part: **CLRS** ch. 24;
  **Erickson** ch. 8; **KT** 4.4 and 6.7 to 6.9; **SW** 4.4; **Tarjan**
  ch. 7; **AMO** ch. 4 and 5; **Schrijver** ch. 6 to 8; **KV** "Shortest
  Paths"; **Jungnickel**; **MS**; **Even** "Paths in Graphs"; **Repo**
  "Shortest Path".
- Survey labels: F02.
##### 10. All-pairs shortest paths and distance computation
- Scope: the full distance matrix and the quantities derived from it.
- Canonical problems: all-pairs shortest paths; min-plus matrix product;
  eccentricity, radius, diameter; replacement paths.
- Landmark algorithms: Floyd–Warshall O(V³); Johnson with Dijkstra O(EV +
  V² log V); Seidel O(V^ω log V) expected for undirected unit weights;
  Pettie (2004) O(EV + V² log log V)
  ([Wikipedia](https://en.wikipedia.org/wiki/Shortest_path_problem))
  `[secondary]`; n³/2^Ω(√log n) for dense graphs (Williams, 2013)
  ([arXiv](https://arxiv.org/abs/1312.6680)).
- Complexity status of the main problems: polynomial; conditional lower
  bounds drive the dynamic versions (**S-dyn** section 2 "Conditional
  Lower Bounds").
- Sources that give it a chapter or a part: **CLRS** ch. 25;
  **Erickson** ch. 9; **BJG** "Distances"; **HGT** "Distance in Graphs";
  **BLS** ch. 10 "Distance Properties"; **KG** ch. 3.
- Survey labels: F02 (diameter and eccentricity are placed in F16).
##### 11. Route planning, speed-up techniques and constrained paths
- Scope: exact point-to-point queries on very large networks after
  preprocessing, and path problems with side constraints.
- Canonical problems: goal-directed search; hierarchical and
  separator-based preprocessing; batched and one-to-many queries;
  time-dependent and multi-criteria paths; public-transit journeys;
  weight-constrained and forbidden-pair paths; disjoint path pairs.
- Landmark algorithms: the survey groups techniques as basic,
  goal-directed (A*, ALT, Arc Flags), separator-based (Customizable
  Route Planning), hierarchical (Contraction Hierarchies, Reach),
  bounded-hop (Hub Labeling, Transit Node Routing) and combinations
  ([Bast et al.](https://ar5iv.labs.arxiv.org/html/1504.05140)); k
  shortest paths in O(m + n log n + k) when vertices may repeat
  (Eppstein, 1998) and O(kn(m + n log n)) for simple paths (Yen, 1971)
  ([Wikipedia](https://en.wikipedia.org/wiki/K_shortest_path_routing))
  `[secondary]`.
- Complexity status of the main problems: unconstrained queries
  polynomial, the techniques trade preprocessing for query time;
  weight-constrained shortest path is an NP optimisation problem (**CK**
  "Routing Problems").
- Sources that give it a chapter or a part: **S-route** (whole survey);
  **S-sp**; **HGTCOA** two chapters on the constrained shortest path
  problem and one on disjoint paths with QoS constraints; **CK**
  "Shortest Weight-Constrained Path", "Shortest Path with Forbidden
  Pairs".
- Survey labels: F02 ("speed-up techniques" only; time-dependent and
  multi-criteria paths have no label).
##### 12. Distance oracles, labelling schemes, spanners and emulators
- Scope: sparse subgraphs or compact data structures that preserve
  distances exactly or approximately.
- Canonical problems: multiplicative and additive spanners; pairwise
  distance preservers; approximate distance oracles; distance labelling;
  fault-tolerant and dynamic spanners; tree spanners.
- Landmark algorithms: the greedy (2k−1)-spanner with O(n^(1+1/k)) edges
  (Althöfer et al.); the randomised Baswana–Sen construction, linear
  expected time for fixed k; additive 6-spanners of size O(n^(4/3))
  (Baswana et al.) and additive 4-spanners with Õ(n^(7/5)) edges
  (Chechik) ([Ahmed et
  al.](https://ar5iv.labs.arxiv.org/html/1909.03152)).
- Complexity status of the main problems: constructions polynomial; the
  minimum t-spanner problem is NP-complete even for t = 2 (Peleg and
  Schäffer) ([Ahmed et
  al.](https://ar5iv.labs.arxiv.org/html/1909.03152)); size bounds rest
  on the Erdős girth conjecture (survey section 2.4).
- Sources that give it a chapter or a part: **S-span** (whole survey,
  section 11.2 on oracles); **KM** ch. 12 "Distance Oracles"; **Peleg**
  ch. 15 to 19; **NS** (whole monograph, geometric case); **S-route**
  2.5 "Bounded-Hop Techniques"; **CK** "Minimum Edge k-Spanner".
- Survey labels: no label (F02 reaches it only through "speed-up techniques").
##### 13. Maximum flow and minimum s–t cut
- Scope: the largest flow between two terminals of a capacitated network
  and its dual cut.
- Canonical problems: maximum flow; minimum s–t cut; unit-capacity
  networks; flows with demands and lower bounds; applications by
  reduction (bipartite matching, disjoint paths, image segmentation,
  project selection).
- Landmark algorithms: Ford–Fulkerson (1956) O(EU); Edmonds–Karp O(VE²);
  Dinic (1970) O(V²E); push-relabel with dynamic trees (1986) O(VE
  log(V²/E)); Orlin (2013) O(VE)
  ([Wikipedia](https://en.wikipedia.org/wiki/Maximum_flow_problem))
  `[secondary]`; m^(1+o(1)) for polynomially bounded integers (Chen et
  al., 2022) ([arXiv](https://arxiv.org/abs/2203.00671)).
- Complexity status of the main problems: polynomial; almost-linear time
  is settled for bounded integer data.
- Sources that give it a chapter or a part: **CLRS** ch. 26;
  **Erickson** ch. 10 and 11; **KT** ch. 7; **SW** 6.4; **Tarjan** ch.
  8; **AMO** ch. 6 to 8; **Schrijver** ch. 10; **KV** "Network Flows";
  **CCPS** "Maximum Flow Problems"; **Even** two chapters; **Diestel**
  ch. 6; **BM** "Flows in Networks"; **Jungnickel** "Flows"; **LP** ch.
  2; **HGT** "Maximum Flows"; **HGTCOA** "Maximum Flow Problem";
  **Repo** "Network Flow".
- Survey labels: F05.
##### 14. Minimum-cost flow, circulations and generalised flows
- Scope: cheapest feasible flows and their variants with gains, convex
  costs or lower bounds.
- Canonical problems: minimum-cost flow; minimum-cost circulation;
  transshipment; transportation; convex-cost flow; generalised flow.
- Landmark algorithms: cycle cancelling, minimum-mean-cycle cancelling
  (strongly polynomial), successive shortest paths, capacity scaling,
  cost scaling, network simplex, out-of-kilter
  ([Wikipedia](https://en.wikipedia.org/wiki/Minimum-cost_flow_problem))
  `[secondary]`; m^(1+o(1)) for polynomially bounded integers (Chen et
  al., 2022) ([arXiv](https://arxiv.org/abs/2203.00671)).
- Complexity status of the main problems: polynomial.
- Sources that give it a chapter or a part: **AMO** ch. 9 to 11, 14 and
  15; **Schrijver** ch. 11 and 12; **KV** "Minimum Cost Flows"; **CCPS**
  "Minimum-Cost Flow Problems"; **Jungnickel** "Circulations", "The
  Network Simplex Algorithm"; **Erickson** note G; **HGT** "Minimum Cost
  Flows"; **HGTCOA** "Minimum Cost Flow Problem".
- Survey labels: F05.
##### 15. Multicommodity flows and disjoint paths
- Scope: several flows sharing capacity, and families of vertex- or edge-disjoint paths.
- Canonical problems: fractional and integral multicommodity flow; k
  disjoint paths between given pairs; linkages; unsplittable flow;
  multicut.
- Landmark algorithms: disjoint paths for k terminal pairs in
  O_k(m^(1+o(1))) time, improving the earlier quadratic bound (Korhonen,
  Pilipczuk, Stamoulis, 2024)
  ([arXiv](https://arxiv.org/abs/2404.03958)).
- Complexity status of the main problems: fractional versions polynomial
  `[unverified]`; the paired disjoint-paths problem is fixed-parameter
  tractable in k on undirected graphs (same abstract); the optimisation
  versions are in the NP optimisation catalogue (**CK** "Flow
  Problems").
- Sources that give it a chapter or a part: **Schrijver** part VII (ch.
  70 to 76); **KV** "Multicommodity Flows and Edge-Disjoint Paths";
  **AMO** ch. 17; **Diestel** 3.3 to 3.5; **BJG** "Linkages in
  Digraphs"; **KT** ch. 7 "Disjoint Paths"; **Vazirani** "Multicut and
  Integer Multicommodity Flow in Trees"; **HGTCOA** "Multicommodity
  Flows".
- Survey labels: F05.
##### 16. Global minimum cut, higher connectivity, cut structure and augmentation
- Scope: edge and vertex connectivity as numbers, the family of all
  minimum cuts, and making a graph more connected.
- Canonical problems: global minimum cut; edge and vertex connectivity;
  all-pairs minimum cuts (Gomory–Hu tree); cactus representation; cut
  enumeration; edge splitting; connectivity augmentation; minimum
  k-connected spanning subgraph.
- Landmark algorithms: minimum cut in O(m log³ n) and all minimum cuts
  in O(n² log n), randomised (Karger, 1998)
  ([arXiv](https://arxiv.org/abs/cs/9812007)); Gomory–Hu tree by n−1
  maximum flows (Gomory and Hu, 1961), improved to Õ(n²) (Abboud et al., 2021)
  ([arXiv](https://arxiv.org/abs/2111.04958)).
- Complexity status of the main problems: connectivity and cut problems
  polynomial; multi-terminal cut is NP-hard from three terminals
  ([Wikipedia](https://en.wikipedia.org/wiki/Minimum_cut))
  `[secondary]`; weighted augmentation and minimum k-connected subgraph
  are in **CK** "Cuts and Connectivity".
- Sources that give it a chapter or a part: **NI** (whole monograph);
  **Schrijver** ch. 15 and 61 to 63; **Diestel** ch. 3; **BM**
  "Connectivity"; **BJG** "Increasing Connectivity", "Sparse Subdigraphs
  with Prescribed Connectivity"; **Jungnickel** "Synthesis of Networks";
  **HGTCOA** "Graph Connectivity Augmentation"; **KT** 13.2;
  **Erickson** director's-cut note on randomised minimum cut.
- Survey labels: F03 and F05 (the area straddles both; cut structure and
  augmentation fit neither well).
##### 17. Bipartite matching and assignment
- Scope: matchings in bipartite graphs, with or without weights, and
  their covering duals.
- Canonical problems: maximum cardinality bipartite matching; minimum
  vertex cover (König); assignment and transportation; bipartite edge
  cover; bipartite b-matching; transversals.
- Landmark algorithms: assignment by the Hungarian method in O(mn + n²
  log n) with Fibonacci heaps
  ([Wikipedia](https://en.wikipedia.org/wiki/Assignment_problem))
  `[secondary]`; cardinality matching in O(V^2.5) on dense graphs
  (Hopcroft and Karp, 1973; Karzanov independently)
  ([Wikipedia](https://en.wikipedia.org/wiki/Hopcroft%E2%80%93Karp_algorithm))
  `[secondary]`; sparse bipartite matching in Õ(E^(10/7)) (Mądry, 2013)
  ([Wikipedia](https://en.wikipedia.org/wiki/Maximum_cardinality_matching))
  `[secondary]`.
- Complexity status of the main problems: polynomial.
- Sources that give it a chapter or a part: **Schrijver** part II (ch.
  16 to 23); **LP** ch. 1 and 4; **Burkard** ch. 3 to 6; **AMO** ch. 12;
  **KV** "Maximum Matchings"; **CLRS** 4th ed. new chapter on matchings
  in bipartite graphs; **KT** ch. 7 "Bipartite Matching", "Assignment
  Problem"; **Diestel** 2.1; **Tarjan** ch. 9; **LRS** ch. 3; **HGT**
  "Matchings and Assignments"; **Repo** "Matching".
- Survey labels: F06.
##### 18. Non-bipartite matching, weighted matching, b-matchings, T-joins and factors
- Scope: matchings in general graphs and the degree-constrained subgraph
  problems built on them.
- Canonical problems: maximum cardinality matching; maximum weight
  matching; perfect matching; b-matching; f-factor; T-join; edge cover;
  matching polytope.
- Landmark algorithms: the blossom algorithm at O(V²E), O(√V·E) (Micali
  and Vazirani, 1980) and randomised O(V^2.372) by matrix multiplication
  (Mucha and Sankowski, 2004)
  ([Wikipedia](https://en.wikipedia.org/wiki/Maximum_cardinality_matching))
  `[secondary]`; the Micali–Vazirani algorithm is still called the most
  efficient known, with its first complete proof in 2020
  ([Vazirani](https://arxiv.org/abs/2012.03582)).
- Complexity status of the main problems: polynomial.
- Sources that give it a chapter or a part: **Schrijver** part III (ch.
  24 to 38); **LP** ch. 3, 5, 9 and 10; **KV** "Weighted Matching",
  "b-Matchings and T-Joins"; **CCPS** "Optimal Matchings";
  **Jungnickel** "Matchings", "Weighted Matchings"; **BM** "Matchings";
  **Diestel** 2.2; **HGT** "Factors and Factorization"; **HGTCOA**
  "Matchings", "Matching Algorithms"; **TopicsAGT** "Restricted
  matchings".
- Survey labels: F06.
##### 19. Stable matching and matching under preferences
- Scope: matchings judged by the participants' preference lists instead of by weight.
- Canonical problems: stable marriage; hospitals and residents; stable
  roommates; ties and incomplete lists; Pareto-optimal, popular and
  profile-based matchings.
- Landmark algorithms: deferred acceptance in O(n²) (Gale and Shapley, 1962)
  ([Wikipedia](https://en.wikipedia.org/wiki/Stable_marriage_problem))
  `[secondary]`.
- Complexity status of the main problems: stable marriage polynomial;
  hospitals and residents with couples NP-complete; existence of a
  popular matching in a non-bipartite graph NP-complete (same page)
  `[secondary]`.
- Sources that give it a chapter or a part: **Manlove** (whole
  monograph); **KT** 1.1; **HGTCOA** "Stable Marriage Problem".
- Survey labels: F06 (listed there as one member; the field treats it as
  a separate literature).
##### 20. Matroids and submodular functions on graphs
- Scope: the abstraction behind greedy spanning-tree algorithms and the
  min-max theory of forests, branchings and connectivity functions.
- Canonical problems: graphic matroid and the greedy algorithm; matroid
  intersection; matroid union; matroid matching; submodular function
  minimisation; submodular flows.
- Landmark algorithms: no bound was read today; **Schrijver** gives
  matroid intersection (ch. 41), matroid union (ch. 42), matroid
  matching (ch. 43) and submodular function minimisation (ch. 45) a
  chapter each.
- Complexity status of the main problems: intersection and union
  polynomial `[unverified]`; undirected feedback vertex set at maximum
  degree three is polynomial through matroid parity
  ([Wikipedia](https://en.wikipedia.org/wiki/Feedback_vertex_set))
  `[secondary]`.
- Sources that give it a chapter or a part: **Schrijver** part IV (ch.
  39 to 49) and ch. 60; **KV** "Matroids", "Generalizations of
  Matroids"; **CCPS** "Matroids"; **Erickson** note E; **Jungnickel**
  "The Greedy Algorithm"; **LRS** "Matroids", "Submodular flows and
  applications"; **LP** ch. 11; **NI** "Submodular and Posimodular Set
  Functions"; **HGT** "Matroidal Methods in Graph Theory"; **HGTCOA**
  "Matroids"; **Cygan** "Matroids".
- Survey labels: no label.
##### 21. Eulerian tours, postman problems and arc routing
- Scope: walks that cover every edge, exactly or at least once, at minimum cost.
- Canonical problems: Euler circuit and trail; counting Eulerian
  circuits; de Bruijn sequences; Chinese postman on undirected,
  directed, mixed and windy graphs; rural postman; capacitated arc
  routing.
- Landmark algorithms: Hierholzer (1873) in O(E); Fleury (1883) in
  O(E²); the BEST theorem counts Eulerian circuits of a digraph in
  polynomial time
  ([Wikipedia](https://en.wikipedia.org/wiki/Eulerian_path))
  `[secondary]`.
- Complexity status of the main problems: Euler tours linear; counting
  Eulerian circuits of an undirected graph #P-complete (same page)
  `[secondary]`; the mixed Chinese postman and general routing problems
  are in the NP optimisation catalogue (**CK** "Routing Problems");
  **ArcRouting** ch. 2 is devoted to complexity.
- Sources that give it a chapter or a part: **ArcRouting** (whole
  volume); **Schrijver** ch. 29; **KV** "b-Matchings and T-Joins";
  **Repo** "Eulerian Cycle/Chinese Postman"; **HGT** "Eulerian Graphs",
  "Chinese Postman Problems", "DeBruijn Graphs and Sequences";
  **Diestel** 1.8; **BJG-C** "Euler Digraphs".
- Survey labels: F07.
##### 22. Hamiltonian cycles and the travelling salesman problem
- Scope: spanning cycles and paths, and the minimum-cost tour.
- Canonical problems: Hamiltonian cycle and path; longest path; TSP
  (general, metric, geometric); k-salesperson and repairman variants.
- Landmark algorithms: Held–Karp dynamic programming in O(n²·2ⁿ);
  Christofides–Serdyukov 1.5-approximation for metric TSP; branch and
  cut solved an 85,900-city instance in 2006
  ([Wikipedia](https://en.wikipedia.org/wiki/Travelling_salesman_problem))
  `[secondary]`; ratio 3/2 − ε (Karlin, Klein, Oveis Gharan, 2020)
  ([arXiv](https://arxiv.org/abs/2007.01409)); Hamiltonicity in
  O*(1.657ⁿ) (Björklund, 2010)
  ([arXiv](https://arxiv.org/abs/1008.0541)).
- Complexity status of the main problems: NP-hard, also in the Euclidean
  plane; inapproximability bound 75/74; Euclidean approximation scheme
  (Arora; Mitchell)
  ([Wikipedia](https://en.wikipedia.org/wiki/Travelling_salesman_problem))
  `[secondary]`.
- Sources that give it a chapter or a part: **KV** "The Traveling
  Salesman Problem"; **CCPS** same title; **Schrijver** ch. 58;
  **Jungnickel** "A Hard Problem: The TSP"; **Diestel** ch. 10; **BM**
  "Hamilton Cycles"; **BJG** two chapters on Hamiltonian paths and
  cycles; **HGT** "Hamiltonian Graphs", "Traveling Salesman Problems";
  **Repo** two entries; **KT** 8.6; **Vazirani** "Steiner Tree and TSP",
  "Euclidean TSP"; **KM** ch. 15; **NC** ch. 10; **CK** "Routing
  Problems".
- Survey labels: F07 and F23 (the same problem family is split across both).
##### 23. Cycle structure: cycle space and bases, short cycles, feedback sets
- Scope: the cycles of a graph as a vector space, as objects to
  enumerate, and as obstacles to remove.
- Canonical problems: cycle detection; shortest cycle; fundamental and
  minimum cycle bases; cycle enumeration; minimum mean cycle; feedback
  vertex set and feedback arc set; odd cycles.
- Landmark algorithms: the first polynomial minimum cycle basis
  algorithm (Horton, 1987), later O(m²n/log n) (Amaldi, Iuliano, Rizzi, 2010)
  ([Wikipedia](https://en.wikipedia.org/wiki/Cycle_basis))
  `[secondary]`; undirected feedback vertex set in O(1.7347ⁿ) (Fomin and
  Villanger, 2010) and with approximation factor two
  ([Wikipedia](https://en.wikipedia.org/wiki/Feedback_vertex_set))
  `[secondary]`; shortest directed cycle by one BFS per vertex in time
  EV ([SW 4.2](https://algs4.cs.princeton.edu/42digraph/)).
- Complexity status of the main problems: minimum cycle basis
  polynomial, minimum fundamental cycle basis NP-hard; feedback vertex
  set NP-complete (Karp, 1972) and fixed-parameter tractable in both the
  directed and undirected case (Chen et al., 2008) (same pages)
  `[secondary]`.
- Sources that give it a chapter or a part: **Repo** "Feedback
  Edge/Vertex Set"; **BJG** "Feedback Sets and Vertex Orderings", "Paths
  and Cycles of Prescribed Lengths"; **Vazirani** "Feedback Vertex Set";
  **HGT** "Graphs and Vector Spaces"; **HGTCOA** "Incidence, Cut, and
  Circuit Matrices of a Graph"; **BLS** ch. 3; **Diestel** 1.9 and 2.3;
  **CK** "Minimum Feedback Vertex Set", "Minimum Feedback Arc Set".
- Survey labels: F07 (the label also holds Eulerian and Hamiltonian
  problems, which every source treats apart).
##### 24. Planarity testing, embedding and duality
- Scope: deciding planarity and producing a combinatorial embedding or an obstruction.
- Canonical problems: planarity test; planar embedding; Kuratowski
  subgraph extraction; faces and the dual graph; maximum planar
  subgraph; planarisation; dynamic planarity.
- Landmark algorithms: path addition, the first linear-time test
  (Hopcroft and Tarjan, 1974); vertex addition (Lempel, Even, Cederbaum, 1967)
  made linear with PQ-trees (Booth and Lueker); edge addition in O(n)
  returning an embedding or a Kuratowski subdivision (Boyer and Myrvold,
  2004); fully dynamic testing with polylogarithmic updates (Holm and
  Rotenberg, 2020)
  ([Wikipedia](https://en.wikipedia.org/wiki/Planarity_testing))
  `[secondary]`.
- Complexity status of the main problems: linear time; maximum planar
  subgraph is in the NP optimisation catalogue (**CK** "Subgraphs and
  Supergraphs").
- Sources that give it a chapter or a part: **HGD** ch. 1 and 2;
  **Even** "Planar Graphs", "Testing Graph Planarity"; **NC** ch. 3;
  **Diestel** ch. 4; **BM** "Planar Graphs"; **KM** ch. 4; **LEDA** ch.
  8; **HGTCOA** "Planarity and Duality", "Edge Addition Planarity
  Testing Algorithm", "Planarity Testing Based on PC-Trees"; **Repo**
  "Planarity Detection and Embedding"; **BJG-C** "Planar Digraphs".
- Survey labels: F12.
##### 25. Optimisation algorithms on planar graphs
- Scope: faster or better algorithms for classical problems when the
  input is planar and embedded.
- Canonical problems: separators; shortest paths with non-negative and
  negative lengths; multiple-source shortest paths; maximum flow;
  distance oracles; approximation schemes for TSP and Steiner problems;
  listing subgraphs; colouring and independent sets.
- Landmark algorithms: a balanced separator found in linear time (Lipton
  and Tarjan, 1979)
  ([Wikipedia](https://en.wikipedia.org/wiki/Planar_separator_theorem))
  `[secondary]`; single-source shortest paths with non-negative weights
  in O(V) (Henzinger et al., 1997)
  ([Wikipedia](https://en.wikipedia.org/wiki/Shortest_path_problem))
  `[secondary]`; a minimum cycle basis represented implicitly in O(n
  log³ n) ([Wikipedia](https://en.wikipedia.org/wiki/Cycle_basis))
  `[secondary]`; fixed-pattern subgraph isomorphism in linear time
  ([Wikipedia](https://en.wikipedia.org/wiki/Subgraph_isomorphism_problem))
  `[secondary]`.
- Complexity status of the main problems: polynomial problems become
  linear or near-linear; many NP-hard problems gain approximation
  schemes (**KM** ch. 13 to 18).
- Sources that give it a chapter or a part: **KM** (whole book: ch. 5
  separators, ch. 6 to 9 shortest paths, ch. 10 and 11 maximum flow, ch.
  12 oracles, ch. 13 to 18 approximation schemes); **NC** ch. 5 to 11;
  **Schrijver** ch. 74; **HHH** "Domination in Planar Graphs".
- Survey labels: F12 names "planar separators" only; the planar versions
  of F02, F05 and F23 have no home.
##### 26. Graphs on surfaces, genus and crossing numbers
- Scope: embeddings beyond the plane and the measures of non-planarity.
- Canonical problems: genus; embedding on a fixed surface; crossing
  number; maps; book thickness; representativity.
- Landmark algorithms: none read today.
- Complexity status of the main problems: minimum crossing number is in
  the NP optimisation catalogue (**CK** "Cuts and Connectivity"); graph
  isomorphism is polynomial for bounded genus
  ([Wikipedia](https://en.wikipedia.org/wiki/Graph_isomorphism_problem))
  `[secondary]`.
- Sources that give it a chapter or a part: **HGT** chapter "Topological
  Graph Theory" (ten sections, among them "Graphs on Surfaces", "Minimum
  Genus and Maximum Genus", "Maps", "Crossing Numbers"); **Schrijver**
  ch. 76; **Diestel** 4.3 and appendix B; **HGD** ch. 2; **ISGCI**
  parameters "genus" and "book thickness".
- Survey labels: F12 in part; crossing number and genus have no label.
##### 27. Vertex colouring
- Scope: assigning colours to vertices so that adjacent vertices differ,
  exactly or heuristically.
- Canonical problems: chromatic number; k-colourability; heuristic
  colouring; list colouring; chromatic polynomial; colouring planar
  graphs and maps; timetabling.
- Landmark algorithms: k-colourability in O(2ⁿ·n) by
  inclusion–exclusion; Lawler's dynamic programme in O(2.4423ⁿ); the
  heuristics greedy, DSatur, Welsh–Powell and recursive largest first
  ([Wikipedia](https://en.wikipedia.org/wiki/Graph_coloring))
  `[secondary]`.
- Complexity status of the main problems: NP-complete for every k ≥ 3;
  NP-hard to approximate within n^(1−ε); polynomial on bipartite,
  chordal, interval and perfect graphs; chromatic polynomial #P-hard
  (same page) `[secondary]`.
- Sources that give it a chapter or a part: **Lewis** (whole book);
  **Diestel** ch. 5; **BM** "Vertex Colourings", "Colourings of Maps",
  "The Four-Colour Problem"; **Jungnickel** "Colorings"; **HGT** "Graph
  Coloring", "Further Topics in Graph Coloring", "Applications to
  Timetabling"; **HGTCOA** "Graph Colorings"; **Repo** "Vertex
  Coloring"; **KT** 8.8 and 10.3; **NC** ch. 5; **Schrijver** ch. 64;
  **TopicsAGT** "Graph colouring variations"; **HN** ch. 6; **Peleg**
  ch. 7; **ISGCI** problems "Colourability" and "3-Colourability".
- Survey labels: F10.
##### 28. Edge colouring and colouring variants
- Scope: colouring edges, and the generalisations of proper colouring.
- Canonical problems: chromatic index; bipartite edge colouring; total
  colouring; list and sum colouring; achromatic number; nowhere-zero
  flows as the dual of colouring.
- Landmark algorithms: (Δ+1)-edge colouring in O(mn) (Vizing), Õ(m√n)
  (Arjomandi; Gabow et al.) and O(m log Δ) randomised (Assadi et al., 2024)
  ([arXiv](https://arxiv.org/abs/2410.05240)).
- Complexity status of the main problems: Δ+1 colours in near-linear
  time; deciding whether Δ colours suffice is NP-complete
  `[unverified]`; minimum edge colouring and achromatic number are in
  **CK** "Covering and Partitioning".
- Sources that give it a chapter or a part: **Schrijver** ch. 20 and 28;
  **BM** "Edge Colourings", "Integer Flows and Coverings"; **Diestel**
  5.3, 5.4 and 6.3 to 6.6; **NC** ch. 6; **Repo** "Edge Coloring";
  **TopicsAGT** "Total colouring".
- Survey labels: F10.
##### 29. Cliques, independent sets and vertex cover
- Scope: largest or all complete and edgeless vertex sets, and the complementary covers.
- Canonical problems: maximum clique; maximal clique enumeration;
  maximum (weight) independent set; minimum vertex cover; triangle
  finding and listing.
- Landmark algorithms: Bron–Kerbosch with the tight worst case
  O(3^(n/3)); maximum clique in O(1.1888ⁿ) (Robson, 2001); triangle
  listing in O(m^(3/2)) (Chiba and Nishizeki)
  ([Wikipedia](https://en.wikipedia.org/wiki/Clique_problem))
  `[secondary]`; all maximal cliques in O(d·n·3^(d/3)) for degeneracy d
  (Eppstein, Löffler, Strash, 2010)
  ([arXiv](https://arxiv.org/abs/1006.5440)); maximum independent set in
  1.1996ⁿ·n^O(1) and polynomial space (Xiao and Nagamochi, 2013)
  ([arXiv](https://arxiv.org/abs/1312.6260)); vertex cover in O(1.2738^k +
  kn) (Chen, Kanj, Xia, 2006)
  ([Wikipedia](https://en.wikipedia.org/wiki/Vertex_cover))
  `[secondary]`.
- Complexity status of the main problems: NP-hard; clique W[1]-hard and
  inapproximable within n^(1−ε); vertex cover fixed-parameter tractable
  with a factor-2 approximation; polynomial on perfect graphs and
  several other classes (same pages) `[secondary]`.
- Sources that give it a chapter or a part: **Repo** "Clique",
  "Independent Set", "Vertex Cover"; **Schrijver** ch. 64; **BM**
  "Stable Sets and Cliques"; **Valiente** "Clique, Independent Set, and
  Vertex Cover"; **HGT** "Independence and Cliques"; **LP** ch. 12;
  **KT** 8.2, 8.3, 10.1, 11.3 and 11.4; **NC** ch. 7; **TopicsAGT**
  "Strong cliques and stable sets"; **ISGCI** problems "Clique",
  "Independent set" and weighted forms; **CK** "Subgraphs and
  Supergraphs".
- Survey labels: F11.
##### 30. Domination, covering and packing
- Scope: vertex or edge sets that dominate, cover or pack the rest of the graph.
- Canonical problems: minimum dominating set and its variants
  (independent, connected, total, edge); domatic partition; clique cover
  and clique partition; triangle and H-packing; path and cycle covers.
- Landmark algorithms: greedy (1 + log V)-approximation; exact
  O(1.5137ⁿ) (Fomin, Grandoni, Kratsch, 2009) and O(1.5048ⁿ) (van Rooij,
  Nederlof, van Dijk, 2009)
  ([Wikipedia](https://en.wikipedia.org/wiki/Dominating_set))
  `[secondary]`.
- Complexity status of the main problems: NP-complete and W[2]-complete;
  no c·log V approximation unless P = NP; approximation schemes on
  planar and unit disk graphs; linear on series-parallel graphs (same
  page) `[secondary]`.
- Sources that give it a chapter or a part: **HHH** (whole monograph,
  with "Complexity and Algorithms for Domination in Graphs"); **HGT**
  "Domination in Graphs"; **HGTCOA** "Domination in Graphs"; **CK**
  "Covering and Partitioning" (22 problems); **Diestel** ch. 2; **BM**
  "Coverings and Packings in Directed Graphs"; **BJG** "Packings,
  Coverings and Decompositions"; **ISGCI** problems "Domination",
  "Independent dominating set", "Clique cover".
- Survey labels: F11.
##### 31. Dense subgraphs, cores and cohesive groups
- Scope: vertex sets that are denser than their surroundings, by minimum
  degree, edge density or a relaxation of the clique.
- Canonical problems: k-core decomposition; degeneracy ordering; densest
  subgraph and its variants; local density measures.
- Landmark algorithms: core numbers and degeneracy in O(V+E) by
  repeatedly removing a minimum-degree vertex with a bucket queue
  (Matula and Beck, 1983)
  ([Wikipedia](https://en.wikipedia.org/wiki/Degeneracy_(graph_theory)))
  `[secondary]`; (4+ε)-approximate core values under updates in
  polylogarithmic time (Sun et al.) ([Hanauer et
  al.](https://ar5iv.labs.arxiv.org/html/2102.11169)).
- Complexity status of the main problems: core decomposition linear;
  densest subgraph polynomial `[unverified]`, studied since the early
  1970s with new results in 2022 and 2023 ([Lanciano et
  al.](https://arxiv.org/abs/2303.14467)).
- Sources that give it a chapter or a part: **S-dense** (whole survey);
  **BE** "Local Density"; **AW** "A Survey of Algorithms for Dense
  Subgraph Discovery"; **S-dyn** 3.5; **KG** ch. 8.
- Survey labels: F11 for k-cores; densest subgraph and clique relaxations have no label.
##### 32. Graph classes and recognition
- Scope: families of graphs defined by structure, their inclusions, and
  deciding membership.
- Canonical problems: recognition of chordal, interval, comparability,
  permutation, split, threshold, line and perfect graphs and cographs;
  forbidden-subgraph characterisation; intersection models; certifying
  recognition.
- Landmark algorithms: chordal graphs in linear time through a perfect
  elimination ordering found by LexBFS (Rose, Lueker, Tarjan, 1976)
  ([Wikipedia](https://en.wikipedia.org/wiki/Chordal_graph))
  `[secondary]`; perfect graphs in polynomial time (Chudnovsky,
  Cornuéjols, Liu, Seymour, Vušković, 2005)
  ([Wikipedia](https://en.wikipedia.org/wiki/Perfect_graph))
  `[secondary]`.
- Complexity status of the main problems: per class;
  [ISGCI](https://www.graphclasses.org/classes/problem_Recognition.html)
  files chordal, interval, cograph, permutation, split, threshold and
  unit interval graphs under linear, comparability, trapezoid and
  strongly chordal graphs under polynomial, perfectly orderable and
  tolerance graphs under NP-complete, and unit disk graphs under
  NP-hard, with further categories GI-complete, coNP-complete and open.
- Sources that give it a chapter or a part: **Golumbic** ch. 4 to 10;
  **BLS** (whole survey, appendix A "Recognition"); **Spinrad**
  "Recognition algorithms"; **ISGCI**; **TopicsAGT** "Chordal graphs",
  "Dually and strongly chordal graphs", "Leaf powers", "Split graphs";
  **HGT** "Families of Graphs and Digraphs", "Tolerance Graphs"; **BJG**
  "Classes of Digraphs"; **BJG-C** (whole volume).
- Survey labels: F17.
##### 33. Perfect graphs and optimisation on restricted classes
- Scope: problems that are hard in general and become polynomial once
  the input lies in a known class.
- Canonical problems: clique, colouring, independent set and clique
  cover on perfect graphs and their subclasses; algorithms driven by
  elimination orderings; robust algorithms; the polynomial/NP-hard
  boundary of each problem across classes.
- Landmark algorithms: colouring, maximum clique and maximum independent
  set on perfect graphs through the Lovász number and the ellipsoid
  method (Grötschel, Lovász, Schrijver, 1984); the strong perfect graph
  theorem (Chudnovsky, Robertson, Seymour, Thomas, published 2006)
  ([Wikipedia](https://en.wikipedia.org/wiki/Perfect_graph))
  `[secondary]`; optimal greedy colouring of chordal graphs in reverse
  perfect elimination order
  ([Wikipedia](https://en.wikipedia.org/wiki/Chordal_graph))
  `[secondary]`.
- Complexity status of the main problems: polynomial within the class;
  [ISGCI](https://www.graphclasses.org/) holds 30,147 complexity results
  for 30 problems over 1695 classes.
- Sources that give it a chapter or a part: **Golumbic** ch. 3 and 12;
  **Schrijver** ch. 65 to 69; **Diestel** 5.5; **BLS** ch. 2 and 14;
  **Spinrad** "Robust algorithms for optimization problems"; **HGTCOA**
  "Perfect Graphs"; **HGT** "Algorithms on Recursively Constructed
  Graphs"; **KT** 10.2 and 10.3; **TopicsAGT** "Cliques, colouring and
  satisfiability: from structure to algorithms".
- Survey labels: F17 (it names recognition; class-restricted
  optimisation is not named anywhere).
##### 34. Modular, split and related decompositions
- Scope: canonical trees that decompose a graph by modules, splits or separators.
- Canonical problems: modular decomposition; transitive orientation;
  cotrees; split decomposition; decomposition by clique separators and
  other cutsets.
- Landmark algorithms: first polynomial modular decomposition (James,
  Stanton, Cowan, 1972), linear time (Cournier and Habib, 1994;
  McConnell and Spinrad, 1999; Tedder et al., 2007)
  ([Wikipedia](https://en.wikipedia.org/wiki/Modular_decomposition))
  `[secondary]`; a simpler linear-time algorithm through LexBFS
  (Corneil, Habib, Paul, Tedder)
  ([arXiv](https://arxiv.org/abs/0710.3901)).
- Complexity status of the main problems: linear time.
- Sources that give it a chapter or a part: **S-md** (whole survey);
  **BLS** ch. 11 and 12; **Spinrad** "Decomposition"; **Golumbic** ch.
  5; **Kernel** "Modules"; **BJG-C** "Lexicographic Orientation
  Algorithms".
- Survey labels: F18.
##### 35. Treewidth, width parameters and graph minors
- Scope: tree-like decompositions, the parameters they define, and minor containment.
- Canonical problems: tree decomposition; treewidth, pathwidth,
  branchwidth, cliquewidth, rankwidth, tree-depth; dynamic programming
  over a decomposition; minor testing; tangles.
- Landmark algorithms: fixed-width recognition in 2^O(k³)·n (Bodlaender, 1996)
  and exact treewidth in 2^O(k²)·n⁴ (Korhonen and Lokshtanov, 2023)
  ([Wikipedia](https://en.wikipedia.org/wiki/Treewidth)) `[secondary]`;
  a decomposition of width at most 2k+1 in 2^O(k)·n (Korhonen, 2021)
  ([arXiv](https://arxiv.org/abs/2104.07463)); minor testing in
  O_H(n^(1+o(1))) (Korhonen, Pilipczuk, Stamoulis, 2024)
  ([arXiv](https://arxiv.org/abs/2404.03958)).
- Complexity status of the main problems: deciding treewidth at most k
  is NP-complete (Arnborg, Corneil, Proskurowski, 1987) and
  fixed-parameter tractable; every property expressible in monadic
  second-order logic is linear on bounded treewidth (Courcelle)
  ([Wikipedia](https://en.wikipedia.org/wiki/Treewidth)) `[secondary]`.
- Sources that give it a chapter or a part: **Diestel** ch. 12;
  **Cygan** "Treewidth", "Improving dynamic programming on tree
  decompositions"; **FK** "Treewidth"; **Kernel** "Introduction to
  Treewidth", "Bidimensionality and Protrusions"; **KM** ch. 14;
  **HGTCOA** "Tree-Structured Graphs"; **HGT** "Structural Graph
  Theory"; **BJG-C** "Digraphs of Bounded Width"; **ISGCI** (nine width
  parameters, tree depth and five decomposition problems); **CK**
  "Minimum Tree Width".
- Survey labels: F18.
##### 36. Parameterized and exact exponential algorithms
- Scope: exact algorithms for NP-hard graph problems whose cost is
  confined to a parameter or to a small exponential base.
- Canonical problems: vertex cover, feedback vertex set, cut and
  separator problems by solution size; kernelization; iterative
  compression; colour coding; branching with measure and conquer;
  inclusion–exclusion; subset convolution; lower bounds under the
  exponential time hypothesis.
- Landmark algorithms: vertex cover in O(1.2738^k + kn)
  ([Wikipedia](https://en.wikipedia.org/wiki/Vertex_cover))
  `[secondary]`; Steiner tree in 3^|S|·poly(n) (Dreyfus and Wagner)
  ([Wikipedia](https://en.wikipedia.org/wiki/Steiner_tree_problem))
  `[secondary]`; maximum independent set in 1.1996ⁿ
  ([arXiv](https://arxiv.org/abs/1312.6260)); Hamiltonicity in
  O*(1.657ⁿ) ([arXiv](https://arxiv.org/abs/1008.0541)); a kernel of
  size O(k) for maximum cut above the Edwards–Erdős bound
  ([Wikipedia](https://en.wikipedia.org/wiki/Maximum_cut))
  `[secondary]`.
- Complexity status of the main problems: fixed-parameter tractable for
  vertex cover and feedback vertex set; clique W[1]-hard, dominating set
  W[2]-complete; Steiner tree has no polynomial kernel in the number of
  terminals unless coNP ⊆ NP/poly (pages cited in areas 23, 29, 30 and
  here) `[secondary]`.
- Sources that give it a chapter or a part: **Cygan** (whole text,
  fifteen chapters); **Kernel** (whole text); **FK** (whole text);
  **HGTCOA** "Fixed-Parameter Algorithms and Complexity"; **KT** 10.1.
- Survey labels: no label (F23 names approximation; F10 names "exact
  chromatic number" only).
##### 37. Approximation algorithms for NP-hard graph problems
- Scope: polynomial algorithms with a proved ratio, and the matching hardness results.
- Canonical problems: vertex cover; Steiner tree and forest; metric TSP;
  multiway cut, multicut and sparsest cut; k-center and k-median;
  maximum cut; feedback vertex set.
- Landmark algorithms: maximum cut within about 0.878 by semidefinite
  programming (Goemans and Williamson, 1995)
  ([Wikipedia](https://en.wikipedia.org/wiki/Maximum_cut))
  `[secondary]`; vertex cover within 2 through a maximal matching
  ([Wikipedia](https://en.wikipedia.org/wiki/Vertex_cover))
  `[secondary]`; Steiner tree within ln 4 + ε (Byrka et al., 2010)
  ([Wikipedia](https://en.wikipedia.org/wiki/Steiner_tree_problem))
  `[secondary]`.
- Complexity status of the main problems: NP-hard, with thresholds such
  as 16/17 for maximum cut, 1.3606 for vertex cover and 96/95 for
  Steiner tree, and tighter bounds under the unique games conjecture
  (same pages) `[secondary]`.
- Sources that give it a chapter or a part: **Vazirani** (whole text;
  chapters on Steiner tree and TSP, multiway cut, k-center, feedback
  vertex set, multicut, sparsest cut, Steiner forest, Steiner network,
  k-median); **WS** (whole text; "Cuts and Metrics"); **KV**
  "Approximation Algorithms"; **CLRS** ch. 35; **KT** ch. 11; **CK**
  (whole compendium); **HGTCOA** its group of approximation chapters.
- Survey labels: F23.
##### 38. Network design: Steiner trees, survivable networks, facility location
- Scope: choosing a cheapest subgraph or set of centres that meets
  connectivity or service requirements.
- Canonical problems: Steiner tree in graphs, in the plane and
  rectilinear; Steiner forest; generalised Steiner network;
  degree-bounded and k-spanning trees; k-center, k-median and facility
  location; network synthesis.
- Landmark algorithms: ratio 2 − 2/t through a minimum spanning tree of
  the metric closure (Kou et al., 1981), 1.55 (Robins and Zelikovsky,
  2000), ln 4 + ε (Byrka et al., 2010)
  ([Wikipedia](https://en.wikipedia.org/wiki/Steiner_tree_problem))
  `[secondary]`.
- Complexity status of the main problems: NP-hard; polynomial only with
  two terminals or when every vertex is a terminal (same page)
  `[secondary]`.
- Sources that give it a chapter or a part: **KV** "Network Design
  Problems", "Facility Location"; **Vazirani** chapters on Steiner
  forest, Steiner network, facility location, k-median and k-center;
  **LRS** "Network design"; **Repo** "Steiner Tree"; **CK** "Spanning
  Trees" (13 problems); **KM** ch. 16 to 18; **HGT** "Communication
  Network Design Models"; **HGTCOA** "Rectilinear Steiner Minimum
  Trees", "Approximation Algorithms for Connectivity Problems"; **KT**
  11.2.
- Survey labels: F04 and F23 for Steiner trees; facility location and
  survivable network design have no label.
##### 39. Cut problems and graph partitioning
- Scope: dividing the vertex set to maximise or minimise the edges
  between the parts, with or without balance.
- Canonical problems: maximum cut; minimum bisection; balanced k-way
  partitioning; multiway cut; multicut; sparsest cut; ratio and
  normalised cut; vertex separators; repartitioning.
- Landmark algorithms: local search (Kernighan–Lin,
  Fiduccia–Mattheyses), spectral bisection by the Fiedler vector,
  multilevel coarsen-partition-refine
  ([Wikipedia](https://en.wikipedia.org/wiki/Graph_partition))
  `[secondary]`; the survey orders the field as global algorithms,
  iterative improvement, multilevel methods, evolutionary methods and
  parallel methods ([Buluç et
  al.](https://ar5iv.labs.arxiv.org/html/1311.3144)).
- Complexity status of the main problems: balanced partitioning
  NP-complete, with no constant-factor approximation for perfectly
  balanced parts ([Buluç et
  al.](https://ar5iv.labs.arxiv.org/html/1311.3144)); maximum cut
  NP-hard but polynomial on planar graphs
  ([Wikipedia](https://en.wikipedia.org/wiki/Maximum_cut))
  `[secondary]`.
- Sources that give it a chapter or a part: **S-part** (whole survey);
  **Repo** "Graph Partition"; **Vazirani** "Multiway Cut and k-Cut",
  "Multicut in General Graphs", "Sparsest Cut"; **WS** "Cuts and
  Metrics"; **LRS** "Cut problems"; **HGTCOA** "Graph and Hypergraph
  Partitioning"; **KT** 12.4; **CK** "Cuts and Connectivity" (18
  problems); **ISGCI** problems "Maximum cut", "Minimum bisection";
  **S-comm** IV.A.
- Survey labels: F22, with maximum cut placed in F23.
##### 40. Vertex ordering and linear layout problems
- Scope: arranging the vertices on a line to optimise a function of the edges.
- Canonical problems: bandwidth; minimum linear arrangement; cutwidth;
  minimum fill-in (chordal completion); interval completion; elimination
  orderings.
- Landmark algorithms: none read today.
- Complexity status of the main problems: bandwidth, directed bandwidth,
  linear arrangement and cut linear arrangement are the four entries of
  **CK** "Vertex Ordering"; minimum fill-in is fixed-parameter tractable
  ([Wikipedia](https://en.wikipedia.org/wiki/Chordal_graph))
  `[secondary]`.
- Sources that give it a chapter or a part: **CK** "Vertex Ordering",
  "Minimum Chordal Graph Completion", "Minimum Interval Graph
  Completion"; **Repo** "Bandwidth Reduction" (filed under numerical
  problems); **HGT** "Bandwidth"; **Golumbic** ch. 12 "Perfect Gaussian
  Elimination"; **Spinrad** "Elimination schemes"; **BJG** "Feedback
  Sets and Vertex Orderings"; **ISGCI** parameters "bandwidth",
  "cutwidth".
- Survey labels: no label (F18 has "degeneracy orderings" only).
##### 41. Graph isomorphism, canonical forms and automorphisms
- Scope: deciding whether two graphs are the same up to renaming, and
  computing canonical labellings and symmetry groups.
- Canonical problems: graph isomorphism; canonical labelling;
  automorphism group; tree and planar isomorphism; reconstruction.
- Landmark algorithms: quasipolynomial time exp((log n)^O(1)), against
  the earlier exp(O(√(n log n))) (Babai, 2015)
  ([arXiv](https://arxiv.org/abs/1512.03547)); the
  individualisation-refinement paradigm as implemented in nauty and
  Traces (McKay and Piperno, 2013)
  ([arXiv](https://arxiv.org/abs/1301.1493)).
- Complexity status of the main problems: not known to be polynomial or
  NP-complete; polynomial on trees, planar, interval and permutation
  graphs and for bounded treewidth, genus or degree; as hard as the
  general problem on chordal, split, line and regular graphs
  ([Wikipedia](https://en.wikipedia.org/wiki/Graph_isomorphism_problem))
  `[secondary]`.
- Sources that give it a chapter or a part: **S-gi**; **Valiente** "Tree
  Isomorphism", "Graph Isomorphism"; **HGT** "Graph Isomorphism", "The
  Reconstruction Problem", "Automorphisms"; **Repo** "Graph
  Isomorphism"; **ISGCI** problems "Graph isomorphism", "Graph
  canonisation"; **HIK** "Automorphisms and Invariants"; **Bollobás**
  "Graphs, Groups and Matrices".
- Survey labels: F13.
##### 42. Subgraph isomorphism, pattern matching and homomorphisms
- Scope: finding a pattern graph inside a host graph, and
  structure-preserving maps between graphs.
- Canonical problems: subgraph and induced subgraph isomorphism; listing
  small subgraphs; homomorphism to a fixed graph (H-colouring); cores
  and retracts; graph pattern queries.
- Landmark algorithms: backtracking search (Ullmann, 1976), VF2
  (Cordella et al., 2004), constraint programming in the Glasgow solver
  (2020)
  ([Wikipedia](https://en.wikipedia.org/wiki/Subgraph_isomorphism_problem))
  `[secondary]`; homomorphism in |V(H)|^O(k) time when the source has
  treewidth k
  ([Wikipedia](https://en.wikipedia.org/wiki/Graph_homomorphism))
  `[secondary]`.
- Complexity status of the main problems: subgraph isomorphism
  NP-complete, polynomial for a fixed pattern; H-colouring is polynomial
  when H is bipartite and NP-complete otherwise (Hell and Nešetřil,
  1990), with the directed dichotomy proved in 2017 (Bulatov; Zhuk)
  (same pages) `[secondary]`.
- Sources that give it a chapter or a part: **HN** (whole monograph);
  **TopicsAGT** "Graph homomorphisms"; **AW** "Exact and Inexact Graph
  Matching", "Graph Indexing", "Query Language and Access Methods for
  Graph Databases"; **KG** ch. 8 "Subgraph Detection"; **NC** ch. 8
  "Listing Subgraphs"; **CK** "Iso- and Other Morphisms".
- Survey labels: F13.
##### 43. Graph similarity: edit distance, common subgraphs, kernels and comparison
- Scope: a graded measure of how alike two graphs are, when exact
  isomorphism is too strict.
- Canonical problems: graph edit distance; maximum common (induced)
  subgraph; graph kernels; network comparison and alignment; graph
  classification.
- Landmark algorithms: graph edit distance formalised by Sanfeliu and Fu
  (1983), solved exactly as a shortest-path search, usually A*, and
  approximated in cubic time
  ([Wikipedia](https://en.wikipedia.org/wiki/Graph_edit_distance))
  `[secondary]`; the assignment-based approximation that **Riesen**
  calls bipartite graph edit distance (chapter titles only).
- Complexity status of the main problems: graph edit distance NP-hard
  and APX-hard (same page) `[secondary]`; maximum common subgraph is in
  **CK** "Iso- and Other Morphisms".
- Sources that give it a chapter or a part: **Riesen** (whole
  monograph); **S-kernel** (whole survey); **BE** "Network Comparison";
  **AW** "Exact and Inexact Graph Matching", "Graph Classification";
  **CK** "Iso- and Other Morphisms" (four problems).
- Survey labels: F13 (it blurs exact isomorphism with inexact matching);
  kernels have no label.
##### 44. Enumeration and counting
- Scope: listing every object of a kind with bounded delay, or counting
  them exactly or approximately.
- Canonical problems: enumerating maximal cliques, cycles, paths, cuts
  and spanning trees; counting spanning trees, perfect matchings,
  Eulerian circuits and colourings; triangle, motif and graphlet
  counting; sampling.
- Landmark algorithms: spanning trees counted by a Laplacian cofactor
  determinant
  ([Wikipedia](https://en.wikipedia.org/wiki/Kirchhoff%27s_theorem))
  `[secondary]`; perfect matchings of a planar graph in polynomial time
  (Kasteleyn, 1967; Temperley and Fisher)
  ([Wikipedia](https://en.wikipedia.org/wiki/FKT_algorithm))
  `[secondary]`; triangle counts maintained in O(√m) per update (Kara et
  al.) ([Hanauer et al.](https://ar5iv.labs.arxiv.org/html/2102.11169));
  subgraph counting methods classed as exact, approximate and parallel
  ([Ribeiro et al.](https://arxiv.org/abs/1910.13011)).
- Complexity status of the main problems: counting perfect matchings in
  general graphs is #P-complete, as is counting Eulerian circuits of
  undirected graphs; the chromatic polynomial is #P-hard (pages cited
  here and in areas 21 and 27) `[secondary]`.
- Sources that give it a chapter or a part: **S-enum** (whole
  catalogue); **S-count** (whole survey); **Jerrum** (whole notes);
  **Vazirani** "Counting Problems"; **HGT** "Enumeration"; **NI** "Cut
  Enumeration"; **NC** ch. 8; **LP** ch. 8 "Determinants and Matchings";
  **Bollobás** "The Tutte Polynomial"; **S-dyn** 3.6.
- Survey labels: F26.
##### 45. Random graphs, network models and generators
- Scope: probability models of graphs and the algorithms that sample from them.
- Canonical problems: G(n,p) and G(n,m); preferential attachment; random
  geometric and hyperbolic graphs; Chung–Lu and the configuration model;
  sampling with a prescribed degree sequence; block models; Kronecker
  graphs.
- Landmark algorithms: no bound read today; the survey covers these
  models with edge switching and Curveball for fixed degree sequences,
  in sequential, shared-memory, GPU and distributed settings ([Penschuck
  et al.](https://ar5iv.labs.arxiv.org/html/2003.00736),
  [abstract](https://arxiv.org/abs/2003.00736)).
- Complexity status of the main problems: sampling problems; the concern
  is scalability and uniformity, not a decision complexity.
- Sources that give it a chapter or a part: **S-gen** (whole survey);
  **Newman** "Random graphs", "The configuration model", "Models of
  network formation"; **FKar** (whole text); **Diestel** ch. 11;
  **Bollobás** "Random Graphs"; **HGT** "Random Graphs", "Complex
  Networks"; **BE** "Network Models"; **AW** "Graph Mining: Laws and
  Generators"; **KG** ch. 9 and 10; **Repo** "Generating Graphs".
- Survey labels: no label (this survey treats generators as an inventory
  section, not a family).
##### 46. Centrality and link analysis
- Scope: ranking vertices or edges by structural importance.
- Canonical problems: degree, closeness, betweenness and
  eigenvector-type indices; PageRank and HITS; edge betweenness.
- Landmark algorithms: betweenness in O(VE) on unweighted graphs and
  O(V² log V + VE) on weighted ones (Brandes, 2001)
  ([Wikipedia](https://en.wikipedia.org/wiki/Betweenness_centrality))
  `[secondary]`; PageRank (Page and Brin, paper of 1998), computed by
  power iteration, with HITS (Kleinberg) published the same year
  ([Wikipedia](https://en.wikipedia.org/wiki/PageRank)) `[secondary]`.
- Complexity status of the main problems: polynomial.
- Sources that give it a chapter or a part: **BE** "Centrality Indices",
  "Algorithms for Centrality Indices", "Advanced Centrality Concepts";
  **Newman** "Measures and metrics"; **S-comm** V.A.
- Survey labels: F14.
##### 47. Community detection, clustering, blockmodels and roles
- Scope: grouping vertices by density of connection or by similarity of position.
- Canonical problems: modularity optimisation; hierarchical and spectral
  clustering; overlapping communities; statistical inference of block
  structure; role assignment; comparing partitions; dynamic communities.
- Landmark algorithms: divisive removal of high-betweenness edges with a
  quality measure for the split (Newman and Girvan, 2003)
  ([arXiv](https://arxiv.org/abs/cond-mat/0308217)); the Louvain
  modularity heuristic (Blondel et al., 2008)
  ([arXiv](https://arxiv.org/abs/0803.0476)); Leiden, which guarantees
  connected communities (Traag, Waltman, van Eck, 2018)
  ([arXiv](https://arxiv.org/abs/1810.08473)).
- Complexity status of the main problems: the survey has a subsection on
  computational complexity and treats modularity optimisation by greedy,
  annealing, extremal and spectral heuristics
  ([Fortunato](https://ar5iv.labs.arxiv.org/html/0906.0612));
  NP-hardness of exact modularity maximisation `[unverified]`.
- Sources that give it a chapter or a part: **S-comm** (whole survey, 18
  sections); **Newman** "Community structure"; **BE** "Clustering",
  "Role Assignments", "Blockmodels"; **AW** "A Survey of Clustering
  Algorithms for Graph Data"; **KT** 4.7; **Peleg** ch. 11 to 13.
- Survey labels: F15 (role assignment and blockmodels are not named in it).
##### 48. Network statistics, structural measures and link prediction
- Scope: numbers that summarise a network, and scores that predict
  missing or future edges.
- Canonical problems: degree distribution; clustering coefficient;
  assortativity; path-length statistics; diameter and eccentricity;
  similarity indices; link prediction.
- Landmark algorithms: link prediction by random-walk and
  maximum-likelihood methods ([Lü and
  Zhou](https://arxiv.org/abs/1010.0725)); under SETH no dynamic
  (2−ε)-approximation of the diameter with O(m^(1−δ)) update or query
  time ([Hanauer et al.](https://ar5iv.labs.arxiv.org/html/2102.11169)).
- Complexity status of the main problems: polynomial.
- Sources that give it a chapter or a part: **Newman** "Measures and
  metrics", "The structure of real-world networks", "Network statistics
  and measurement error"; **BE** "Network Statistics"; **HGT** "Distance
  in Graphs"; **S-link** (whole survey); **S-dyn** 3.7; **S-gen** 2.1;
  **KG** ch. 12.
- Survey labels: F16 and F20.
##### 49. Spectral methods, random walks and electrical networks
- Scope: what the eigenvalues and eigenvectors of graph matrices, and
  walks on the graph, reveal and compute.
- Canonical problems: adjacency and Laplacian spectra; Fiedler vector
  and spectral partitioning; random walks, hitting and cover times;
  effective resistance; spectral sparsification; expanders; uniform
  random spanning trees.
- Landmark algorithms: every weighted graph has a spectral sparsifier
  with at most ⌈d(n−1)⌉ edges, built deterministically in polynomial
  time (Batson, Spielman, Srivastava, 2008)
  ([arXiv](https://arxiv.org/abs/0808.0163)); a uniformly random
  spanning tree by random walk in expected time at most proportional to
  EV (Aldous–Broder) ([SW 4.3](https://algs4.cs.princeton.edu/43mst/)).
- Complexity status of the main problems: polynomial (numerical linear algebra).
- Sources that give it a chapter or a part: **BE** "Spectral Analysis";
  **HGT** "Spectral Graph Theory", "Expander Graphs"; **HGTCOA**
  "Adjacency Spectrum and the Laplacian Spectrum of a Graph",
  "Resistance Networks, Random Walks, and Network Theorems";
  **Bollobás** "Electrical Networks", "Random Walks on Graphs"; **BM**
  "Electrical Networks"; **Diestel** 1.9; **S-comm** VII; **S-part** 4.2
  and 5.6; **KG** (whole volume, the algebraic formulation of graph
  algorithms).
- Survey labels: F21.
##### 50. Dynamic graph algorithms
- Scope: data structures that maintain the answer to a graph problem
  while edges are inserted and deleted.
- Canonical problems: dynamic connectivity, reachability and transitive
  closure; minimum spanning forest; topological order; matching;
  k-cores; subgraph counts; shortest paths; flows and cuts.
- Landmark algorithms: connectivity in amortised expected O(log n (log
  log n)²) per update, after the first polylogarithmic bounds of
  Henzinger and King (randomised) and Holm et al. (deterministic);
  all-pairs shortest paths in amortised O(n² log³ n) (Demetrescu and
  Italiano); maximal matching in O(1) expected amortised (Solomon)
  ([Hanauer et al.](https://ar5iv.labs.arxiv.org/html/2102.11169)).
- Complexity status of the main problems: polynomial per update, bounded
  below by conditional lower bounds (survey section 2).
- Sources that give it a chapter or a part: **S-dyn** (sections 3.1 to
  3.10); **HGT** "Dynamic Graph Algorithms"; **S-span** 12.3;
  **S-route** 2.7.3; **KW** "Dynamic Graph Drawing".
- Survey labels: F24.
##### 51. Temporal graphs
- Scope: graphs whose edges exist only at given times, where a path must respect time.
- Canonical problems: journeys (foremost, shortest, fastest); temporal
  connectivity and Menger-type results; dissemination; design of
  labellings; temporal exploration; time-dependent routing; evolving
  communities.
- Landmark algorithms: foremost journeys from a source computed offline
  in O(nα³(λ) + |λ|), a temporal analogue of BFS
  ([Michail](https://ar5iv.labs.arxiv.org/html/1503.00278)).
- Complexity status of the main problems: many problems get harder with
  time added: temporal exploration is NP-complete and inapproximable
  within c·n, and minimising the temporal cost of preserving
  reachability is APX-hard (same survey).
- Sources that give it a chapter or a part: **S-temp** (whole survey,
  sections 2 to 8); **S-route** 2.7.4 and section 4; **S-multi**;
  **S-comm** XIII.
- Survey labels: F24 (blurred there with dynamic data structures and streaming).
##### 52. Streaming, sublinear and property-testing algorithms
- Scope: algorithms that see the graph once in small memory, or read
  only a small part of it.
- Canonical problems: streaming construction of spanners; streaming
  partitioning; testing graph properties in the dense, bounded-degree
  and general graph models.
- Landmark algorithms: none read today.
- Complexity status of the main problems: measured in space or query count, not time.
- Sources that give it a chapter or a part: **Goldreich** ch. 8 to 10
  (one per graph model); **TopicsAGT** "Testing of graph properties";
  **AW** "A Survey on Streaming Algorithms for Massive Graphs";
  **S-part** 4.6; **S-span** 10.
- Survey labels: F24 mentions streaming; property testing has no label.
##### 53. Parallel, distributed and external-memory graph algorithms
- Scope: the same problems under other models of computation.
- Canonical problems: parallel connectivity, strong components, spanning
  trees and matching; distributed colouring, maximal independent set,
  spanning trees and routing; I/O-efficient traversal.
- Landmark algorithms: biconnectivity in O(log n) time with n+m
  processors on a CRCW PRAM (Tarjan and Vishkin, 1985)
  ([Wikipedia](https://en.wikipedia.org/wiki/Biconnected_component))
  `[secondary]`; minimum spanning tree in O(log n) time with linearly
  many processors
  ([Wikipedia](https://en.wikipedia.org/wiki/Minimum_spanning_tree))
  `[secondary]`; 3-colouring a cycle in O(log* n) rounds (Cole and
  Vishkin) with a matching lower bound (Linial)
  ([Wikipedia](https://en.wikipedia.org/wiki/Graph_coloring))
  `[secondary]`; twenty problems solved on a graph of 3.5 billion
  vertices on one machine (Dhulipala, Blelloch, Shun, 2018)
  ([arXiv](https://arxiv.org/abs/1805.05208)).
- Complexity status of the main problems: measured in work and depth,
  rounds and messages, or I/O operations.
- Sources that give it a chapter or a part: **Peleg** (whole monograph,
  28 chapters); **MSS** "Elementary Graph Algorithms in External
  Memory", "I/O-Efficient Algorithms for Sparse Graphs"; **S-par**;
  **KG** ch. 14 and 15; **S-part** section 8; **S-gen** 3.1; **HGTCOA**
  "Randomized Graph Algorithms: Techniques and Analysis".
- Survey labels: no label.
##### 54. Graph drawing and layout
- Scope: assigning coordinates and edge routes so that a graph can be read.
- Canonical problems: planar straight-line, orthogonal and polyline
  drawings; tree, circular, radial and layered drawings; force-directed
  layout; crossing minimisation; labelling; three-dimensional,
  clustered, dynamic and simultaneous drawings.
- Landmark algorithms: the layered framework (Sugiyama, Tagawa, Toda, 1981)
  ([Wikipedia](https://en.wikipedia.org/wiki/Layered_graph_drawing))
  `[secondary]`; force-directed methods of Tutte (1963), Eades (1984),
  Kamada and Kawai (1989) and Fruchterman and Reingold (1991), about
  O(n³) overall, with Barnes–Hut cutting an iteration to n log n
  ([Wikipedia](https://en.wikipedia.org/wiki/Force-directed_graph_drawing))
  `[secondary]`.
- Complexity status of the main problems: several steps of the layered
  framework are NP-hard (feedback arc set, bounded-width layering,
  crossing minimisation)
  ([Wikipedia](https://en.wikipedia.org/wiki/Layered_graph_drawing))
  `[secondary]`.
- Sources that give it a chapter or a part: **HGD** (whole handbook; ch.
  1 to 15 are methods); **KW** (whole volume); **NC** ch. 4; **Repo**
  "Drawing Graphs Nicely", "Drawing Trees"; **HGT** "Drawings of
  Graphs"; **HGTCOA** "Graph Drawing"; **LEDA** ch. 12; **KG** ch. 11.
- Survey labels: F25.
##### 55. Processes and games on networks
- Scope: dynamics that run on a fixed graph, and games played on it.
- Canonical problems: percolation and resilience; epidemic spreading;
  diffusion and synchronisation; network search; broadcasting and
  gossiping; pebbling; pursuit and evasion.
- Landmark algorithms: none read today.
- Complexity status of the main problems: not classified on the pages
  read; cop-win graphs have polynomial recognition
  ([ISGCI](https://www.graphclasses.org/classes/problem_Recognition.html)).
- Sources that give it a chapter or a part: **Newman** "Percolation and
  network resilience", "Epidemics on networks", "Dynamical systems on
  networks", "Network search"; **BE** "Robustness and Resilience";
  **HGT** "Broadcasting and Gossiping", "Graph Pebbling",
  "Pursuit-Evasion Problems"; **S-temp** section 4; **S-comm** VIII;
  **Peleg** ch. 3.
- Survey labels: no label.
##### 56. Graph mining and querying
- Scope: searching and indexing large graph collections or one large graph.
- Canonical problems: frequent subgraph mining; graph indexing;
  reachability indexing; keyword search; graph query languages; graph
  classification; privacy-preserving publication.
- Landmark algorithms: none read today.
- Complexity status of the main problems: built on subgraph isomorphism
  (area 42), so hard in the worst case.
- Sources that give it a chapter or a part: **AW** (whole volume:
  "Mining Graph Patterns", "Graph Indexing", "Graph Reachability
  Queries: A Survey", "A Survey of Algorithms for Keyword Search on
  Graph Data", "Query Language and Access Methods for Graph Databases");
  **KG** ch. 7.
- Survey labels: no label.
##### 57. Generalised graph models as algorithmic subjects
- Scope: models richer than a simple graph that carry algorithms of their own.
- Canonical problems: mixed and windy graphs in routing; bidirected
  graphs; edge-coloured multigraphs; group-valued flows; multilayer and
  multiplex networks.
- Landmark algorithms: none read today.
- Complexity status of the main problems: model-specific; the mixed
  Chinese postman is listed as an NP optimisation problem (**CK**
  "Routing Problems"), while the undirected one is polynomial
  `[unverified]`; **ArcRouting** gives the two a chapter each (ch. 3 and
  4).
- Sources that give it a chapter or a part: **BJG** "Generalizations of
  Digraphs: Edge-Coloured Multigraphs"; **Schrijver** ch. 36 "Bidirected
  graphs"; **ArcRouting** ch. 4 and 6; **Diestel** 1.10 "Other notions
  of graphs", 6.3; **S-multi** (whole survey); **HGT** "Fuzzy Graphs",
  "Voltage Graphs".
- Survey labels: no label (this survey records models in the inventory template only).
##### 58. Geometric and proximity graphs
- Scope: graphs defined by points or shapes in space.
- Canonical problems: geometric spanners; proximity graphs; visibility
  graphs; intersection graphs of geometric objects; random spatial
  graphs.
- Landmark algorithms: none read today (the Θ-graph, well-separated pair
  decomposition and path-greedy constructions are chapter titles of
  **NS**).
- Complexity status of the main problems: recognition of unit disk
  graphs is NP-hard
  ([ISGCI](https://www.graphclasses.org/classes/problem_Recognition.html)).
- Sources that give it a chapter or a part: **NS** (whole monograph);
  **HGD** ch. 4 "Proximity drawings"; **HGT** "Visibility Graphs";
  **Spinrad** "Visibility graphs", "Intersection and containment
  representations"; **S-gen** section 5; **S-span** 13.1; **TopicsAGT**
  "Covering geometric domains".
- Survey labels: no label.
##### 59. Graph operators, products and algebraic structure
- Scope: building graphs from graphs, and the algebra of the results.
- Canonical problems: products and their factorisation; recognising
  hypercubes, partial cubes and median graphs; contraction and minors as
  operations; Cayley graphs; retracts.
- Landmark algorithms: none read today.
- Complexity status of the main problems: not classified on the pages read.
- Sources that give it a chapter or a part: **HIK** "Strong Product",
  "Median Graphs", "Recognizing Hypercubes and Partial Cubes", "Products
  of Digraphs"; **HN** ch. 2 "Products and Retracts"; **BJG-C**
  "Digraphs Products"; **HGT** "Cayley Graphs", "Voltage Graphs";
  **HGTCOA** "Cayley Graphs", "Introduction to Interconnection
  Networks"; **Diestel** 1.7; **BLS** ch. 11.
- Survey labels: F19.
##### 60. Computational complexity of graph problems
- Scope: which graph problems are intractable, how well they can be
  approximated, and conditional lower bounds for the tractable ones.
- Canonical problems: NP-completeness reductions among graph problems;
  hardness of approximation; W-hardness; lower bounds under the
  exponential time hypothesis; conditional lower bounds for dynamic
  problems.
- Landmark algorithms: not an algorithm family.
- Complexity status of the main problems: this area is the
  classification itself; **CK** catalogues it for optimisation problems
  and **ISGCI** per graph class.
- Sources that give it a chapter or a part: **KT** ch. 8; **CLRS** ch.
  34; **Erickson** ch. 12; **KV** "NP-Completeness"; **CCPS** "NP and
  NP-Completeness"; **BM** "Complexity of Algorithms"; **BJG**
  "Algorithms and Their Complexity"; **Cygan** ch. 13 to 15; **WS** ch.
  16; **Lewis** "Problem Complexity"; **ArcRouting** ch. 2; **S-dyn**
  section 2.
- Survey labels: no label (it decides what each family can promise, for
  example exact against heuristic).

#### Areas the general textbooks treat as core

One line per area; the sources named are general algorithms,
combinatorial optimisation or graph theory texts that give the area a
chapter.

- 1 Graph representations and supporting data structures: **SW** 4.1,
  **MS**, **Tarjan**, **LEDA**.
- 3 Traversal and search: **CLRS** ch. 22, **Erickson** ch. 5 and 6,
  **KT** ch. 3, **SW** 4.1 and 4.2, **MS**.
- 4 Connectivity structure of undirected graphs: **SW** 4.1, **Diestel**
  ch. 3, **BM**, **Jungnickel**.
- 5 Digraph structure: **KT** 3.5, **SW** 4.2, **Erickson** ch. 6, **BJG**.
- 6 Acyclic digraphs and orderings: **KT** 3.6, **SW** 4.2 and 4.4.
- 7 Trees and tree algorithms: **Tarjan** ch. 5, **Even**, **BM**, **Diestel** 1.5.
- 8 Minimum spanning trees: **CLRS** ch. 23, **Erickson** ch. 7, **KT**
  ch. 4, **SW** 4.3, **KV**, **AMO** ch. 13.
- 8a Arborescences and tree packing: **KT** 4.9, **KV**, **Schrijver** ch. 51 to 53.
- 9 Single-source shortest paths: **CLRS** ch. 24, **Erickson** ch. 8,
  **KT**, **SW** 4.4, **AMO** ch. 4 and 5, **KV**.
- 10 All-pairs shortest paths: **CLRS** ch. 25, **Erickson** ch. 9.
- 13 Maximum flow and minimum s–t cut: **CLRS** ch. 26, **Erickson** ch.
  10 and 11, **KT** ch. 7, **SW** 6.4, **AMO**, **KV**, **Diestel** ch. 6.
- 14 Minimum-cost flow: **AMO** ch. 9 to 11, **KV**, **CCPS**,
  **Schrijver** ch. 12, **Jungnickel**.
- 15 Multicommodity flows and disjoint paths: **KV**, **AMO** ch. 17,
  **Schrijver** part VII, **Diestel** ch. 3.
- 16 Global minimum cut and higher connectivity: **KT** 13.2,
  **Diestel** ch. 3, **BM**, **Schrijver** ch. 15.
- 17 Bipartite matching and assignment: **CLRS** 4th ed., **KT** ch. 7,
  **Diestel** 2.1, **KV**, **AMO** ch. 12.
- 18 Non-bipartite and weighted matching: **KV**, **CCPS**,
  **Schrijver** part III, **BM**, **Jungnickel**.
- 20 Matroids and submodular functions: **KV**, **CCPS**, **Schrijver**
  part IV, **Jungnickel**, **Erickson** note E.
- 21 Eulerian tours and postman problems: **Diestel** 1.8, **Schrijver** ch. 29, **KV**.
- 22 Hamiltonian cycles and TSP: **KV**, **CCPS**, **Jungnickel**,
  **Diestel** ch. 10, **BM**, **KT** 8.6.
- 24 Planarity testing and embedding: **Diestel** ch. 4, **BM**,
  **Even** (two chapters).
- 27 Vertex colouring: **Diestel** ch. 5, **BM**, **Jungnickel**, **KT** 8.8.
- 28 Edge colouring: **Diestel** 5.3, **BM**, **Schrijver** ch. 20 and 28.
- 29 Cliques, independent sets, vertex cover: **BM**, **KT** ch. 8 and
  10, **Schrijver** ch. 64, **Valiente**.
- 37 Approximation algorithms: **CLRS** ch. 35, **KT** ch. 11, **KV**.
- 60 Computational complexity of graph problems: **CLRS** ch. 34, **KT**
  ch. 8, **Erickson** ch. 12, **KV**, **BM**.

#### Specialised areas with mature practical algorithms

One line per area; the placement rests on a survey or monograph that
reports implementations, experiments or linear-time methods.

- 2 Succinct, compressed and implicit representations: **S-compress**, **Spinrad**.
- 11 Route planning and constrained paths: **S-route** (section 3.1
  "Experimental Results").
- 12 Distance oracles, labellings and spanners: **S-span** (section 14
  "Applications"), **S-route** 2.5; the extremal size bounds are theory.
- 19 Stable matching: **Manlove**.
- 23 Cycle bases and feedback sets: applications listed on the cycle
  basis page `[secondary]`; **Repo** entry.
- 31 Dense subgraphs and cores: **S-dense**, **AW**; linear-time core decomposition.
- 32 Graph classes and recognition: **Golumbic**, **BLS** appendix A,
  **ISGCI** (linear-time recognition for the common classes).
- 33 Optimisation on restricted classes: **Golumbic**, **Spinrad**; the
  general perfect-graph method through the ellipsoid method is theory.
- 34 Modular and split decomposition: **S-md** (linear time).
- 38 Network design: **KV**, **Repo** "Steiner Tree".
- 39 Cut problems and partitioning: **S-part** (section 9 on
  implementation and benchmarking).
- 40 Vertex ordering and linear layout: **Repo** "Bandwidth Reduction".
- 41 Graph isomorphism: **S-gi** (nauty, Traces and their competitors).
- 42 Subgraph isomorphism and homomorphisms: solver lineage on the
  subgraph isomorphism page `[secondary]`; **AW**.
- 43 Graph similarity: **Riesen**, **S-kernel** (benchmarks).
- 44 Enumeration and counting: **S-enum**, **S-count** (implementations listed).
- 45 Random graphs and generators: **S-gen**.
- 46 Centrality and link analysis: **BE** (a chapter on algorithms).
- 47 Community detection: **S-comm** (section XV "Testing Algorithms").
- 48 Network statistics and link prediction: **Newman**, **S-link**.
- 49 Spectral methods and random walks: **BE**, **S-part** 4.2.
- 50 Dynamic graph algorithms: **S-dyn** (experimental subsections 3.9.2 to 3.9.4).
- 51 Temporal graphs: **S-route** (time-dependent routing); **S-temp**
  is the theoretical side.
- 53 Parallel, distributed and external-memory algorithms: **S-par**, **MSS**.
- 54 Graph drawing: **HGD**, **KW**.
- 55 Processes and games on networks: **Newman** (four chapters).
- 56 Graph mining and querying: **AW**.
- 57 Generalised graph models: **ArcRouting**, **S-multi**.
- 58 Geometric and proximity graphs: **NS**.

#### Areas that are mainly theoretical

One line per area; the placement rests on sources whose results are
asymptotic or existential.

- 25 Optimisation algorithms on planar graphs: **KM** (separators and
  planar flows have practical uses; the approximation schemes of ch. 13
  to 18 are asymptotic).
- 26 Graphs on surfaces, genus, crossing numbers: **HGT** "Topological
  Graph Theory", **Schrijver** ch. 76.
- 30 Domination, covering and packing: **HHH** (most chapter titles
  concern bounds and structure, one concerns complexity and algorithms);
  the greedy approximation is the practical part.
- 35 Treewidth, width parameters and minors: **Diestel** ch. 12,
  **Cygan**; the exact algorithms carry 2^O(k³) or 2^O(k²) factors.
- 36 Parameterized and exact exponential algorithms: **Cygan**, **Kernel**, **FK**.
- 52 Streaming, sublinear and property testing: **Goldreich**.
- 59 Graph operators, products and algebraic structure: **HIK**, **HN**.
- Outside the taxonomy, as non-algorithmic theory: extremal, Ramsey,
  probabilistic and infinite graph theory (**Diestel** ch. 7 to 9;
  **BM** "The Probabilistic Method"; **Bollobás** "Extremal Problems",
  "Ramsey Theory"; **HGT** "Analytic Graph Theory").

#### Label gaps

Areas with no label, each with a proposed label:

- Area 12, distance-preserving structures. Proposed `F29 Spanners,
  distance oracles and labellings`. F02 reaches it only through
  "speed-up techniques", and F21 does not cover spectral sparsifiers by
  name.
- Area 20, matroids and submodular functions. Proposed `F30 Matroid and
  submodular optimisation`. Five combinatorial optimisation texts give
  it a part or a chapter.
- Area 36, parameterized and exact exponential algorithms. Proposed `F31
  Parameterized and exact algorithms for hard problems`. F23 names
  approximation only; F18 covers computing a decomposition but not the
  algorithms that run on one.
- Area 40, vertex ordering. Proposed `F32 Vertex orderings and linear
  layouts` (bandwidth, linear arrangement, cutwidth, fill-in).
- Area 45, random graph models. Proposed `F33 Random models and
  generators` as a family, since three sources give it whole chapters or
  a whole book.
- Area 53, models of computation. Proposed `F34 Parallel, distributed
  and external-memory variants`, recorded as a variant of another
  family, not as a family of problems.
- Area 55, processes and games. Proposed `F35 Processes on networks`
  (percolation, epidemics, diffusion, search, pursuit and evasion).
- Area 56, mining and querying. Proposed `F36 Graph mining and query
  processing` (frequent subgraphs, indexing, reachability indexes,
  keyword search).
- Area 58, geometric graphs. Proposed `F37 Geometric and proximity graphs`.
- Areas 1, 2 and 57 (representations, succinct representations,
  generalised models) have no label because this survey records them in
  the inventory template; succinct and implicit representations deserve
  a line there, and a model such as a mixed, bidirected or multilayer
  graph changes which algorithms exist.
- Area 60 (complexity) needs no label, but each family's inventory
  should say whether a library offers exact, approximate or heuristic
  methods for its NP-hard members.

Labels that blur areas the field keeps apart, each with a proposed split:

- F03 holds four things: components of undirected graphs (area 4),
  digraph reachability structure with dominators (area 5), higher
  connectivity with cut structure and augmentation (area 16), and the
  union-find data structure (area 1). Proposed `F03a Components and low
  connectivity`, `F03b Reachability, closure and dominators`, `F03c Edge
  and vertex connectivity, cut trees, augmentation`.
- F05 and F03 share area 16: global minimum cut and Gomory–Hu trees are
  listed under F05, k-connectivity under F03.
- F07 holds three literatures: Eulerian tours and arc routing (area 21),
  Hamiltonian cycles and TSP (area 22), and cycle space, enumeration and
  feedback sets (area 23). Proposed `F07a`, `F07b`, `F07c` in that
  order. TSP also appears in F23, so one problem has two labels.
- F04 and F23 both name Steiner problems; network design beyond Steiner
  trees (survivable networks, facility location, area 38) has no label.
  Proposed `F38 Network design`.
- F11 puts k-cores with cliques and domination; densest subgraph and
  clique relaxations (area 31) are unnamed. Proposed `F11a Cliques,
  independent sets, covers`, `F11b Domination`, `F11c Cores and dense
  subgraphs`.
- F12 names planarity tests and separators but not the planar versions
  of shortest paths, flows and approximation schemes (area 25), nor
  genus and crossing number (area 26). Proposed `F12a Planarity and
  embedding`, `F12b Algorithms on embedded graphs`.
- F13 mixes exact isomorphism (area 41), pattern matching and
  homomorphisms (area 42) and graded similarity (area 43). Proposed
  `F13a`, `F13b`, `F13c`; graph kernels belong to the last.
- F15 does not name blockmodels or role assignment, which **BE** gives
  separate chapters.
- F17 names recognition only; optimisation restricted to a class (area 33)
  is a separate body of algorithms. Proposed `F17b Algorithms on
  restricted classes`.
- F22 and F23 split the cut problems: balanced partitioning in F22,
  maximum cut in F23, multiway cut, multicut and sparsest cut in
  neither.
- F24 holds three unrelated things: dynamic data structures (area 50),
  temporal graphs as a model (area 51) and streaming as a model of
  computation (area 52). Proposed `F24a Dynamic`, `F24b Temporal`, `F24c
  Streaming, sublinear and property testing`.
- F02 does not separate time-dependent, multi-criteria and constrained
  paths (area 11) from classical shortest paths. Proposed `F02b Route
  planning and constrained paths`.
- F06 lists stable matching as one member; **Manlove** shows it is a
  field of its own (area 19). Proposed `F06b Matching under
  preferences`.
- F16 and F20 are both covered by one area in the network-science
  sources (area 48); the labels are fine, the boundary with F14 is the
  one to watch.

#### Could not check

- Cormen et al., 4th edition: the MIT Press page returned HTTP 403 and
  the Penguin Random House page shows no contents; the chapter list used
  is the 2nd edition's, plus the publisher's statement of the new
  4th-edition chapters.
- West, "Introduction to Graph Theory": the author's page links the
  contents only as a PostScript file, which was not read; not used.
- Spielman, "Spectral and Algebraic Graph Theory": the author's page
  failed with a certificate error; not used.
- Barabási, "Network Science": the book site rendered no chapter list; not used.
- Godsil and Royle, "Algebraic Graph Theory": Crossref holds no chapter
  records; not used.
- Garey and Johnson's catalogue: no official online contents; the
  Crescenzi–Kann compendium stands in for it.
- "Encyclopedia of Algorithms", Even's and Tarjan's section-level
  contents, and the section titles of the Williamson–Shmoys, Korte–Vygen
  and Bondy–Murty chapters: not opened (chapter titles only).
- "Handbook of Graph Theory": Crossref gave the chapter and section
  titles but no publication year for the edition.
- "Handbook of Product Graphs": Crossref holds only eight of its chapters.
- Schrijver's contents file was read by text extraction; chapter titles
  6 to 83 were recovered, a few with broken hyphenation.
- Surveys named for this taxonomy and not opened on the date checked, so
  not used: graph streaming (McGregor), treewidth (Bodlaender), distance
  oracles (Sommer), graph edit distance (Gao et al.), external memory
  (Vitter). The areas concerned rest on other sources and carry "none
  read today" where no bound was seen.
- Second halves of four long surveys (Hanauer et al. from section 3.10,
  Bast et al. from section 4.2, Penschuck et al. from section 7, Ahmed
  et al. appendix) were not read.
- Bounds that could not be read reliably from a rendered page: the
  sparse-graph bound of Hopcroft–Karp (the square root was lost in
  extraction; only the dense-graph form is used) and the exact
  Baswana–Sen running time (only "linear for fixed k" is used).

### Field taxonomy: hypergraph theory and algorithms

Date checked: 2026-12-24. Derived from the literature, not from
software. Every statement below comes from a page opened on the date
checked; the "What was read today" column says how much of each source
was read. Markers: `[secondary]` = the claim rests on a
machine-generated summary (Semantic Scholar "TLDR"), a search-result
summary or an encyclopaedia page, because the primary text could not be
opened; `[unverified]` = believed but not seen today; `[inference]` =
follows from definitions read today but is not stated by a source.

How sources were read: **P** = publisher or arXiv abstract page; **FT** =
full text (ar5iv/arXiv HTML rendering, first 100 000 characters, or a
PDF converted to text); **OA** = abstract in the OpenAlex record of the
DOI; **S2** = abstract in the Semantic Scholar record of the DOI;
**TLDR** = only Semantic Scholar's machine summary was available (all
claims from it are marked `[secondary]`); **CR** = Crossref record.

#### Sources consulted

| Source | Kind | What was read today | Link |
|---|---|---|---|
| Berge, *Hypergraphs: Combinatorics of Finite Sets* (North-Holland Mathematical Library vol. 45) | monograph | full table of contents (5 chapters, sections, appendix) on the publisher's page | [Elsevier](https://shop.elsevier.com/books/hypergraphs/berge/978-0-444-87489-4) |
| Bretto, *Hypergraph Theory: An Introduction* (Springer, 2013) | monograph | chapter titles 1 to 7 (CR); Springer's own pages returned HTTP 503 | [ch. 1](https://doi.org/10.1007/978-3-319-00080-0_1), [ch. 5](https://doi.org/10.1007/978-3-319-00080-0_5), [ch. 6](https://doi.org/10.1007/978-3-319-00080-0_6) |
| Voloshin, *Coloring Mixed Hypergraphs: Theory, Algorithms and Applications* (AMS, 2002) | monograph | chapter list (OA) | [doi](https://doi.org/10.1090/fim/017) |
| Ouvrard, "Hypergraphs: an introduction and review" (2020) | review | FT: section list, comparison of definitions, basic notions | [arXiv:2002.05014](https://arxiv.org/abs/2002.05014) |
| Bahmanian and Šajna, "Hypergraphs: connection and separation" (2015) | paper | FT: definitions, walks, cut vertices/edges, blocks | [arXiv:1504.04274](https://arxiv.org/abs/1504.04274) |
| Bahmanian and Šajna, "Eulerian properties of hypergraphs" (2016); Lonc and Naroski, "On tours that contain all edges of a hypergraph" (2010) | papers | P, OA abstracts | [arXiv:1608.01040](https://arxiv.org/abs/1608.01040), [doi](https://doi.org/10.37236/416) |
| Aksoy, Joslyn, Ortiz Marrero, Praggastis, Purvine, "Hypernetwork science via high-order hypergraph walks" (2020) | paper | FT (first 100k chars): definitions, s-walks, s-measures, lossiness of line graphs | [arXiv:1906.11295](https://arxiv.org/abs/1906.11295) |
| Brault-Baron, "Hypergraph acyclicity revisited" (2014) | paper | P abstract; FT (first 100k chars): definitions, characterisations, closure, complexity | [arXiv:1403.7076](https://arxiv.org/abs/1403.7076) |
| Gallo, Longo, Pallottino, Nguyen, "Directed hypergraphs and applications" (Discrete Appl. Math. 42, 1993) | landmark paper | S2 abstract; FT of the authors' revised manuscript (Oct. 1992): definitions, theorems, complexity bounds, section list | [doi](https://doi.org/10.1016/0166-218X%2893%2990045-P), [manuscript](https://static.aminer.org/pdf/PDF/000/836/884/directed_hypergraphs_and_applications.pdf) |
| Directed hypergraphs, abstracts read: Ausiello, D'Atri, Saccà (1983, 1986); Ausiello, Giaccio, Italiano, Nanni, "Optimal traversal of directed hypergraphs"; Nielsen, Andersen, Pretolani (2005); Ritz, Avent, Murali (2017); Krieger and Kececioglu (2023); Allamigeon (2014); Klamt, Haus, Theis (2009) | papers | OA / S2 / P abstracts | [ADS83](https://doi.org/10.1145/2157.322404), [ADS86](https://doi.org/10.1137/0215029), [AGIN](https://api.openalex.org/works?filter=title.search:Optimal%20Traversal%20of%20Directed%20Hypergraphs), [NAP05](https://doi.org/10.1016/j.cor.2003.11.014), [RAM17](https://doi.org/10.1109/TCBB.2015.2459681), [KK23](https://doi.org/10.1089/cmb.2023.0242), [arXiv:1112.1444](https://arxiv.org/abs/1112.1444), [KHT09](https://doi.org/10.1371/journal.pcbi.1000385) |
| Directed hypergraphs, machine summary only: Ausiello and Laura survey (2017); Ausiello, Franciosa, Frigioni (2001); Ausiello, Italiano, Nanni (1990); Thakur and Tripathi (2009); Alimonti, Feuerstein, Laura, Nanni (2011); Bérczi and Bérczi-Kovács (2017); Cambini, Gallo, Scutellà (1997); Ramalingam and Reps (1996) | survey, papers | TLDR only; publisher pages returned HTTP 403 | [AL17](https://doi.org/10.1016/j.tcs.2016.03.016), [AFF01](https://doi.org/10.1007/3-540-45446-2_20), [AIN90](https://doi.org/10.1016/0304-3975%2890%2990030-L), [TT09](https://doi.org/10.1016/j.tcs.2009.02.038), [AFLN11](https://doi.org/10.1016/j.tcs.2010.09.030), [BB17](https://doi.org/10.1016/j.ipl.2017.07.013), [CGS97](https://doi.org/10.1007/BF02614371), [RR96](https://doi.org/10.1006/jagm.1996.0046) |
| Gainer-Dewar and Vera-Licona, "The minimal hitting set generation problem: algorithms and computation" (2016) | survey with experiments | P abstract; FT (first 100k chars): cognate problems, complexity, algorithm families | [arXiv:1601.02939](https://arxiv.org/abs/1601.02939) |
| Dualization: Eiter and Gottlob (1995); Eiter, Gottlob, Makino (2002/2003); Eiter, Makino, Gottlob survey (2008); Murakami and Uno (2011); Kavvadias and Stavropoulos (2005) | papers, survey | OA / S2 / P abstracts | [EG95](https://doi.org/10.1137/S0097539793250299), [arXiv:cs/0204009](https://arxiv.org/abs/cs/0204009), [EMG08](https://doi.org/10.1016/j.dam.2007.04.017), [arXiv:1102.3813](https://arxiv.org/abs/1102.3813), [KS05](https://doi.org/10.7155/jgaa.00107) |
| Dualization, machine summary only: Fredman and Khachiyan (1996); Elbassioni (2008); Johnson, Yannakakis, Papadimitriou (1988) | papers | TLDR only | [FK96](https://doi.org/10.1006/jagm.1996.0062), [E08](https://doi.org/10.1016/j.dam.2007.05.030), [JYP88](https://doi.org/10.1016/0020-0190%2888%2990065-8) |
| Acyclicity classics: Fagin (1983); Beeri, Fagin, Maier, Yannakakis (1983); Tarjan and Yannakakis (1984); Yannakakis (VLDB 1981); Jégou and Ndiaye (2009) | landmark papers | OA / S2 abstracts | [F83](https://doi.org/10.1145/2402.322390), [BFMY83](https://doi.org/10.1145/2402.322389), [TY84](https://doi.org/10.1137/0213035), [Y81](https://api.openalex.org/works?filter=title.search:Algorithms%20for%20acyclic%20database%20schemes), [JN09](https://doi.org/10.1016/j.disc.2009.06.035) |
| Width: Gottlob, Leone, Scarcello (1999/2002); Gottlob, Lanzinger, Pichler, Razgon (2020/21); Fischl, Gottlob, Pichler (2016); Grohe and Marx (SODA 2006); Marx (STOC 2010); Adler, Gottlob, Grohe (2007); Gottlob, Greco, Leone, Scarcello (PODS 2016); Fischl, Gottlob, Longo, Pichler (2018) | papers, survey | P / OA / S2 abstracts | [arXiv:cs/9812022](https://arxiv.org/abs/cs/9812022), [arXiv:2002.05239](https://arxiv.org/abs/2002.05239), [arXiv:1611.01090](https://arxiv.org/abs/1611.01090), [arXiv:1711.04506](https://arxiv.org/abs/1711.04506), [arXiv:0911.0801](https://arxiv.org/abs/0911.0801), [AGG07](https://doi.org/10.1016/j.ejc.2007.04.013), [GGLS16](https://doi.org/10.1145/2902251.2902309), [arXiv:1811.08181](https://arxiv.org/abs/1811.08181) |
| Width-based algorithms: Atserias, Grohe, Marx (FOCS 2008); Ngo, Porat, Ré, Rudra (2012); Brault-Baron, Capelli, Mengel (2014) | papers | P abstracts | [arXiv:1711.03860](https://arxiv.org/abs/1711.03860), [arXiv:1203.1952](https://arxiv.org/abs/1203.1952), [arXiv:1405.6043](https://arxiv.org/abs/1405.6043) |
| Çatalyürek, Devine, Faraj, Gottesbüren, Heuer, Meyerhenke, Sanders, Schlag, Schulz, Seemaier, Wagner, "More recent advances in (hyper)graph partitioning" (2022); Buluç, Meyerhenke, Safro, Sanders, Schulz, "Recent advances in graph partitioning" (2013) | surveys | P abstracts; FT of the 2022 survey (first 100k chars): section list, problem definition, techniques | [arXiv:2205.13202](https://arxiv.org/abs/2205.13202), [arXiv:1311.3144](https://arxiv.org/abs/1311.3144) |
| Partitioning classics: Fiduccia and Mattheyses (1982); Karypis, Aggarwal, Kumar, Shekhar (1999); Çatalyürek and Aykanat (1999); Zien, Schlag, Chan (1999); Alpert and Kahng survey (1995, TLDR only) | papers | OA abstracts | [FM82](https://doi.org/10.1109/DAC.1982.1585498), [KAKS99](https://doi.org/10.1109/92.748202), [CA99](https://doi.org/10.1109/71.780863), [ZSC99](https://doi.org/10.1109/43.784130), [AK95](https://doi.org/10.1016/0167-9260%2895%2900008-4) |
| Minimum cuts: Lawler (1973); Klimmek and Wagner (1996); Chekuri and Xu (2016); Ghaffari, Karger, Panigrahi (SODA 2017); Chandrasekaran and Chekuri (2020); Beideman, Chandrasekaran, Mukhopadhyay, Nanongkai (2020) | papers | OA / P abstracts | [L73](https://doi.org/10.1002/net.3230030306), [KW96](https://doi.org/10.17169/refubium-23083), [arXiv:1607.08682](https://arxiv.org/abs/1607.08682), [GKP17](https://doi.org/10.1137/1.9781611974782.71), [arXiv:2009.12442](https://arxiv.org/abs/2009.12442), [arXiv:2011.08097](https://arxiv.org/abs/2011.08097) |
| Minimum cuts, machine summary only: Queyranne (1998); Mak and Wong (2000); Ihler, Wagner, Wagner (1993); Chandrasekaran, Xu, Yu (2019) | papers | TLDR only | [Q98](https://doi.org/10.1007/BF01585863), [MW00](https://doi.org/10.1016/S0167-9260%2800%2900008-0), [IWW93](https://doi.org/10.1016/0020-0190%2893%2990115-P), [CXY19](https://doi.org/10.1007/s10107-019-01443-7) |
| Sparsification and generalised cuts: Kogan and Krauthgamer (2015); Chen, Khanna, Nagda (2020); Soma and Yoshida (2018); Kapralov, Krauthgamer, Tardos, Yoshida (2021); Veldt, Benson, Kleinberg (2020); Li and Milenkovic (2018) | papers | P abstracts | [arXiv:1409.2391](https://arxiv.org/abs/1409.2391), [arXiv:2009.04992](https://arxiv.org/abs/2009.04992), [arXiv:1807.04974](https://arxiv.org/abs/1807.04974), [arXiv:2106.02353](https://arxiv.org/abs/2106.02353), [arXiv:2001.02817](https://arxiv.org/abs/2001.02817), [arXiv:1803.03833](https://arxiv.org/abs/1803.03833) |
| Packing and covering: Hurkens and Schrijver (1989); Cygan (2013); Aharoni and Haxell (2000); Feige (1998); Dinur and Steurer (2013); Dinur, Guruswami, Khot, Regev (2003); Keevash, Knox, Mycroft (2013) | papers | OA / P abstracts | [HS89](https://doi.org/10.1137/0402008), [arXiv:1304.1424](https://arxiv.org/abs/1304.1424), [AH00](https://doi.org/10.1002/1097-0118%28200010%2935:2%3C83::AID-JGT2%3E3.0.CO;2-V), [F98](https://doi.org/10.1145/285055.285059), [arXiv:1305.1979](https://arxiv.org/abs/1305.1979), [arXiv:cs/0304026](https://arxiv.org/abs/cs/0304026), [arXiv:1307.2608](https://arxiv.org/abs/1307.2608) |
| Packing and covering, machine summary only: Hazan, Safra, Schwartz (2006); Füredi (1988); Lovász (1975); Halldórsson and Losievskaja (2009) | papers | TLDR only | [HSS06](https://doi.org/10.1007/s00037-006-0205-6), [Fü88](https://doi.org/10.1007/BF01864160), [L75](https://doi.org/10.1016/0012-365X%2875%2990058-8), [HL09](https://doi.org/10.1016/j.dam.2008.11.013) |
| Colouring and independence: Radhakrishnan and Srinivasan (2000); Kang, Kelly, Kühn, Methuku, Osthus (2021); Harris (2019); Krivelevich and Sudakov (2003, TLDR only) | papers | OA / P abstracts | [RS00](https://doi.org/10.1002/%28SICI%291098-2418%28200001%2916:1%3C4::AID-RSA2%3E3.0.CO;2-2), [arXiv:2101.04698](https://arxiv.org/abs/2101.04698), [arXiv:1609.06156](https://arxiv.org/abs/1609.06156), [KS03](https://doi.org/10.1016/S0196-6774%2803%2900077-4) |
| Hypergraph classes: Dourado, Protti, Szwarcfiter, dynamic survey DS17 (2009); Hoffman, Kolen, Sakarovitch (1985); Lubiw (1987); Brandstädt, Dragan, Chepoi, Voloshin (1998); Berge (1972, TLDR only); Conforti, Cornuéjols, Rao (1999, TLDR only) | survey, papers | P / OA abstracts; FT of DS17 (PDF as text): Helly recognition algorithm and complexity table | [DS17](https://doi.org/10.37236/38), [HKS85](https://doi.org/10.1137/0606070), [Lu87](https://doi.org/10.1137/0216057), [BDCV98](https://doi.org/10.1137/S0895480193253415), [B72](https://doi.org/10.1007/BF01584535), [CCR99](https://doi.org/10.1006/jctb.1999.1932) |
| Spectral theory: Zhou, Huang, Schölkopf (NIPS 2006); Agarwal, Branson, Belongie (ICML 2006); Rodríguez (2002); Louis (2014); Chan, Louis, Tang, Zhang (2016); Hein, Setzer, Jost, Rangapuram (2013); Cooper and Dutle (2011); Hillar and Lim (2009); Bolla (1993, TLDR only); Qi (2005, TLDR only) | papers | OA / P abstracts | [ZHS06](https://doi.org/10.7551/mitpress/7503.003.0205), [ABB06](https://doi.org/10.1145/1143844.1143847), [R02](https://doi.org/10.1080/03081080290011692), [arXiv:1408.2425](https://arxiv.org/abs/1408.2425), [arXiv:1605.01483](https://arxiv.org/abs/1605.01483), [arXiv:1312.5179](https://arxiv.org/abs/1312.5179), [arXiv:1106.4856](https://arxiv.org/abs/1106.4856), [arXiv:0911.1393](https://arxiv.org/abs/0911.1393), [Bo93](https://doi.org/10.1016/0012-365X%2893%2990322-K), [Qi05](https://doi.org/10.1016/j.jsc.2005.05.007) |
| Random walks: Chitra and Raphael (2019); Carletti, Battiston, Cencetti, Fanelli (2020); Mulas, Kuehn, Böhle, Jost (2021); Jost and Mulas (2019) | papers | P abstracts | [arXiv:1905.08287](https://arxiv.org/abs/1905.08287), [arXiv:1911.06523](https://arxiv.org/abs/1911.06523), [arXiv:2106.11663](https://arxiv.org/abs/2106.11663), [arXiv:1804.01474](https://arxiv.org/abs/1804.01474) |
| Battiston, Cencetti, Iacopini, Latora, Lucas, Patania, Young, Petri, "Networks beyond pairwise interactions: structure and dynamics" (Phys. Rep. 2020) | review | P abstract; FT (first 100k of 378k chars): sections II and III, headings of IV | [arXiv:2006.01764](https://arxiv.org/abs/2006.01764) |
| Bick, Gross, Harrington, Schaub, "What are higher-order networks?" (SIAM Review 2023) | survey | P abstract; FT (first 100k chars): definitions, sections 1 to 4.1 | [arXiv:2104.11329](https://arxiv.org/abs/2104.11329) |
| Torres, Blevins, Bassett, Eliassi-Rad (2020); Joslyn et al., "Hypernetwork science" (2020) | reviews | P abstracts | [arXiv:2006.02870](https://arxiv.org/abs/2006.02870), [arXiv:2003.11782](https://arxiv.org/abs/2003.11782) |
| Lee, Bu, Eliassi-Rad, Shin, "A survey on hypergraph mining: patterns, tools, and generators" (2024/25) | survey | P abstract; FT (arXiv HTML v2, first 200k of 231k chars): definitions, tools, patterns, generators | [arXiv:2401.08878](https://arxiv.org/abs/2401.08878) |
| Network-science papers: Chodrow (2019); Chodrow, Veldt, Benson (2021); Kamiński et al. (2018); Ghoshdastidar and Dukkipati (2017); Benson (2018); Tudisco and Higham (2021); Estrada and Rodríguez-Velázquez (2006); Gallagher and Goldberg (2013); Lee, Ko, Shin (2020); Lotito et al. (2022); Arafat et al. (2023); Bu, Lee, Shin (2023); Hu, Wu, Chan (2017); Benson et al. (2018); Landry and Restrepo (2022); Landry, Young, Eikmeier (2024); LaRock and Lambiotte (2023); Cencetti et al. (2020); Ghoshal et al. (2009); Do et al. (2020); Iacopini et al. (2019); de Arruda et al. (2020); Liu et al. (2022); Bonacich et al. (2004, TLDR only) | papers | P / OA / S2 abstracts | [1902.09302](https://arxiv.org/abs/1902.09302), [2101.09611](https://arxiv.org/abs/2101.09611), [1810.04816](https://arxiv.org/abs/1810.04816), [1505.01582](https://arxiv.org/abs/1505.01582), [1807.09644](https://arxiv.org/abs/1807.09644), [2101.06215](https://arxiv.org/abs/2101.06215), [ER06](https://doi.org/10.1016/j.physa.2005.12.002), [GG13](https://doi.org/10.1145/2506583.2506635), [2003.01853](https://arxiv.org/abs/2003.01853), [2108.03192](https://arxiv.org/abs/2108.03192), [2301.06426](https://arxiv.org/abs/2301.06426), [2301.08440](https://arxiv.org/abs/2301.08440), [HWC17](https://doi.org/10.1145/3132847.3132907), [1802.06916](https://arxiv.org/abs/1802.06916), [2109.01099](https://arxiv.org/abs/2109.01099), [2308.13918](https://arxiv.org/abs/2308.13918), [2307.04613](https://arxiv.org/abs/2307.04613), [2010.03404](https://arxiv.org/abs/2010.03404), [0903.0419](https://arxiv.org/abs/0903.0419), [2006.07060](https://arxiv.org/abs/2006.07060), [1810.07031](https://arxiv.org/abs/1810.07031), [1909.11154](https://arxiv.org/abs/1909.11154), [2201.11326](https://arxiv.org/abs/2201.11326), [BHJ04](https://doi.org/10.1016/j.socnet.2004.01.001) |
| Hypergraph learning: Feng et al. (2018); Antelmi et al. survey (2023); Gao et al. (2020) | papers, survey | P / OA abstracts | [arXiv:1809.09401](https://arxiv.org/abs/1809.09401), [ACPSS23](https://doi.org/10.1145/3605776), [G20](https://doi.org/10.1109/TPAMI.2020.3039374) |
| Isomorphism: Luks (STOC 1999); Arvind, Das, Köbler, Toda (2015); Neuen (2020/22) | papers | OA / P abstracts | [Lu99](https://doi.org/10.1145/301250.301427), [ADKT15](https://doi.org/10.1007/s00453-013-9787-y), [arXiv:2002.06997](https://arxiv.org/abs/2002.06997) |
| Hellmuth, Ostermeier, Stadler, "A survey on hypergraph products" (2012) and its erratum (2017) | survey | S2 / P abstract | [doi](https://doi.org/10.1007/s11786-012-0109-6), [arXiv:1705.06037](https://arxiv.org/abs/1705.06037) |
| Hamiltonicity: Kühn and Osthus (ICM 2014); Garbe and Mycroft (2016) | survey, paper | P abstracts; FT of Kühn and Osthus §5 (cycle definitions, Dirac-type results) | [arXiv:1402.4268](https://arxiv.org/abs/1402.4268), [arXiv:1609.03101](https://arxiv.org/abs/1609.03101) |
| Connectivity structures: Warme (thesis, 1998); Frank, Király, Kriesell (2003, TLDR only); Bang-Jensen and Jackson (1999, TLDR only); Szigeti (1999, TLDR only); Polzin and Vahdati Daneshmand (2003, TLDR only) | thesis, papers | OA abstract; TLDR | [W98](https://doi.org/10.18130/v3zg4b), [FKK03](https://doi.org/10.1016/S0166-218X%2802%2900463-8), [BJJ99](https://doi.org/10.1007/s101070050033), [Sz99](https://doi.org/10.1007/s101070050036), [PD03](https://doi.org/10.1016/S0167-6377%2802%2900185-2) |
| Extremal and probabilistic theory: Keevash, "Hypergraph Turán problems" (2011); Saxton and Thomason (2012); Balogh, Morris, Samotij (2012); Gowers (2007); Conlon, Fox, Sudakov (2008); Keevash, "The existence of designs" (2014); Schmidt and Shamir (1985, TLDR only) | survey, papers | OA / P abstracts | [K11](https://doi.org/10.1017/CBO9781139004114.004), [1204.6595](https://arxiv.org/abs/1204.6595), [1204.6530](https://arxiv.org/abs/1204.6530), [0710.3032](https://arxiv.org/abs/0710.3032), [0808.3760](https://arxiv.org/abs/0808.3760), [1401.3665](https://arxiv.org/abs/1401.3665), [SS85](https://doi.org/10.1007/BF02579445) |
| Deza, Levin, Meesum, Onn, "Hypergraphic degree sequences are hard" (2019) | paper | P abstract | [arXiv:1901.02272](https://arxiv.org/abs/1901.02272) |
| Drawing: Fischer, Frings, Keim, Seebacher (IEEE VIS 2021); Alsallakh et al. (2016); Johnson and Pollak (1987); Mäkinen (1990); Buchin et al. (2011); Kaufmann, van Kreveld, Speckmann (2009, TLDR only); Brandes et al. (2012, TLDR only) | surveys, papers | P / OA abstracts; FT of Fischer et al. (categories, counts, limits) | [arXiv:2107.13936](https://arxiv.org/abs/2107.13936), [A16](https://doi.org/10.1111/cgf.12722), [JP87](https://doi.org/10.1002/jgt.3190110306), [M90](https://doi.org/10.1080/00207169008803875), [B11](https://doi.org/10.7155/jgaa.00237), [KKS09](https://doi.org/10.1007/978-3-642-00219-9_39), [BCPS12](https://doi.org/10.1016/j.jda.2011.12.009) |
| Coll, Joslyn, Landry, Lotito, Myers, Pickard, Praggastis, Szufel, "HIF: the hypergraph interchange format for higher-order networks" (Network Science 2025) | paper (format proposal) | P abstract | [arXiv:2507.11520](https://arxiv.org/abs/2507.11520) |
| Intersection graphs, machine summary only: Poljak, Rödl, Turzík (1981); Naik, Rao, Shrikhande, Singhi (1982); Bermond, Heydemann, Sotteau (1977) | papers | TLDR only | [PRT81](https://doi.org/10.1016/0166-218X%2881%2990007-X), [NRSS82](https://doi.org/10.1016/S0195-6698%2882%2980029-2), [BHS77](https://doi.org/10.1016/0012-365X%2877%2990127-3) |
| Topology and oriented structures: Schaub et al. (SIAM Review 2020); Otter et al. (2017); Rusnak (2013) | papers | P abstracts | [arXiv:1807.05044](https://arxiv.org/abs/1807.05044), [arXiv:1506.08903](https://arxiv.org/abs/1506.08903), [arXiv:1210.0943](https://arxiv.org/abs/1210.0943) |
| Added in a second pass: Kurita and Mann (2025); Bansal (2010); Kanté, Limouzy, Mary, Nourine (2014); Yang et al. (2023); Gottlob, Lanzinger, Okulmus, Pichler (2021); Pearson and Zhang (2012); Gambuzza et al. (2020); Courtney and Bianconi (2016) | papers | P abstracts (first 650 characters of each) | [2507.07528](https://arxiv.org/abs/2507.07528), [1002.2259](https://arxiv.org/abs/1002.2259), [1407.2053](https://arxiv.org/abs/1407.2053), [2302.06119](https://arxiv.org/abs/2302.06119), [2104.13793](https://arxiv.org/abs/2104.13793), [1209.5614](https://arxiv.org/abs/1209.5614), [2004.03913](https://arxiv.org/abs/2004.03913), [1602.04110](https://arxiv.org/abs/1602.04110) |
| Voloshin, *Introduction to Graph and Hypergraph Theory* (Nova, 2009) | textbook | catalogue record only (author, publisher, year, 287 pages); the part structure is known only from a web-search summary `[secondary]` | [CiNii](https://ci.nii.ac.jp/ncid/BA91159886?l=en) |

#### Definitions the literature does not agree on

- **Whether a hyperedge may be empty.**
  - Forbidden: Berge's base definition, as
    [Ouvrard](https://arxiv.org/abs/2002.05014) reports it (hyperedges
    non-empty and covering the vertex set); Bretto, as Ouvrard reports
    it; [Brault-Baron](https://arxiv.org/abs/1403.7076) (a hypergraph is
    a set of non-empty sets; the paper argues an empty edge cannot take
    part in a cycle); [Fagin](https://doi.org/10.1145/2402.322390) (an
    edge holds a nonzero number of nodes); [Bick et
    al.](https://arxiv.org/abs/2104.11329) and [Battiston et
    al.](https://arxiv.org/abs/2006.01764) (non-empty subsets); [Lee et
    al.](https://arxiv.org/abs/2401.08878) (at least two members).
  - Allowed: Voloshin and Stell, as Ouvrard reports them (Ouvrard adopts
    Voloshin's definition); [Bahmanian and
    Šajna](https://arxiv.org/abs/1504.04274) (explicitly; several of
    their results then carry the proviso "no empty edges"); [Aksoy et
    al.](https://arxiv.org/abs/1906.11295) (kept so that the model fits
    real data).
- **Whether repeated hyperedges are allowed.**
  - Allowed: Bahmanian and Šajna (edges are named objects mapped to
    vertex sets by an incidence function; "simple" means that the
    function is injective); Aksoy et al. (an indexed family, duplicates
    told apart by index); Stell, Chazelle and Friedman (edge multiset,
    "multi-hypergraph"), Dörfler and Waller, all as Ouvrard reports
    them.
  - Disallowed or ignored: Brault-Baron (a set of sets, so duplicates
    collapse); Lee et al. (repetitions ignored by default, except in
    temporal hypergraphs, where the same vertex set recurs at different
    timestamps); the dualization literature, which works on Sperner
    families ([Eiter and
    Gottlob](https://doi.org/10.1137/S0097539793250299); [Murakami and
    Uno](https://arxiv.org/abs/1102.3813) define a hypergraph as a set
    family).
- **Whether a vertex may repeat in a hyperedge.** Edges are sets, not
  multisets, in every definition read; Bahmanian and Šajna say so
  explicitly. Multiset hyperedges are treated as a different, named
  structure: Ouvrard refers to "hb-graphs" for the case where a vertex's
  weight depends on the hyperedge, and [Chitra and
  Raphael](https://arxiv.org/abs/1905.08287) study hypergraphs with
  edge-dependent vertex weights, a real-valued generalisation of
  membership multiplicity. No source read today admits a repeated vertex
  inside a plain hyperedge.
- **Whether isolated vertices are allowed.**
  - Disallowed: Berge (edges cover the vertex set, per Ouvrard);
    Brault-Baron (the vertex set *is* the union of the edges); Lee et
    al. (every node lies in a hyperedge).
  - Allowed: Bretto (drops only the covering requirement, per Ouvrard);
    Voloshin (per Ouvrard); Bahmanian and Šajna; Aksoy et al. Bick et
    al. require, for a simplicial complex, that every vertex be a
    simplex.
- **Singleton hyperedges and the word "loop".** Ouvrard calls a
  one-vertex hyperedge a loop; Bahmanian and Šajna allow singleton edges
  but avoid the word; Brault-Baron allows singleton edges and calls them
  self-loops when the hypergraph is a graph; Lee et al. exclude them
  (size at least two).
- **What a directed hyperedge is.**
  - [Gallo et al.](https://doi.org/10.1016/0166-218X%2893%2990045-P): an
    ordered pair (tail, head) of *disjoint* vertex sets, either of which
    *may be empty*. A B-arc (backward hyperarc) has a one-vertex head,
    an F-arc (forward hyperarc) a one-vertex tail; B-graph, F-graph and
    BF-graph restrict the hyperarcs accordingly; any directed hypergraph
    becomes a BF-graph by adding one dummy vertex per general hyperarc.
  - [Ausiello, Giaccio, Italiano,
    Nanni](https://api.openalex.org/works?filter=title.search:Optimal%20Traversal%20of%20Directed%20Hypergraphs):
    a hyperarc joins a set of source nodes to a *single* target node,
    that is, only B-arcs.
  - Ouvrard: two *non-empty* subsets, source and target; disjointness is
    not stated. [Krieger and
    Kececioglu](https://doi.org/10.1089/cmb.2023.0242): a hyperedge
    directed from a set of reactants to a set of products.
  - A different notion, the *oriented* hypergraph of
    [Rusnak](https://arxiv.org/abs/1210.0943), signs each incidence
    instead of splitting the edge into tail and head, and extends signed
    graphs. Whether tail and head may intersect (a catalyst in a
    reaction) is not settled by any source read today `[unverified]`.
- **What a path, a cycle and connectivity mean.**
  - Berge-style: an alternating sequence of vertices and edges, each
    edge containing its two neighbours
    ([Ouvrard](https://arxiv.org/abs/2002.05014); Bahmanian and Šajna).
    Bahmanian and Šajna show that "no repetition" splits into several
    notions that coincide for graphs: trail (anchor flags distinct),
    strict trail (edges distinct), pseudo path (flags and vertices
    distinct, edges may repeat), path (vertices and edges distinct), and
    the same for closed walks and cycles. Connectivity by walks equals
    connectivity of the incidence graph when there is no empty edge.
  - High-order: [Aksoy et al.](https://arxiv.org/abs/1906.11295) define
    walks on *edges*, with a width s (consecutive edges share at least s
    vertices), and a ladder s-walk, s-trace, s-meander, s-path;
    s-connectivity is strictly finer than Berge connectivity for s at
    least 2, and differs between a hypergraph and its dual.
  - Extremal combinatorics: in a k-uniform hypergraph an ℓ-cycle is a
    cyclic vertex ordering in which every edge is k consecutive vertices
    and consecutive edges share exactly ℓ vertices; ℓ = k − 1 is a tight
    cycle and ℓ = 1 a loose cycle; a Berge cycle is an alternating
    sequence of distinct vertices and distinct edges, and every ℓ-cycle
    is a Berge cycle ([Kühn and Osthus](https://arxiv.org/abs/1402.4268)
    §5; [Garbe and Mycroft](https://arxiv.org/abs/1609.03101)).
  - Database theory: four non-equivalent notions of acyclicity, Berge,
    γ, β and α ([Fagin](https://doi.org/10.1145/2402.322390)), each with
    its own cycle; [Jégou and
    Ndiaye](https://doi.org/10.1016/j.disc.2009.06.035) note that
    α-acyclicity long had no cycle definition and supply one;
    Brault-Baron defines a cycle through restriction and minimisation.
  - Directed: Gallo et al. distinguish a path (a vertex-and-hyperarc
    sequence) from a B-path, which is a minimal *sub-hypergraph* in
    which every vertex is reached from the source and all tail vertices
    of each used hyperarc are reached; F-path is the mirror image and
    BF-path both at once. B-connection is therefore not path
    connectivity of any derived digraph.
- **What "dual" means, and what it is when repeated edges are disallowed.**
  - Structural dual: vertices and edges exchange roles, the incidence
    matrix is transposed and the dual of the dual is the original
    (Bahmanian and Šajna; Aksoy et al.; Ouvrard; Berge ch. 1). Under
    this definition two vertices with the same star give repeated edges
    in the dual, and an isolated vertex gives an empty edge
    `[inference]`; the definitions that allow both (Bahmanian and Šajna,
    Aksoy et al., Voloshin) are closed under duality, and those that
    forbid either are not. Ouvrard notes that the incidence graph alone
    cannot tell a hypergraph from its dual.
  - Transversal "dual": in the dualization literature the dual of a
    hypergraph is its *transversal hypergraph*, the family of minimal
    hitting sets ([Murakami and Uno](https://arxiv.org/abs/1102.3813);
    [Gainer-Dewar and Vera-Licona](https://arxiv.org/abs/1601.02939) say
    the transversal hypergraph is often called the dual). The two
    meanings are unrelated.
- **What "simple", "linear", "uniform", "regular" and the sub-structures mean.**
  - Simple: no edge contained in another (Ouvrard; "simple hypergraphs
    (i.e., Sperner families)" in Eiter and Gottlob), versus no repeated
    edge (Bahmanian and Šajna). The first implies the second.
  - Linear: any two edges share at most one vertex (Ouvrard, who also
    requires simple; [Kang et al.](https://arxiv.org/abs/2101.04698)).
    Uniform: all edges have the same size k (Ouvrard, Bick et al.;
    "k-graph" in [Keevash, Knox,
    Mycroft](https://arxiv.org/abs/1307.2608)). Regular: all vertices
    have the same degree (Bahmanian and Šajna). Rank is the largest edge
    size; the smallest is "anti-rank" in Ouvrard and "corank" in
    Bahmanian and Šajna.
  - Sub-structures: Ouvrard's "partial hypergraph" keeps a subset of the
    edges and his "subhypergraph" keeps the edges contained in a vertex
    subset; Bahmanian and Šajna's "subhypergraph" keeps the *traces* of
    edges on the vertex subset and their "hypersubgraph" keeps edges
    intact; they attribute weak and strong vertex and edge deletion to
    Voloshin; Brault-Baron uses the trace followed by removal of
    included edges ("minimisation"). The same word therefore names two
    different induced structures.
  - Size: the input size is the sum of the edge sizes, written p
    ([Chekuri and Xu](https://arxiv.org/abs/1607.08682)), size(H) (Gallo
    et al.) or ‖E‖ ([Klimmek and
    Wagner](https://doi.org/10.17169/refubium-23083)); bounds in n and m
    alone are not comparable with these.

#### Taxonomy

##### 1. Basic structure, incidence and duality
- Scope: the incidence relation between vertices and edges and the
  parameters read directly from it.
- Canonical problems: degrees, edge sizes, rank and corank; tests for
  simple, linear, uniform, regular; stars and neighbourhoods; the dual;
  twin vertices and repeated edges.
- Landmark algorithms and results: Berge's chapter 1 covers dual
  hypergraphs, degrees, intersecting families, the Helly property,
  sections, conformal hypergraphs and representative graphs
  ([TOC](https://shop.elsevier.com/books/hypergraphs/berge/978-0-444-87489-4));
  the incidence-function model with the dual as transposed incidence
  matrix ([Bahmanian and Šajna,
  2015](https://arxiv.org/abs/1504.04274)); duality as a functor
  ([Ouvrard, 2020](https://arxiv.org/abs/2002.05014)).
- Complexity status: elementary scans of the incidence structure; no
  source read states a bound.
- Reduces to a graph problem? Yes, through the incidence graph with its
  bipartition kept: the star expansion preserves all incidence
  information ([Lee et al.](https://arxiv.org/abs/2401.08878)). Without
  the bipartition the hypergraph and its dual are indistinguishable
  (Ouvrard).
- Sources that treat it: Berge ch. 1; Bretto ch. 1 and 2; Ouvrard;
  Bahmanian and Šajna; Aksoy et al.
- Survey labels: H01, H05 (degrees).

##### 2. Graphs derived from a hypergraph
- Scope: the incidence (König, star) graph, the 2-section (clique
  expansion), the line or intersection graph and its level-s versions,
  and the inverse question of which graphs arise.
- Canonical problems: build each derived graph; decide whether a graph
  is the line graph of a hypergraph of a given class; recover a
  hypergraph from a derived graph.
- Landmark algorithms and results: line graphs are lossy, distinct
  hypergraphs share a line graph, and a vertex of degree k creates a
  clique with k(k−1)/2 edges ([Aksoy et al.,
  2020](https://arxiv.org/abs/1906.11295)); the clique expansion cannot
  be inverted ([Lee et al.](https://arxiv.org/abs/2401.08878)); parallel
  construction of s-line graphs, motivated by the space cost of
  expansions ([Liu et al., 2022](https://arxiv.org/abs/2201.11326));
  2-sections and L2-sections as tools for products ([Hellmuth et al.,
  2012](https://doi.org/10.1007/s11786-012-0109-6)); every graph is a
  k-line graph of some hypergraph `[secondary]` ([Bermond et al.,
  1977](https://doi.org/10.1016/0012-365X%2877%2990127-3)); a finite
  forbidden-subgraph family characterises line graphs of linear
  3-uniform hypergraphs among graphs of minimum degree at least 69
  `[secondary]` ([Naik et al.,
  1982](https://doi.org/10.1016/S0195-6698%2882%2980029-2)); dually
  chordal graphs characterised through hypergraphs with the Helly
  property and chordal line graph ([Brandstädt et al.,
  1998](https://doi.org/10.1137/S0895480193253415)).
- Complexity status: construction is polynomial but can be quadratic in
  a degree or an edge size (Aksoy et al.; Liu et al.); finding the least
  k such that a graph is represented by sets of size at most k is
  NP-complete `[secondary]` ([Poljak et al.,
  1981](https://doi.org/10.1016/0166-218X%2881%2990007-X)).
- Reduces to a graph problem? These *are* the reductions. The incidence
  graph loses nothing; the 2-section and the line graph lose the edges'
  identities and sizes.
- Sources that treat it: Berge ch. 1 (representative graphs); Ouvrard
  §8; Aksoy et al.; Lee et al.; Liu et al.
- Survey labels: H01 for the constructions; no label for the recognition
  and reconstruction problems.

##### 3. Sub-structures and operations
- Scope: the ways of taking a part of a hypergraph or combining hypergraphs.
- Canonical problems: partial hypergraph (edge subset); vertex-induced
  part, by trace or by containment; weak and strong deletion of a vertex
  or an edge; minimisation (drop edges contained in others); section;
  contraction and reduction; sum.
- Landmark algorithms and results: the catalogue of subhypergraph and
  hypersubgraph notions with weak and strong deletion ([Bahmanian and
  Šajna](https://arxiv.org/abs/1504.04274)); restriction plus
  minimisation as the operation under which acyclicity notions are
  closed ([Brault-Baron](https://arxiv.org/abs/1403.7076)); a chapter on
  reduction and contraction in Bretto ([ch.
  5](https://doi.org/10.1007/978-3-319-00080-0_5)); sections in Berge
  ch. 1; sum of hypergraphs in Ouvrard §9.
- Complexity status: elementary; the definitional choices, not the cost,
  are the difficulty.
- Reduces to a graph problem? No single graph operation corresponds:
  deleting a vertex of the hypergraph is deleting a vertex of the
  incidence graph only under weak deletion, and may leave empty or
  repeated edges.
- Sources that treat it: Berge ch. 1; Bretto ch. 5; Ouvrard; Bahmanian
  and Šajna; Brault-Baron.
- Survey labels: no label.

##### 4. Walks, paths, connectivity and distance (Berge sense)
- Scope: reachability between vertices through shared edges.
- Canonical problems: connected components; shortest path length (number
  of edges traversed); eccentricity and diameter; traversal orders.
- Landmark algorithms and results: connectivity, components and cut
  structure of a hypergraph without empty edges correspond to those of
  its incidence graph ([Bahmanian and
  Šajna](https://arxiv.org/abs/1504.04274)); distance defined as the
  least number of edges on a path
  ([Ouvrard](https://arxiv.org/abs/2002.05014)); maximum cardinality
  search, a search order defined on hypergraphs as well as graphs
  ([Tarjan and Yannakakis, 1984](https://doi.org/10.1137/0213035));
  Laplacian bounds on diameter and mean distance ([Rodríguez,
  2002](https://doi.org/10.1080/03081080290011692)).
- Complexity status: linear in the size of the hypergraph through the
  incidence graph `[inference]`; for the directed case a linear bound is
  stated by Gallo et al. (area 9).
- Reduces to a graph problem? Yes, through the incidence graph, without
  loss, provided empty edges are handled; the 2-section also preserves
  vertex connectivity and distances `[inference]`.
- Sources that treat it: Ouvrard §7; Bahmanian and Šajna; Bretto ch. 1 and 2.
- Survey labels: H02.

##### 5. High-order walks and s-connectivity
- Scope: walks between edges that require an overlap of at least s
  vertices, and the measures built on them.
- Canonical problems: s-connected components; s-distance,
  s-eccentricity, s-diameter; s-closeness and related centralities;
  s-clustering coefficients; the same on the dual.
- Landmark algorithms and results: the s-walk framework, the proof that
  s-distance is a metric on edges of size at least s, and the s-line
  graph whose components are the s-components ([Aksoy et al.,
  2020](https://arxiv.org/abs/1906.11295)); parallel s-line graph
  algorithms ([Liu et al., 2022](https://arxiv.org/abs/2201.11326)).
- Complexity status: polynomial; the cost is that of building the s-line
  graph, which the sources describe as the bottleneck in space and time.
- Reduces to a graph problem? Partly: components and distances reduce to
  the s-line graph, one graph per value of s; triadic measures such as
  s-triangles cannot be recovered from the s-line graphs (Aksoy et al.).
- Sources that treat it: Aksoy et al.; Joslyn et al.; Liu et al.; Lee et
  al. (higher-order connectivity as a structural element).
- Survey labels: H02.

##### 6. Separation: cut vertices, cut edges and blocks
- Scope: the vertices and edges whose removal disconnects a hypergraph,
  and the block decomposition.
- Canonical problems: cut edges (strong or weak), cut vertices and
  separating vertices, blocks, non-separable hypergraphs.
- Landmark algorithms and results: a cut edge is strong when its removal
  adds one component per vertex of the edge less one; cut edges
  correspond to cut vertices of the incidence graph on the edge side,
  blocks to maximal clusters of blocks of the incidence graph, and two
  blocks share no edge and at most one vertex ([Bahmanian and Šajna,
  2015](https://arxiv.org/abs/1504.04274)).
- Complexity status: linear through the incidence graph `[inference]`.
- Reduces to a graph problem? Yes, through the incidence graph, but not
  one-to-one: a block of the hypergraph is a cluster of blocks of the
  incidence graph, and "cut vertex" and "separating vertex" differ.
- Sources that treat it: Bahmanian and Šajna.
- Survey labels: H02; the boundary with H09 (connectivity as a cut
  value) is not drawn by the labels.

##### 7. Eulerian and Hamiltonian structures
- Scope: traversals that use every edge, or visit every vertex, once.
- Canonical problems: Euler tour, Euler family, flag-traversing tour;
  Berge, loose and tight Hamilton cycles; Hamilton ℓ-cycles in k-uniform
  hypergraphs.
- Landmark algorithms and results: a flag-traversing tour is an Euler
  tour of the incidence graph, so Euler's theorem characterises it;
  existence of an Euler family is polynomial for all hypergraphs
  ([Bahmanian and Šajna, 2016](https://arxiv.org/abs/1608.01040)); a
  necessary degree condition for an Euler tour in k-uniform hypergraphs,
  shown sufficient under conditions that the part of the abstract read
  did not show ([Lonc and Naroski, 2010](https://doi.org/10.37236/416));
  a Dirac-type theorem for Berge Hamilton cycles (Bermond, Germa,
  Heydemann, Sotteau) and codegree thresholds near n/2 for Hamilton
  ℓ-cycles (Rödl, Ruciński, Szemerédi), both as reported by [Kühn and
  Osthus](https://arxiv.org/abs/1402.4268); a polynomial algorithm for
  Hamilton 2-cycles in dense 4-uniform hypergraphs ([Garbe and Mycroft,
  2016](https://arxiv.org/abs/1609.03101)); an algorithmic version for
  tight cycles in random hypergraphs (Allen et al., as reported by Kühn
  and Osthus).
- Complexity status: Euler tour existence is NP-complete even on a
  restricted class of 3-uniform hypergraphs (Lonc and Naroski, as
  reported by Bahmanian and Šajna); tight Hamilton cycle is NP-hard even
  at minimum degree n/2 − O(1) (Garbe and Mycroft).
- Reduces to a graph problem? Only the flag-traversing tour does. An
  Euler tour of the hypergraph is not an Euler tour of any derived
  graph, which is why the problem turns NP-complete.
- Sources that treat it: Bahmanian and Šajna; Lonc and Naroski; Kühn and
  Osthus; Garbe and Mycroft.
- Survey labels: no label.

##### 8. Spanning structures, packing, orientation and augmentation
- Scope: connectivity as a combinatorial-optimisation object: spanning
  trees of hypergraphs, edge-disjoint connected parts, orientations,
  edges to add.
- Canonical problems: minimum-weight spanning tree in a hypergraph;
  Steiner trees through hypergraphs; decomposition into k connected
  sub-hypergraphs; connectivity augmentation; orientation with
  prescribed connectivity.
- Landmark algorithms and results: the minimum spanning tree in
  hypergraph problem as the second phase of exact geometric Steiner tree
  algorithms ([Warme, 1998](https://doi.org/10.18130/v3zg4b)); every
  (kq)-edge-connected hypergraph of rank q decomposes into k connected
  sub-hypergraphs `[secondary]` ([Frank, Király, Kriesell,
  2003](https://doi.org/10.1016/S0166-218X%2802%2900463-8)); a min-max
  formula and a strongly polynomial algorithm for making a hypergraph
  k-edge-connected by adding edges of size two `[secondary]`
  ([Bang-Jensen and Jackson,
  1999](https://doi.org/10.1007/s101070050033)); a min-max theorem for
  augmentation by hyperedges under local requirements `[secondary]`
  ([Szigeti, 1999](https://doi.org/10.1007/s101070050036)).
- Complexity status: mixed; the spanning tree problem in hypergraphs is
  hard in general, since the geometric Steiner problems it encodes are
  NP-hard (Warme, abstract); augmentation by graph edges is polynomial
  `[secondary]`.
- Reduces to a graph problem? No: a spanning tree of the incidence graph
  or of the 2-section is not a spanning tree of the hypergraph, whose
  tree edges must be whole hyperedges `[inference]`.
- Sources that treat it: Warme; Frank, Király, Kriesell; Bang-Jensen and
  Jackson; Szigeti; Polzin and Vahdati Daneshmand.
- Survey labels: no label.

##### 9. Directed hypergraphs: models, reachability and traversal
- Scope: hyperarcs with a tail set and a head set, and the kinds of
  connection they induce.
- Canonical problems: forward and backward stars; simple visit; B-visit
  and F-visit; B-, F- and BF-connection; super-connection; B-reduction;
  symmetric image; conversion to a BF-graph.
- Landmark algorithms and results: Visit and B-Visit in O(size(H));
  F-Visit linear when started from the destination; SuperVisit in
  O(size(H)·|B(H)|), |B(H)| being the sum of the head sizes; in B-graphs
  B-connection and super-connection coincide ([Gallo et al.,
  1993](https://static.aminer.org/pdf/PDF/000/836/884/directed_hypergraphs_and_applications.pdf));
  a graph-theoretic representation of functional dependencies
  ([Ausiello, D'Atri, Saccà,
  1983](https://doi.org/10.1145/2157.322404)); L-hyperpaths as a further
  notion of connection `[secondary]` ([Thakur and Tripathi,
  2009](https://doi.org/10.1016/j.tcs.2009.02.038)).
- Complexity status: B- and F-connection are linear; Gallo et al.
  describe finding a BF-path as not easy outside B-graphs and F-graphs.
- Reduces to a graph problem? No. Replacing each B-arc by ordinary arcs
  yields a digraph whose paths and cuts only bound those of the
  hypergraph (proof of Theorem 4 in Gallo et al.); B-connection requires
  *all* tail vertices to be reached.
- Sources that treat it: Gallo et al.; Bretto ch. 6 ("Dirhypergraphs:
  Basic Concepts"); Ausiello and Laura `[secondary]`; Ouvrard.
- Survey labels: H10.

##### 10. Shortest and optimal hyperpaths
- Scope: the cheapest hyperpath under a weighting function on hyperarcs.
- Canonical problems: minimum-weight B-path for additive weighting
  functions (distance, value); minimum-cardinality B-path; shortest
  acyclic B-hyperpath; K shortest hyperpaths; enumeration of hyperpaths
  and separators.
- Landmark algorithms and results: the SBT procedures, generalising
  label-correcting and label-setting shortest paths: SBT-queue
  O(n·size(H)), SBT-Dijkstra O(max{n², size(H)}), SBT-heap O(size(H)·log
  n), and O(max{m log n, size(H)}) on B-graphs ([Gallo et al.,
  1993](https://static.aminer.org/pdf/PDF/000/836/884/directed_hypergraphs_and_applications.pdf));
  hyperpath measures, some of them NP-hard ([Ausiello, Giaccio,
  Italiano,
  Nanni](https://api.openalex.org/works?filter=title.search:Optimal%20Traversal%20of%20Directed%20Hypergraphs));
  K shortest hyperpaths by extending loopless K-shortest-path methods
  ([Nielsen, Andersen, Pretolani,
  2005](https://doi.org/10.1016/j.cor.2003.11.014)); an integer program
  for shortest acyclic B-hyperpaths ([Ritz, Avent, Murali,
  2017](https://doi.org/10.1109/TCBB.2015.2459681)); an exact algorithm
  for general shortest hyperpaths ([Krieger and Kececioglu,
  2023](https://doi.org/10.1089/cmb.2023.0242)); enumeration of s–t
  hyperpaths and minimal separators is far harder than in directed
  graphs ([Kurita and Mann, 2025](https://arxiv.org/abs/2507.07528)).
- Complexity status: polynomial for additive weighting functions;
  minimum-cardinality B-path is NP-hard even in B-graphs (Italiano and
  Nanni, 1989, as cited by Gallo et al.); shortest acyclic B-hyperpath
  is NP-hard (Ritz et al.); the general shortest hyperpath is
  NP-complete (Krieger and Kececioglu).
- Reduces to a graph problem? No; the additive case generalises Dijkstra
  and Bellman-Ford-Moore but runs on the hypergraph.
- Sources that treat it: Gallo et al. §6; Ausiello et al.; Nielsen et
  al.; Ritz et al.; Krieger and Kececioglu.
- Survey labels: H10.

##### 11. Dynamic maintenance of directed hypergraphs
- Scope: keeping reachability or optimal hyperpaths up to date while hyperarcs change.
- Canonical problems: incremental hyperpath existence; decremental and
  fully dynamic minimum-weight hyperpaths.
- Landmark algorithms and results, all `[secondary]`: hyperpath
  existence in constant time and hyperpath output in time linear in its
  size under hyperarc insertions ([Ausiello, Italiano, Nanni,
  1990](https://doi.org/10.1016/0304-3975%2890%2990030-L)); maintenance
  of minimum-weight hyperpaths under weight increases and deletions
  ([Ausiello, Franciosa, Frigioni,
  2001](https://doi.org/10.1007/3-540-45446-2_20)); an incremental
  algorithm for a generalised shortest-path problem under mixed updates
  ([Ramalingam and Reps, 1996](https://doi.org/10.1006/jagm.1996.0046)).
- Complexity status: bounds not seen today.
- Reduces to a graph problem? Not established by a source read today.
- Sources that treat it: the three papers above; Ausiello and Laura `[secondary]`.
- Survey labels: H10; the dynamic aspect has no label.

##### 12. Closure, minimal covers, strong components, cuts and flows; equivalent formalisms
- Scope: the remaining algorithmic questions on directed hypergraphs,
  and the formalisms that are directed hypergraphs under another name.
- Canonical problems: closure of a vertex set; transitive closure and
  reduction; minimal equivalent hypergraph; strongly connected
  components; s–t cuts and cutsets; flows.
- Landmark algorithms and results: closure and minimisation of
  functional dependencies on a graph representation ([Ausiello, D'Atri,
  Saccà, 1983](https://doi.org/10.1145/2157.322404)); minimal equivalent
  hypergraphs under several minimality criteria, extending transitive
  reduction ([the same authors, 1986](https://doi.org/10.1137/0215029));
  terminal strongly connected components in almost linear time, a
  superlinear lower bound on the size of the transitive reduction, and a
  linear-time reduction from finding all minimal sets of a family to
  computing all strong components ([Allamigeon,
  2014](https://arxiv.org/abs/1112.1444)); cuts and cutsets, with
  max-flow min-cut holding only as inequalities in B-graphs ([Gallo et
  al.,
  1993](https://static.aminer.org/pdf/PDF/000/836/884/directed_hypergraphs_and_applications.pdf));
  flows on hypergraphs with a simplex method read on the hypergraph
  `[secondary]` ([Cambini, Gallo, Scutellà,
  1997](https://doi.org/10.1007/BF02614371)); spectral sparsifiers of
  directed hypergraphs with O(n³ log n/ε²) hyperarcs ([Soma and Yoshida,
  2018](https://arxiv.org/abs/1807.04974)).
- Equivalent formalisms named by the sources: propositional Horn
  formulae and satisfiability, AND-OR graphs, functional dependencies in
  relational databases, transit networks (Gallo et al. §7); Petri nets
  `[secondary]` ([Alimonti et al.,
  2011](https://doi.org/10.1016/j.tcs.2010.09.030)); Horn minimisation
  `[secondary]` ([Bérczi and Bérczi-Kovács,
  2017](https://doi.org/10.1016/j.ipl.2017.07.013)); cellular,
  signalling and reaction networks ([Klamt et al.,
  2009](https://doi.org/10.1371/journal.pcbi.1000385); [Jost and Mulas,
  2019](https://arxiv.org/abs/1804.01474)).
- Complexity status: closure is linear (it is B-Visit);
  minimum-cardinality s–t cut is NP-hard even in B-graphs (Gallo et al.,
  through Max-Horn-SAT).
- Reduces to a graph problem? No; Allamigeon states that reachability in
  directed hypergraphs is combinatorially more complex than in directed
  graphs.
- Sources that treat it: Gallo et al. §4 and §7; Ausiello et al.;
  Allamigeon; Ausiello and Laura `[secondary]` (reachability, transitive
  closure and reduction, minimum covers).
- Survey labels: H10.

##### 13. Transversals, vertex covers and set covers
- Scope: a smallest vertex set meeting every edge, and its dual, a
  smallest edge family covering every vertex.
- Canonical problems: minimum transversal (hitting set, vertex cover);
  set cover; weighted versions; fractional transversal number; greedy
  transversal; vertex cover in k-uniform hypergraphs.
- Landmark algorithms and results: Berge's chapters on transversal sets
  and fractional transversals, including the greedy transversal number,
  Ryser's conjecture and products
  ([TOC](https://shop.elsevier.com/books/hypergraphs/berge/978-0-444-87489-4));
  the ratio of integral to fractional cover is at most 1 + log d, d the
  maximum degree `[secondary]` ([Lovász,
  1975](https://doi.org/10.1016/0012-365X%2875%2990058-8)); (1 − o(1))
  ln n is the approximation threshold for set cover and the greedy
  algorithm attains it ([Feige,
  1998](https://doi.org/10.1145/285055.285059)); stronger
  inapproximability through parallel repetition ([Dinur and Steurer,
  2013](https://arxiv.org/abs/1305.1979)); vertex cover in k-uniform
  hypergraphs is NP-hard to approximate within k − 1 − ε and easy within
  k ([Dinur et al., 2003](https://arxiv.org/abs/cs/0304026)).
- Complexity status: NP-complete (Karp, 1972, as cited by [Gainer-Dewar
  and Vera-Licona](https://arxiv.org/abs/1601.02939)); approximation
  thresholds as above.
- Reduces to a graph problem? Hitting set on a hypergraph is set cover
  on its dual (Gainer-Dewar and Vera-Licona); rank 2 is graph vertex
  cover; no derived graph preserves the objective `[inference]`.
- Sources that treat it: Berge ch. 2 and 3; Feige; Dinur et al.;
  Füredi's survey `[secondary]`.
- Survey labels: H07.

##### 14. Generation of all minimal transversals; monotone dualization
- Scope: listing every inclusion-minimal transversal, and deciding
  whether one hypergraph is the transversal hypergraph of another.
- Canonical problems: transversal hypergraph generation; transversal
  hypergraph recognition (duality testing); hypergraph saturation;
  cognate forms: dualization of monotone normal forms, minimal set
  covers, maximal independent sets, model-based diagnosis, minimal cut
  sets, itemset mining, minimal dominating sets.
- Landmark algorithms and results: Berge's sequential algorithm and its
  descendants; divide-and-conquer methods including Fredman and
  Khachiyan's algorithms A and B; build-up methods MMCS and RS; parallel
  "full cover" methods; a classification of about twenty algorithms
  ([Gainer-Dewar and Vera-Licona,
  2016](https://arxiv.org/abs/1601.02939)); saturation is co-NP-complete
  and saturation of simple hypergraphs is equivalent to transversal
  recognition ([Eiter and Gottlob,
  1995](https://doi.org/10.1137/S0097539793250299)); duality testing in
  quasi-polynomial time n^o(log n) (Fredman and Khachiyan, 1996, as
  reported by Gainer-Dewar and Vera-Licona and by [Eiter, Makino,
  Gottlob, 2008](https://doi.org/10.1016/j.dam.2007.04.017)); new
  polynomial and output-polynomial cases and a bound of O(χ(n)·log n)
  guessed bits ([Eiter, Gottlob, Makino,
  2002](https://arxiv.org/abs/cs/0204009)); a generator with
  polynomially bounded memory ([Kavvadias and Stavropoulos,
  2005](https://doi.org/10.7155/jgaa.00107)); algorithms for large
  inputs and outputs ([Murakami and Uno,
  2011](https://arxiv.org/abs/1102.3813)); equivalence with enumeration
  of minimal dominating sets of graphs ([Kanté et al.,
  2014](https://arxiv.org/abs/1407.2053)).
- Complexity status: the output can be exponential; no output-polynomial
  algorithm is known; recognition is quasi-polynomial and its polynomial
  status has been open for decades; polynomial for α- and β-acyclic
  inputs and under bounded degree, edge size or intersection size
  (Gainer-Dewar and Vera-Licona).
- Reduces to a graph problem? No. The equivalence with minimal
  dominating sets runs the other way and does not make either easier.
- Sources that treat it: Berge ch. 2 ("Transversal hypergraphs"); the papers above.
- Survey labels: H07, which hides it among single-optimum problems.

##### 15. Matchings, packings and fractional duality
- Scope: largest families of pairwise disjoint edges and the min-max
  relations with transversals.
- Canonical problems: maximum matching (k-set packing); perfect
  matching; 3-dimensional matching; fractional matching; the König
  property (matching number equals transversal number); Ryser's
  conjecture; Hall-type conditions.
- Landmark algorithms and results: local search with constant-size
  swaps, ratio (k + ε)/2 ([Hurkens and Schrijver,
  1989](https://doi.org/10.1137/0402008), ratio as reported by Cygan);
  bounded-pathwidth local search improving it ([Cygan,
  2013](https://arxiv.org/abs/1304.1424)); hardness of approximation
  `[secondary]` ([Hazan, Safra, Schwartz,
  2006](https://doi.org/10.1007/s00037-006-0205-6)); Hall's theorem for
  hypergraphs, by a topological proof ([Aharoni and Haxell,
  2000](https://doi.org/10.1002/1097-0118%28200010%2935:2%3C83::AID-JGT2%3E3.0.CO;2-V));
  a polynomial algorithm for perfect matchings when the minimum codegree
  is at least n/k + cn, against NP-hardness below n/k − cn ([Keevash,
  Knox, Mycroft, 2013](https://arxiv.org/abs/1307.2608)); the König
  property and fractional matchings in Berge ch. 2 and 3.
- Complexity status: NP-complete for k at least 3 (both problems are on
  Karp's list, per Cygan); constant-factor approximation depending on k.
- Reduces to a graph problem? A matching of the hypergraph is an
  independent set of its line graph `[inference]`; the reduction is
  exact but lands on a general NP-hard problem and forgets the rank.
- Sources that treat it: Berge ch. 2 and 3; Füredi `[secondary]`; Cygan;
  Keevash et al.; [Kühn and Osthus](https://arxiv.org/abs/1402.4268)
  (perfect matchings under degree conditions).
- Survey labels: H07.

##### 16. Independent sets
- Scope: vertex sets containing no edge.
- Canonical problems: maximal independent set, sequentially and in
  parallel; maximum independent set; enumeration of maximal independent
  sets; structure of all independent sets.
- Landmark algorithms and results: parallel maximal independent set for
  fixed rank r, from about (log n)^(r!) (Beame and Luby; Kelsen) to
  about (log n)^(2^r), with a deterministic version ([Harris,
  2019](https://arxiv.org/abs/1609.06156)); a greedy ratio of (Δ + 1)/2
  in bounded-degree hypergraphs `[secondary]` ([Halldórsson and
  Losievskaja, 2009](https://doi.org/10.1016/j.dam.2008.11.013));
  maximal independent sets are the complements of minimal hitting sets
  ([Gainer-Dewar and Vera-Licona](https://arxiv.org/abs/1601.02939));
  container theorems for the family of all independent sets ([Saxton and
  Thomason, 2012](https://arxiv.org/abs/1204.6595); [Balogh, Morris,
  Samotij, 2012](https://arxiv.org/abs/1204.6530)).
- Complexity status: a maximal set is found greedily; maximum is
  NP-hard, since it complements minimum transversal `[inference]`;
  efficient parallel computation for general rank is a long-standing
  open problem (Harris).
- Reduces to a graph problem? No: an independent set of the 2-section is
  a *strong* independent set (at most one vertex per edge), a different
  object `[inference]`.
- Sources that treat it: Harris; Halldórsson and Losievskaja; Saxton and
  Thomason; Balogh et al.
- Survey labels: H07.

##### 17. Colouring
- Scope: assignments of colours to vertices, or to edges, under
  constraints set by the edges.
- Canonical problems: weak colouring (no monochromatic edge); strong
  colouring (all vertices of an edge differ); 2-colourability (property
  B); chromatic number and list chromatic number; edge colouring and
  chromatic index; colourings of mixed hypergraphs; discrepancy.
- Landmark algorithms and results: Berge ch. 4 (chromatic number,
  particular and uniform colourings, good edge-colourings of complete
  hypergraphs, Kneser's problem); a larger number of edges up to which
  every n-uniform hypergraph is 2-colourable, improving Beck's
  n^(1/3−o(1))·2^n, with randomised, derandomised and parallel
  2-colouring algorithms ([Radhakrishnan and Srinivasan,
  2000](https://doi.org/10.1002/%28SICI%291098-2418%28200001%2916:1%3C4::AID-RSA2%3E3.0.CO;2-2));
  the strong chromatic number of a balanced hypergraph equals its rank
  `[secondary]` ([Berge, 1972](https://doi.org/10.1007/BF01584535)); the
  chromatic index of a linear hypergraph on n vertices is at most n for
  large n ([Kang et al., 2021](https://arxiv.org/abs/2101.04698)); mixed
  hypergraphs, with upper chromatic number, uncolourable and uniquely
  colourable cases and gaps in the chromatic spectrum ([Voloshin,
  2002](https://doi.org/10.1090/fim/017)); the first polynomial
  algorithms matching entropy-method discrepancy bounds ([Bansal,
  2010](https://arxiv.org/abs/1002.2259)).
- Complexity status: the chromatic number of r-uniform hypergraphs
  cannot be approximated within n^(1−ε) unless NP ⊆ ZPP `[secondary]`
  ([Krivelevich and Sudakov,
  2003](https://doi.org/10.1016/S0196-6774%2803%2900077-4));
  NP-completeness of 2-colourability (Lovász, 1973) `[unverified]`.
- Reduces to a graph problem? Strong colouring is proper colouring of
  the 2-section `[inference]`; weak colouring, property B and
  discrepancy do not reduce.
- Sources that treat it: Berge ch. 4; Bretto ch. 3; Voloshin; Ouvrard §14.
- Survey labels: H07.

##### 18. Classes of hypergraphs and their recognition
- Scope: structured families on which hard problems become easy or
  min-max theorems hold, and the tests for membership.
- Canonical problems: recognise Helly, conformal, König, balanced,
  totally balanced, unimodular, normal, Mengerian, paranormal and
  arboreal hypergraphs; hypergraphs without odd cycles; hypertrees and
  chordal hypergraphs.
- Landmark algorithms and results: Berge ch. 1 (Helly, conformal) and
  ch. 5, "Hypergraphs generalising bipartite graphs"
  ([TOC](https://shop.elsevier.com/books/hypergraphs/berge/978-0-444-87489-4));
  recognition of Helly hypergraphs by examining vertex triples, in
  O(n⁴m), polynomial recognition of p-Helly hypergraphs for fixed p, and
  co-NP-completeness of several generalisations ([Dourado, Protti,
  Szwarcfiter,
  2009](https://www.combinatorics.org/ojs/index.php/eljc/article/view/DS17));
  a decomposition theorem giving polynomial recognition of balanced
  matrices `[secondary]` ([Conforti, Cornuéjols, Rao,
  1999](https://doi.org/10.1006/jctb.1999.1932)); polynomial recognition
  of totally balanced matrices and their transformation into greedy
  matrices ([Hoffman, Kolen, Sakarovitch,
  1985](https://doi.org/10.1137/0606070)); doubly lexical orderings in
  almost linear time, unifying totally balanced matrices, subtree
  matrices and chordal graphs ([Lubiw,
  1987](https://doi.org/10.1137/0216057)); hypertrees through dually
  chordal graphs ([Brandstädt et al.,
  1998](https://doi.org/10.1137/S0895480193253415)).
- Complexity status: polynomial for Helly, balanced `[secondary]` and
  totally balanced; co-NP-complete for some Helly variants.
- Reduces to a graph problem? These are properties of the incidence
  matrix; conformality is stated on the 2-section (its maximal cliques
  are edges, [Brault-Baron](https://arxiv.org/abs/1403.7076)). No single
  derived graph serves all classes.
- Sources that treat it: Berge ch. 1 and 5; Bretto ch. 4 ("Some
  Particular Hypergraphs"); Voloshin's textbook, Part II `[secondary]`;
  Dourado et al.
- Survey labels: no label.

##### 19. Degrees of acyclicity
- Scope: the four non-equivalent generalisations of "forest" to hypergraphs.
- Canonical problems: test Berge-, γ-, β- and α-acyclicity; build a join
  tree; find an elimination order; selective reduction.
- Landmark algorithms and results: the hierarchy and its database
  meaning ([Fagin, 1983](https://doi.org/10.1145/2402.322390); [Beeri et
  al., 1983](https://doi.org/10.1145/2402.322389)); the Graham and
  Yu–Özsoyoglu reduction for α, nest points for β, the D'Atri–Moscarini
  reduction for γ, and leaf-based characterisations unifying them, with
  closure properties ([Brault-Baron,
  2014](https://arxiv.org/abs/1403.7076)); a linear-time test by maximum
  cardinality search ([Tarjan and Yannakakis,
  1984](https://doi.org/10.1137/0213035)); a cycle notion for
  α-acyclicity ([Jégou and Ndiaye,
  2009](https://doi.org/10.1016/j.disc.2009.06.035)).
- Complexity status: α in linear time; β and γ in polynomial time
  (Brault-Baron). Berge ⊂ γ ⊂ β ⊂ α, all equal on graphs. α-acyclicity
  is not closed under removing edges; β and γ are.
- Reduces to a graph problem? Berge-acyclicity is acyclicity of the
  incidence graph. α-acyclicity is conformality plus cycle-freedom,
  which involves the 2-section but also the edges. β and γ have no graph
  formulation in the sources read.
- Sources that treat it: Fagin; Beeri et al.; Tarjan and Yannakakis;
  Brault-Baron; Jégou and Ndiaye.
- Survey labels: H08.

##### 20. Decompositions and width
- Scope: measures of how far a hypergraph is from acyclic, and the
  decompositions that witness them.
- Canonical problems: hypertree width, generalized hypertree width,
  fractional hypertree width, fractional edge cover number, query width;
  computing a decomposition of width at most k.
- Landmark algorithms and results: hypertree decompositions,
  recognisable in polynomial time for each fixed width, while bounded
  query width is NP-complete to recognise ([Gottlob, Leone, Scarcello,
  1999](https://arxiv.org/abs/cs/9812022)); hypertree width equals, up
  to a constant factor, bramble number, branch width, linkedness and a
  robber-and-cops game number ([Adler, Gottlob, Grohe,
  2007](https://doi.org/10.1016/j.ejc.2007.04.013)); fractional edge
  covers and fractional hypertree width ([Grohe and Marx,
  2006](https://arxiv.org/abs/1711.04506)); a paper that sets out to
  characterise the hypergraph classes for which constraint satisfaction
  is polynomial or fixed-parameter tractable ([Marx,
  2010](https://arxiv.org/abs/0911.0801)); NP-completeness of
  generalized and fractional width at most 2, with tractable
  restrictions ([Gottlob et al.,
  2020](https://arxiv.org/abs/2002.05239)); parallel computation of
  decompositions ([Gottlob et al.,
  2021](https://arxiv.org/abs/2104.13793)); implementations and a
  benchmark ([Fischl et al., 2018](https://arxiv.org/abs/1811.08181));
  overview ([Gottlob et al.,
  2016](https://doi.org/10.1145/2902251.2902309)).
- Complexity status: hypertree width at most k is polynomial for fixed
  k; generalized width is NP-complete from k = 2; fractional width is
  NP-complete from k = 2.
- Reduces to a graph problem? No: treewidth of the underlying graph is
  the right measure only for bounded arity (Marx).
- Sources that treat it: the papers above.
- Survey labels: H08.

##### 21. Decomposition-based evaluation
- Scope: algorithms that take an acyclic hypergraph or a decomposition
  as the plan for a computation.
- Canonical problems: evaluation of acyclic joins and conjunctive
  queries; semijoin reduction; constraint satisfaction on bounded width;
  model counting; worst-case optimal joins.
- Landmark algorithms and results: algorithms for acyclic database
  schemes ([Yannakakis,
  1981](https://api.openalex.org/works?filter=title.search:Algorithms%20for%20acyclic%20database%20schemes));
  selective reduction of acyclic hypergraphs ([Tarjan and Yannakakis,
  1984](https://doi.org/10.1137/0213035)); efficient evaluation of
  queries of bounded hypertree width ([Gottlob, Leone,
  Scarcello](https://arxiv.org/abs/cs/9812022)); the worst-case size of
  a join equals a bound given by the fractional edge cover number
  ([Atserias, Grohe, Marx, 2008](https://arxiv.org/abs/1711.03860)), and
  an algorithm meeting it ([Ngo et al.,
  2012](https://arxiv.org/abs/1203.1952)); polynomial model counting on
  β-acyclic formulas along an elimination order ([Brault-Baron, Capelli,
  Mengel, 2014](https://arxiv.org/abs/1405.6043)).
- Complexity status: polynomial on the tractable classes; NP-complete in general.
- Reduces to a graph problem? No, for the reason given in area 20.
- Sources that treat it: the papers above.
- Survey labels: H08 at best; the labels name decompositions, not their use.

##### 22. Minimum cuts and edge connectivity
- Scope: the cheapest set of edges whose removal disconnects a hypergraph, exactly.
- Canonical problems: minimum s–t cut; global minimum cut and edge
  connectivity; representation of all minimum cuts; k-cut; cuts with
  penalties that depend on how an edge is split; hedge connectivity.
- Landmark algorithms and results: optimal cutsets by a network-flow
  computation ([Lawler, 1973](https://doi.org/10.1002/net.3230030306));
  minimisation of symmetric submodular functions, which covers
  hypergraph cuts `[secondary]` ([Queyranne,
  1998](https://doi.org/10.1007/BF01585863)); a simple global minimum
  cut algorithm in O(|V|² log|V| + |V|·‖E‖) ([Klimmek and Wagner,
  1996](https://doi.org/10.17169/refubium-23083)); a sparsifier
  preserving connectivities up to k in O(p), global minimum cut in O(p +
  λn²), a (2 + ε)-approximation in O(ε⁻¹(p log n + n log² n)) and a
  hypercactus of all minimum cuts in O(np + n² log n) time and O(p)
  space, against earlier bounds of O(np) and O(np + n² log n) ([Chekuri
  and Xu, 2016](https://arxiv.org/abs/1607.08682)); random contraction
  for hypergraphs and hedge graphs ([Ghaffari, Karger, Panigrahi,
  2017](https://doi.org/10.1137/1.9781611974782.71)); k-cut for fixed k,
  first randomised ([Chandrasekaran, Xu, Yu,
  2019](https://doi.org/10.1007/s10107-019-01443-7)) and then
  deterministic ([Chandrasekaran and Chekuri,
  2020](https://arxiv.org/abs/2009.12442)); faster connectivity for low
  rank ([Beideman et al., 2020](https://arxiv.org/abs/2011.08097)); cuts
  with general splitting functions ([Veldt, Benson, Kleinberg,
  2020](https://arxiv.org/abs/2001.02817)).
- Complexity status: polynomial for s–t cut, global cut and k-cut with fixed k.
- Reduces to a graph problem? The s–t cut reduces to a flow network
  (Lawler). The global cut does not reduce to a graph with positive
  weights `[secondary]` ([Ihler, Wagner, Wagner,
  1993](https://doi.org/10.1016/0020-0190%2893%2990115-P)); the
  algorithms work on the hypergraph through submodularity.
- Sources that treat it: the papers above.
- Survey labels: H09.

##### 23. Balanced partitioning
- Scope: split the vertices into k blocks of bounded weight so that few edges are cut.
- Canonical problems: ε-balanced k-way partitioning under the cut-net
  metric or the connectivity (λ − 1) metric; multi-constraint
  partitioning; repartitioning; process mapping; streaming and buffered
  streaming partitioning.
- Landmark algorithms and results: a linear-time-per-pass move heuristic
  ([Fiduccia and Mattheyses,
  1982](https://doi.org/10.1109/DAC.1982.1585498)); multilevel
  hypergraph partitioning ([Karypis et al.,
  1999](https://doi.org/10.1109/92.748202)); hypergraph models of sparse
  matrix–vector multiplication ([Çatalyürek and Aykanat,
  1999](https://doi.org/10.1109/71.780863)); a survey of two decades of
  formulations `[secondary]` ([Alpert and Kahng,
  1995](https://doi.org/10.1016/0167-9260%2895%2900008-4)); the current
  state: coarsening by clustering, portfolio initial partitioning,
  refinement by Fiduccia–Mattheyses, label propagation, flows and
  integer programming, n-level and memetic schemes, one-pass streaming
  with O(mk) memory, shared-memory, distributed and GPU algorithms
  ([Çatalyürek et al., 2022](https://arxiv.org/abs/2205.13202)).
- Complexity status: NP-hard, with no constant-factor approximation
  (Çatalyürek et al.); all practical methods are heuristics.
- Reduces to a graph problem? No (see "genuinely hypergraph problems");
  the survey treats graph and hypergraph partitioning as related but
  separate.
- Sources that treat it: the two partitioning surveys; Ouvrard §15.
- Survey labels: H09.

##### 24. Sparsification and sketching
- Scope: a smaller weighted hypergraph that preserves all cuts, or the
  Laplacian quadratic form, approximately.
- Canonical problems: cut sparsifier; spectral sparsifier; connectivity
  certificate; sketches for streams.
- Landmark algorithms and results: (1 + ε) cut sparsifiers of r-uniform
  hypergraphs with O(ε⁻² n (r + log n)) edges ([Kogan and Krauthgamer,
  2015](https://arxiv.org/abs/1409.2391)); cut sparsifiers of
  near-linear size ([Chen, Khanna, Nagda,
  2020](https://arxiv.org/abs/2009.04992)); spectral sparsifiers with
  O(n³ log n/ε²) edges, for undirected and directed hypergraphs ([Soma
  and Yoshida, 2018](https://arxiv.org/abs/1807.04974)); spectral
  sparsifiers with a nearly linear number of edges, independent of the
  rank, against an Ω(nr) bit lower bound ([Kapralov et al.,
  2021](https://arxiv.org/abs/2106.02353)); connectivity certificates in
  O(p) ([Chekuri and Xu](https://arxiv.org/abs/1607.08682)).
- Complexity status: polynomial constructions exist; the area is driven by size bounds.
- Reduces to a graph problem? No: the hypergraph Laplacian is
  non-linear, so the linear-algebraic tools for graphs do not apply
  (Kapralov et al.).
- Sources that treat it: the papers above.
- Survey labels: between H06 and H09.

##### 25. Matrices and Laplacians of derived graphs
- Scope: spectral methods that encode the hypergraph in an ordinary matrix.
- Canonical problems: incidence and adjacency matrices; a normalised
  Laplacian; spectral embedding, clustering and transductive
  classification; spectral bounds on metric parameters.
- Landmark algorithms and results: spectral clustering generalised to
  hypergraphs ([Zhou, Huang, Schölkopf,
  2006](https://doi.org/10.7551/mitpress/7503.003.0205)); the argument
  that the hypergraph learning formulations then in use lead to the same
  graph problem ([Agarwal, Branson, Belongie,
  2006](https://doi.org/10.1145/1143844.1143847)); a Laplacian matrix
  with bounds on diameter, mean distance, excess, bandwidth and cutsets
  ([Rodríguez, 2002](https://doi.org/10.1080/03081080290011692));
  spectra and Euclidean representations `[secondary]` ([Bolla,
  1993](https://doi.org/10.1016/0012-365X%2893%2990322-K)); vertex sizes
  in spectral partitioning ([Zien et al.,
  1999](https://doi.org/10.1109/43.784130)); matrix definitions in
  [Ouvrard](https://arxiv.org/abs/2002.05014) §10 and in [Battiston et
  al.](https://arxiv.org/abs/2006.01764) §III.A.
- Complexity status: polynomial eigenvalue computations.
- Reduces to a graph problem? Yes, by construction (a weighted clique or
  star expansion), at the price named by [Hein et
  al.](https://arxiv.org/abs/1312.5179): the graph is an approximation
  of the hypergraph.
- Sources that treat it: the papers above.
- Survey labels: H06; H01 also lists the incidence matrix.

##### 26. Non-linear Laplacians, diffusion and Cheeger inequalities
- Scope: operators defined on the hypergraph itself, whose quadratic
  form is the cut function.
- Canonical problems: second eigenvalue and expansion; higher
  eigenvalues and multi-way expansion; p-Laplacians; total variation;
  spectral clustering.
- Landmark algorithms and results: a Laplacian defined by a diffusion in
  which, inside each edge, measure flows from the heaviest to the
  lightest vertices, with a Cheeger-type inequality and diameter bounds
  ([Louis, 2014](https://arxiv.org/abs/1408.2425)); an O(log
  r)-approximation of the k-th procedural minimiser, optimal under the
  small-set expansion hypothesis ([Chan et al.,
  2016](https://arxiv.org/abs/1605.01483)); total variation on
  hypergraphs ([Hein et al., 2013](https://arxiv.org/abs/1312.5179));
  p-Laplacians, nodal domain theorems and k-way Cheeger inequalities for
  submodular hypergraphs ([Li and Milenkovic,
  2018](https://arxiv.org/abs/1803.03833)).
- Complexity status: the eigen-quantities are approximated, not computed
  exactly; hardness of better approximation under a conjecture.
- Reduces to a graph problem? No.
- Sources that treat it: the papers above; Battiston et al. §III.E.
- Survey labels: H06.

##### 27. Tensor spectral theory of uniform hypergraphs
- Scope: eigenvalues of the adjacency hypermatrix of a k-uniform hypergraph.
- Canonical problems: characteristic polynomial; H-, E- and
  Z-eigenvalues; Perron–Frobenius theory; analogues of spectral graph
  theorems.
- Landmark algorithms and results: a spectral theory through
  hyperdeterminants ([Cooper and Dutle,
  2011](https://arxiv.org/abs/1106.4856)); eigenvalues of symmetric
  tensors `[secondary]` ([Qi,
  2005](https://doi.org/10.1016/j.jsc.2005.05.007)); eigenvalues of the
  adjacency tensor of a uniform multi-hypergraph ([Pearson and Zhang,
  2012](https://arxiv.org/abs/1209.5614)); tensor eigenvector
  centralities ([Benson, 2018](https://arxiv.org/abs/1807.09644)).
- Complexity status: deciding or approximating tensor eigenvalues is
  NP-hard ([Hillar and Lim, 2009](https://arxiv.org/abs/0911.1393)).
- Reduces to a graph problem? No. The theory covers uniform hypergraphs;
  the sources read do not extend it to mixed edge sizes.
- Sources that treat it: the papers above; Battiston et al. §III.
- Survey labels: H06.

##### 28. Random walks
- Scope: Markov chains on the vertices, or the edges, of a hypergraph.
- Canonical problems: transition rule; stationary distribution; mixing
  time; the Laplacian a walk induces; PageRank-like scores.
- Landmark algorithms and results: walks with edge-dependent vertex
  weights, a Laplacian, a mixing-time bound, and conditions under which
  the walk equals a walk on a graph ([Chitra and Raphael,
  2019](https://arxiv.org/abs/1905.08287)); a walk favouring large
  edges, with its stationary distribution in closed form ([Carletti et
  al., 2020](https://arxiv.org/abs/1911.06523)); a general theory
  showing that random-walk Laplacians and the normalised Laplacians
  motivated by chemistry differ on hypergraphs though they agree on
  graphs ([Mulas et al., 2021](https://arxiv.org/abs/2106.11663)); walks
  on the edges of a simplicial complex and the normalised Hodge
  1-Laplacian ([Schaub et al., 2020](https://arxiv.org/abs/1807.05044)).
- Complexity status: polynomial linear algebra.
- Reduces to a graph problem? Often: with edge-independent weights the
  walk is a walk on a weighted graph (Chitra and Raphael);
  edge-dependent weights are what makes it a hypergraph process.
- Sources that treat it: the papers above; Battiston et al.
- Survey labels: H11 by this survey's wording, H06 by content.

##### 29. Centrality
- Scope: rankings of vertices or edges by importance.
- Canonical problems: degree-, path- and eigenvector-based centralities,
  for vertices and for edges.
- Landmark algorithms and results: centrality for groups and their
  members `[secondary]` ([Bonacich et al.,
  2004](https://doi.org/10.1016/j.socnet.2004.01.001)); subgraph
  centrality on hypergraphs ([Estrada and Rodríguez-Velázquez,
  2006](https://doi.org/10.1016/j.physa.2005.12.002)); harmonic
  s-closeness and other s-measures ([Aksoy et al.,
  2020](https://arxiv.org/abs/1906.11295)); three tensor eigenvector
  centralities for uniform hypergraphs ([Benson,
  2018](https://arxiv.org/abs/1807.09644)); joint vertex-and-edge
  non-linear eigenvector centralities with a convergent power iteration
  ([Tudisco and Higham, 2021](https://arxiv.org/abs/2101.06215)); the
  review's list of degree, path, betweenness, eigenvector and Katz
  variants ([Battiston et al.](https://arxiv.org/abs/2006.01764)
  §III.B).
- Complexity status: polynomial; iterative methods.
- Reduces to a graph problem? Degree and path centralities do, through
  the incidence or line graphs; the tensor and non-linear eigenvector
  centralities do not.
- Sources that treat it: the papers above; Lee et al. (centrality as a
  structural quantity).
- Survey labels: H03.

##### 30. Clustering, community detection and modularity
- Scope: groups of vertices that share many edges.
- Canonical problems: spectral clustering; modularity maximisation;
  inference in block models; overlapping and hierarchical communities.
- Landmark algorithms and results: spectral clustering ([Zhou et al.,
  2006](https://doi.org/10.7551/mitpress/7503.003.0205)); a hypergraph
  modularity built on a Chung–Lu model, with heuristics ([Kamiński et
  al., 2018](https://arxiv.org/abs/1810.04816)); a degree-corrected
  hypergraph stochastic block model whose likelihood yields a modularity
  objective, with a Louvain-type algorithm and an all-or-nothing variant
  ([Chodrow, Veldt, Benson, 2021](https://arxiv.org/abs/2101.09611));
  consistency of spectral partitioning under a planted partition model
  ([Ghoshdastidar and Dukkipati,
  2017](https://arxiv.org/abs/1505.01582)); clustering through
  submodular cuts ([Li and Milenkovic,
  2018](https://arxiv.org/abs/1803.03833)).
- Complexity status: heuristic optimisation; no bounds in the sources read.
- Reduces to a graph problem? Possible but lossy: the partitions differ
  from those of the 2-section (Kamiński et al.), and the chosen
  representation changes the communities found ([Lee et
  al.](https://arxiv.org/abs/2401.08878)).
- Sources that treat it: the papers above; Ouvrard §15.
- Survey labels: H04.

##### 31. Degrees and structural statistics
- Scope: numerical summaries of a hypergraph's shape.
- Canonical problems: degree and edge-size distributions; degrees of
  vertex groups; pairwise intersection sizes; clustering coefficients
  and transitivity; assortativity; encapsulation and simpliciality;
  density and overlap; effective diameter; singular values of the
  incidence matrix.
- Landmark algorithms and results: a taxonomy of patterns, structural
  elements and seventeen structural quantities ([Lee et al.,
  2024](https://arxiv.org/abs/2401.08878)); clustering coefficients for
  hypergraphs ([Estrada and Rodríguez-Velázquez,
  2006](https://doi.org/10.1016/j.physa.2005.12.002)) and the lack of
  consensus on them ([Gallagher and Goldberg,
  2013](https://doi.org/10.1145/2506583.2506635)); the edge intersection
  profile and degree assortativity under a proper null model ([Chodrow,
  2019](https://arxiv.org/abs/1902.09302)); dynamical assortativity
  ([Landry and Restrepo, 2022](https://arxiv.org/abs/2109.01099));
  encapsulation ([LaRock and Lambiotte,
  2023](https://arxiv.org/abs/2307.04613)); simpliciality ([Landry,
  Young, Eikmeier, 2024](https://arxiv.org/abs/2308.13918)); multi-level
  decomposition ([Do et al., 2020](https://arxiv.org/abs/2006.07060)).
- Complexity status: polynomial counting; the choice of definition is the open issue.
- Reduces to a graph problem? Degree statistics do (incidence graph).
  Measures defined by containment or by overlaps between edges do not
  survive the 2-section `[inference]`.
- Sources that treat it: the papers above; Battiston et al. §III.
- Survey labels: H05.

##### 32. Cores and dense sub-hypergraphs
- Scope: nested families of cohesive sub-hypergraphs and the densest one.
- Canonical problems: degree-based k-core; (k, t)-hypercore;
  neighbourhood-based core; densest sub-hypergraph; core–periphery
  structure.
- Landmark algorithms and results: the (k, t)-hypercore, in which an
  edge survives while a fraction t of its members remain ([Bu, Lee,
  Shin, 2023](https://arxiv.org/abs/2301.08440)); neighbourhood-based
  core decomposition with peeling, an improved peeling and a parallel
  local algorithm, run on a hypergraph of 27 million vertices and 17
  million edges in 91 seconds ([Arafat et al.,
  2023](https://arxiv.org/abs/2301.06426)); densest sub-hypergraph in
  evolving hypergraphs ([Hu, Wu, Chan,
  2017](https://doi.org/10.1145/3132847.3132907)).
- Complexity status: polynomial peeling algorithms.
- Reduces to a graph problem? Not usefully (Arafat et al.).
- Sources that treat it: the papers above; Lee et al.
- Survey labels: H05.

##### 33. Motifs and sub-hypergraph counting
- Scope: small recurring patterns of overlapping edges and their frequencies.
- Canonical problems: count each pattern exactly or approximately;
  compare with a null model; build a characteristic profile.
- Landmark algorithms and results: hypergraph motifs, the overlap
  patterns of three connected edges, with counting algorithms and
  significance profiles ([Lee, Ko, Shin,
  2020](https://arxiv.org/abs/2003.01853)); higher-order motifs on small
  connected vertex sets, with bounds on their number and an extraction
  algorithm ([Lotito et al., 2022](https://arxiv.org/abs/2108.03192));
  open and closed triangles and simplicial closure ([Benson et al.,
  2018](https://arxiv.org/abs/1802.06916)); 26 undirected, 91 directed
  and 96 temporal motif types (counts as given by [Lee et al.,
  2024](https://arxiv.org/abs/2401.08878)).
- Complexity status: polynomial for fixed pattern size; sampling for scale.
- Reduces to a graph problem? No: the patterns are defined by which
  intersections of edges are empty.
- Sources that treat it: the papers above.
- Survey labels: H05; the counting side is closer to H16.

##### 34. Dynamical processes on hypergraphs
- Scope: models in which the state of a vertex changes through its edges.
- Canonical problems: contagion and spreading; synchronisation;
  diffusion; threshold and opinion dynamics; games.
- Landmark algorithms and results: simplicial contagion with a
  discontinuous transition and bistability ([Iacopini et al.,
  2019](https://arxiv.org/abs/1810.07031)); social contagion on
  arbitrary hypergraphs, with first- and second-order transitions and
  hysteresis ([de Arruda et al.,
  2020](https://arxiv.org/abs/1909.11154)); a master stability function
  for synchronisation on simplicial complexes ([Gambuzza et al.,
  2020](https://arxiv.org/abs/2004.03913)); the expansion eigenvalue as
  a predictor of dynamics ([Landry and Restrepo,
  2022](https://arxiv.org/abs/2109.01099)); the review's coverage of
  diffusion, spreading, synchronisation and games ([Battiston et al.,
  2020](https://arxiv.org/abs/2006.01764)).
- Complexity status: simulation and mean-field analysis, not combinatorial algorithms.
- Reduces to a graph problem? No; the non-pairwise term is the object of study.
- Sources that treat it: the papers above; Bick et al. §5.
- Survey labels: H11.

##### 35. Random models, null models and generators
- Scope: probability distributions over hypergraphs, for theory, for
  significance testing and for synthetic data.
- Canonical problems: uniform random hypergraphs and their thresholds;
  configuration models; Chung–Lu models; block models; growth models;
  sampling a sub-hypergraph.
- Landmark algorithms and results: component structure of random
  hypergraphs with mixed edge sizes, with a double jump at average
  degree 1 `[secondary]` ([Schmidt and Shamir,
  1985](https://doi.org/10.1007/BF02579445)); random tripartite
  hypergraphs solved exactly ([Ghoshal et al.,
  2009](https://arxiv.org/abs/0903.0419)); configuration models that fix
  the degree and edge-size sequences, sampled by Markov chain Monte
  Carlo ([Chodrow, 2019](https://arxiv.org/abs/1902.09302));
  configuration model and canonical ensemble of simplicial complexes
  ([Courtney and Bianconi, 2016](https://arxiv.org/abs/1602.04110));
  Erdős–Rényi, Chung–Lu and block two-level analogues used as null
  models ([Aksoy et al.](https://arxiv.org/abs/1906.11295)); block and
  planted-partition models ([Chodrow et
  al.](https://arxiv.org/abs/2101.09611); [Ghoshdastidar and
  Dukkipati](https://arxiv.org/abs/1505.01582)); a catalogue of sixteen
  generators, static and dynamic, for whole hypergraphs and for samples
  ([Lee et al., 2024](https://arxiv.org/abs/2401.08878)); thresholds for
  Hamilton cycles in random hypergraphs ([Kühn and
  Osthus](https://arxiv.org/abs/1402.4268) §5.2).
- Complexity status: sampling is polynomial per step; mixing times are
  not stated in the sources read.
- Reduces to a graph problem? Models can be written on the bipartite
  incidence graph (Aksoy et al.), but a null model on the projected
  graph answers a different question (Chodrow).
- Sources that treat it: the papers above; Battiston et al. §IV.
- Survey labels: H13.

##### 36. Temporal, dynamic and streaming hypergraphs
- Scope: hypergraphs whose edges carry times, arrive in a stream or change.
- Canonical problems: temporal patterns (repetition, locality,
  reinforcement, persistence, densification, shrinking diameter);
  prediction of new edges; maintenance of a structure under updates;
  one-pass partitioning; visualisation over time.
- Landmark algorithms and results: twelve dynamic patterns ([Lee et al.,
  2024](https://arxiv.org/abs/2401.08878)); temporal structure of group
  interactions ([Cencetti et al.,
  2020](https://arxiv.org/abs/2010.03404)); simplicial closure and
  higher-order link prediction ([Benson et al.,
  2018](https://arxiv.org/abs/1802.06916)); densest subsets under
  updates ([Hu, Wu, Chan,
  2017](https://doi.org/10.1145/3132847.3132907)); streaming
  partitioning ([Çatalyürek et al.,
  2022](https://arxiv.org/abs/2205.13202) §5.4.4); dynamic directed
  hypergraphs (area 11).
- Complexity status: varies; no common model of updates across the sources.
- Reduces to a graph problem? Not addressed by the sources read.
- Sources that treat it: the papers above; [Fischer et
  al.](https://arxiv.org/abs/2107.13936) (dynamic visualisation).
- Survey labels: no label.

##### 37. Learning on hypergraphs
- Scope: statistical learning where the hypergraph is the data or the regulariser.
- Canonical problems: transductive classification; embedding; hypergraph
  neural networks; construction of a hypergraph from data; hyperedge
  prediction.
- Landmark algorithms and results: learning with hypergraphs ([Zhou et
  al., 2006](https://doi.org/10.7551/mitpress/7503.003.0205));
  hypergraph neural networks with a hyperedge convolution ([Feng et al.,
  2018](https://arxiv.org/abs/1809.09401)); a taxonomy of embedding
  methods into spectral, proximity-preserving and neural families
  ([Antelmi et al., 2023](https://doi.org/10.1145/3605776)); hypergraph
  generation and learning methods ([Gao et al.,
  2020](https://doi.org/10.1109/TPAMI.2020.3039374)).
- Complexity status: outside combinatorial complexity.
- Reduces to a graph problem? Disputed: Agarwal et al. say yes for the
  early formulations, Hein et al. say graph approximations lose
  structure.
- Sources that treat it: the papers above.
- Survey labels: no label.

##### 38. Isomorphism, automorphisms and sub-hypergraph matching
- Scope: deciding whether two hypergraphs are the same up to renaming,
  and finding copies of one in another.
- Canonical problems: hypergraph isomorphism; coloured hypergraph
  isomorphism; canonical form; automorphism group; sub-hypergraph
  matching; homomorphisms.
- Landmark algorithms and results: isomorphism in time simply
  exponential in the number of vertices, where the input itself may be
  exponentially large ([Luks,
  1999](https://doi.org/10.1145/301250.301427)); a fixed-parameter
  algorithm for coloured hypergraph isomorphism, (2^b·N)^O(1) with b the
  largest colour class ([Arvind et al.,
  2015](https://doi.org/10.1007/s00453-013-9787-y)); (n + m)^O((log
  d)^c) for groups with restricted composition factors, the fastest
  general test known to its author, improving n^O(d)·m^O(1) by
  Schweitzer and Wiebking ([Neuen,
  2020](https://arxiv.org/abs/2002.06997)); matching by hyperedge
  instead of by vertex ([Yang et al.,
  2023](https://arxiv.org/abs/2302.06119)); homomorphisms and categories
  of hypergraphs ([Ouvrard](https://arxiv.org/abs/2002.05014) §12).
- Complexity status: no polynomial algorithm known; sub-hypergraph
  matching is NP-hard `[unverified]`.
- Reduces to a graph problem? Isomorphism of hypergraphs is
  colour-preserving isomorphism of incidence graphs `[inference]`, but
  the bounds above are in terms of the vertex count alone, which a graph
  reduction does not give.
- Sources that treat it: the papers above.
- Survey labels: H16.

##### 39. Products and factorisation
- Scope: hypergraphs built from two factors, and the inverse problem.
- Canonical problems: the hypergraph analogues of the Cartesian, direct,
  strong and lexicographic products; the square product; prime factor
  decomposition; behaviour of invariants under products.
- Landmark algorithms and results: a survey showing that most hypergraph
  products generalise one of the four standard graph products and that
  the most studied one, the square product, does not; 2-sections and
  L2-sections as tools for factorisation ([Hellmuth, Ostermeier,
  Stadler, 2012](https://doi.org/10.1007/s11786-012-0109-6));
  transversal number of product hypergraphs (Berge ch. 3).
- Complexity status: not stated in the abstract read.
- Reduces to a graph problem? Partly, through the L2-section, a coloured
  graph (Hellmuth et al.).
- Sources that treat it: Hellmuth et al.; Berge ch. 3.
- Survey labels: no label.

##### 40. Realisability, enumeration and designs
- Scope: which hypergraphs exist with given parameters, and how to list or count them.
- Canonical problems: is a vector the degree sequence of a k-uniform
  hypergraph; generate hypergraphs with given degrees; existence and
  classification of designs.
- Landmark algorithms and results: deciding whether a vector is the
  degree sequence of a 3-uniform hypergraph is NP-complete ([Deza et
  al., 2019](https://arxiv.org/abs/1901.02272)); designs exist whenever
  the divisibility conditions hold, for large orders ([Keevash,
  2014](https://arxiv.org/abs/1401.3665)); block designs coloured as
  mixed hypergraphs ([Voloshin, 2002](https://doi.org/10.1090/fim/017)).
- Complexity status: NP-complete realisability; classification of
  designs not read today.
- Reduces to a graph problem? No source read gives one.
- Sources that treat it: the papers above.
- Survey labels: H16 for designs; realisability sits between H13 and H16.

##### 41. Simplicial complexes and topology
- Scope: hypergraphs closed under taking non-empty subsets of an edge,
  and their algebraic topology.
- Canonical problems: boundary matrices; homology and Betti numbers;
  persistent homology of a filtration; Hodge Laplacians; conversion
  between a complex and its facets.
- Landmark algorithms and results: the definition of a simplicial
  complex as a subset-closed hypergraph, homology and Hodge theory
  ([Bick et al., 2023](https://arxiv.org/abs/2104.11329)); computation
  of persistent homology, with benchmarks ([Otter et al.,
  2017](https://arxiv.org/abs/1506.08903)); the normalised Hodge
  1-Laplacian ([Schaub et al., 2020](https://arxiv.org/abs/1807.05044));
  Hasse diagrams and facet lists as the links to bipartite graphs and
  hypergraphs ([Battiston et al.,
  2020](https://arxiv.org/abs/2006.01764)); measures of how far a
  hypergraph is from a complex ([Landry et al.,
  2024](https://arxiv.org/abs/2308.13918)).
- Complexity status: polynomial matrix reductions; cost grows with the
  number of simplices.
- Reduces to a graph problem? No; the line is drawn at downward closure:
  every complex is a hypergraph, a hypergraph is a complex only if
  closed, and closing it adds faces that were not observed (Battiston et
  al.; Bick et al.).
- Sources that treat it: the papers above; Ouvrard §13; Joslyn et al.
- Survey labels: H12.

##### 42. Variant models and adjacent structures
- Scope: structures next to hypergraphs and where the literature separates them.
- Canonical problems: none shared; each variant redefines incidence.
- Where the lines are drawn: *oriented hypergraphs* sign each incidence
  and extend signed graphs, with balanced, balanceable and unbalanceable
  families ([Rusnak, 2013](https://arxiv.org/abs/1210.0943)); *chemical
  hypergraphs* split an edge into inputs and outputs and have their own
  Laplacians ([Jost and Mulas, 2019](https://arxiv.org/abs/1804.01474));
  *edge-dependent vertex weights* weight each incidence ([Chitra and
  Raphael, 2019](https://arxiv.org/abs/1905.08287)); *multi-hypergraphs*
  repeat edges ([Pearson and Zhang,
  2012](https://arxiv.org/abs/1209.5614); Ouvrard); *set systems* is the
  name used when only the family of sets matters, as in discrepancy
  ([Bansal, 2010](https://arxiv.org/abs/1002.2259)); *Sperner families*,
  also called simple hypergraphs or clutters, forbid nested edges
  ([Eiter and Gottlob,
  1995](https://doi.org/10.1137/S0097539793250299)); *matroids* enter
  Berge's book as an appendix on matchings and colourings; *designs* are
  highly regular uniform hypergraphs ([Keevash,
  2014](https://arxiv.org/abs/1401.3665)); *simplicial complexes* are
  area 41; hypergraph grammars appear as an application in Ouvrard §16;
  "generalized hypergraphs" is a future direction in Lee et al. §6.3
  (heading only).
- Complexity status: not applicable.
- Reduces to a graph problem? Each is an annotated incidence graph
  `[inference]`; the annotations differ.
- Sources that treat it: the papers above.
- Survey labels: no label.

##### 43. Extremal and probabilistic theory
- Scope: how large or dense a hypergraph can be without containing a
  configuration, and what random hypergraphs look like.
- Canonical problems: Turán numbers; Ramsey numbers; regularity and
  counting lemmas; containers; Dirac-type thresholds; intersecting
  families; existence of designs.
- Landmark algorithms and results: the Turán problem, open even for the
  tetrahedron ([Keevash,
  2011](https://doi.org/10.1017/CBO9781139004114.004)); Ramsey bounds
  ([Conlon, Fox, Sudakov, 2008](https://arxiv.org/abs/0808.3760));
  hypergraph regularity ([Gowers,
  2007](https://arxiv.org/abs/0710.3032)); containers ([Saxton and
  Thomason, 2012](https://arxiv.org/abs/1204.6595); [Balogh, Morris,
  Samotij, 2012](https://arxiv.org/abs/1204.6530)); Dirac-type theorems
  for Hamilton ℓ-cycles ([Kühn and Osthus,
  2014](https://arxiv.org/abs/1402.4268)); Kruskal–Katona, intersecting
  families and Kneser's problem in Berge ch. 1 and 4.
- Complexity status: existence theorems; few algorithms.
- Reduces to a graph problem? No.
- Sources that treat it: the papers above.
- Survey labels: no label.

##### 44. Drawing, visualisation and planarity
- Scope: pictures of hypergraphs and the structural conditions for
  drawing them without crossings.
- Canonical problems: subset-standard drawings (Euler and Venn style);
  edge-standard drawings; Zykov representation; extra-node (incidence)
  drawings; planar supports; matrix and timeline views.
- Landmark algorithms and results: two notions of hypergraph planarity
  ([Johnson and Pollak, 1987](https://doi.org/10.1002/jgt.3190110306));
  drawing in the edge standard by reduction to graph drawing ([Mäkinen,
  1990](https://doi.org/10.1080/00207169008803875)); planar supports,
  with polynomial tests for path, cycle, tree and bounded-degree tree
  supports ([Buchin et al., 2011](https://doi.org/10.7155/jgaa.00237));
  subdivision drawings `[secondary]` ([Kaufmann et al.,
  2009](https://doi.org/10.1007/978-3-642-00219-9_39)); path-based
  supports `[secondary]` ([Brandes et al.,
  2012](https://doi.org/10.1016/j.jda.2011.12.009)); set visualisation
  in six categories ([Alsallakh et al.,
  2016](https://doi.org/10.1111/cgf.12722)); fourteen hypergraph
  visualisation approaches in node-link, timeline and matrix classes,
  none scaling past about a thousand entities ([Fischer et al.,
  2021](https://arxiv.org/abs/2107.13936)); the standards described in
  [Ouvrard](https://arxiv.org/abs/2002.05014) §11.
- Complexity status: existence of a planar support is NP-complete
  (Johnson and Pollak; Buchin et al.).
- Reduces to a graph problem? The edge standard and the extra-node
  drawing do; subset-standard drawings and planar supports do not.
- Sources that treat it: the papers above.
- Survey labels: H14.

##### 45. Exchange formats and storage
- Scope: how a hypergraph is written to a file or held in memory.
- Canonical problems: a common file format; representations: incidence
  matrix, incidence function, indexed family of sets, bipartite graph,
  list of pins per net.
- Landmark algorithms and results: the Hypergraph Interchange Format,
  proposed because each software package has its own data
  representation, covering undirected hypergraphs, directed hypergraphs
  and abstract simplicial complexes ([Coll et al.,
  2025](https://arxiv.org/abs/2507.11520)); the net-and-pin vocabulary
  of the partitioning literature ([Çatalyürek et al.,
  2022](https://arxiv.org/abs/2205.13202)).
- Complexity status: not applicable. The literature read today says
  little: formats are documented by tools, not by papers.
- Reduces to a graph problem? Storage as a bipartite graph is lossless
  when the two sides are marked (area 1).
- Sources that treat it: Coll et al.; representation sections of
  Ouvrard, Battiston et al. and Torres et al.
- Survey labels: H15.


#### Areas with mature practical algorithms

"Mature" here means that a source read today states a concrete algorithm
with a bound or reports an implementation evaluated on real inputs.

- Derived graphs, connectivity, components, blocks (areas 1, 2, 4, 6):
  direct or through the incidence graph ([Bahmanian and
  Šajna](https://arxiv.org/abs/1504.04274)); s-line graphs with parallel
  algorithms ([Liu et al.](https://arxiv.org/abs/2201.11326)).
- Directed hypergraph traversal and shortest B-paths (areas 9, 10):
  linear-time visits and Dijkstra-like procedures with stated bounds
  ([Gallo et al.](https://doi.org/10.1016/0166-218X%2893%2990045-P)); K
  shortest hyperpaths ([Nielsen et
  al.](https://doi.org/10.1016/j.cor.2003.11.014)).
- Minimal transversal generation (area 14): about twenty algorithms
  compared experimentally ([Gainer-Dewar and
  Vera-Licona](https://arxiv.org/abs/1601.02939)); large-scale methods
  ([Murakami and Uno](https://arxiv.org/abs/1102.3813)).
- Greedy and local-search covering and packing (areas 13, 15): greedy
  set cover and k-set packing local search with proven ratios
  ([Feige](https://doi.org/10.1145/285055.285059); [Hurkens and
  Schrijver](https://doi.org/10.1137/0402008)).
- α-acyclicity testing and acyclic query evaluation (areas 19, 21):
  linear time ([Tarjan and
  Yannakakis](https://doi.org/10.1137/0213035)); hypertree
  decompositions of bounded width, with implementations and a benchmark
  ([Fischl et al.](https://arxiv.org/abs/1811.08181)).
- Minimum cut (area 22):
  [Lawler](https://doi.org/10.1002/net.3230030306), [Klimmek and
  Wagner](https://doi.org/10.17169/refubium-23083), [Chekuri and
  Xu](https://arxiv.org/abs/1607.08682).
- Balanced partitioning (area 23): the most engineered area of all;
  multilevel, n-level, flow-based, memetic, streaming, shared-memory,
  distributed and GPU methods
  ([survey](https://arxiv.org/abs/2205.13202)).
- Spectral clustering through a normalised Laplacian (area 25) ([Zhou et
  al.](https://doi.org/10.7551/mitpress/7503.003.0205)); modularity
  maximisation with Louvain-type algorithms (area 30) ([Chodrow et
  al.](https://arxiv.org/abs/2101.09611)).
- Core decomposition by peeling and local algorithms (area 32) ([Arafat
  et al.](https://arxiv.org/abs/2301.06426)); motif counting (area 33)
  ([Lee et al.](https://arxiv.org/abs/2003.01853)); configuration-model
  sampling by Markov chain Monte Carlo (area 35)
  ([Chodrow](https://arxiv.org/abs/1902.09302)).
- Persistent homology of simplicial complexes (area 41), with
  benchmarked implementations ([Otter et
  al.](https://arxiv.org/abs/1506.08903)).

#### Areas that are mainly theoretical

- Extremal and probabilistic theory (area 43): Turán, Ramsey,
  regularity, containers, existence of designs.
- Tensor spectral theory of uniform hypergraphs (area 27): the basic
  computations are NP-hard ([Hillar and
  Lim](https://arxiv.org/abs/0911.1393)).
- Non-linear Laplacians, Cheeger inequalities and sparsifier existence (areas 24, 26).
- Generalised, fractional and submodular width (area 20): recognition is
  NP-complete already for width 2 ([Gottlob et
  al.](https://arxiv.org/abs/2002.05239)).
- The complexity status of monotone dualization (area 14):
  quasi-polynomial, not known to be polynomial.
- Hypergraph isomorphism bounds (area 38); hypergraph k-cut (area 22);
  Hamilton cycles of Dirac type (area 7).
- The polyhedral theory of balanced, normal, Mengerian and unimodular
  hypergraphs, the König property, fractional transversals, Hall-type
  theorems (areas 15, 18).
- Connectivity augmentation, orientation and tree packing (area 8);
  products and factorisation (area 39); degree-sequence realisability
  (area 40); oriented hypergraphs (area 42).

#### Problems that are genuinely hypergraph problems

Each entry names a problem that no reduction to the incidence graph, the
2-section or the line graph solves without loss, and the source that
says so.

- **Balanced partitioning with cut-net or connectivity objectives.** The
  graph model of a sparse matrix does not measure the true communication
  volume, the hypergraph models do ([Çatalyürek and
  Aykanat](https://doi.org/10.1109/71.780863)); no graph with positive
  edge weights has the same minimum-cut properties as a general
  hypergraph `[secondary]` ([Ihler, Wagner,
  Wagner](https://doi.org/10.1016/0020-0190%2893%2990115-P)).
- **Generation of all minimal transversals.** No algorithm with
  output-polynomial total time, incremental-polynomial time or
  polynomial delay is known in general, and recognition of the
  transversal hypergraph is quasi-polynomial with open polynomial status
  ([Gainer-Dewar and Vera-Licona](https://arxiv.org/abs/1601.02939);
  [Eiter, Makino, Gottlob](https://doi.org/10.1016/j.dam.2007.04.017));
  for graphs, maximal independent sets are generated with polynomial
  delay `[secondary]` ([Johnson et
  al.](https://doi.org/10.1016/0020-0190%2888%2990065-8)).
- **Degrees of acyclicity.** α-, β- and γ-acyclicity coincide on graphs
  and separate only on hypergraphs; Berge-acyclicity, the one notion
  that is acyclicity of the incidence graph, is the most restrictive
  ([Brault-Baron](https://arxiv.org/abs/1403.7076);
  [Fagin](https://doi.org/10.1145/2402.322390)).
- **Hypertree-style width.** For constraints of unbounded arity the
  treewidth of the underlying graph is not the right measure of
  tractability ([Marx](https://arxiv.org/abs/0911.0801)); the worst-case
  output size of a join is governed by the fractional edge cover number
  of the hypergraph ([Atserias, Grohe,
  Marx](https://arxiv.org/abs/1711.03860)).
- **Hyperpaths in directed hypergraphs.** A B-path is a sub-hypergraph,
  not a vertex sequence; in B-graphs the max-flow min-cut equalities
  weaken to inequalities and minimum cut is NP-hard; minimum-cardinality
  B-path is NP-hard ([Gallo et
  al.](https://doi.org/10.1016/0166-218X%2893%2990045-P)). The
  transitive reduction of reachability has superlinear size, unlike in
  directed graphs ([Allamigeon](https://arxiv.org/abs/1112.1444)).
- **Euler tours.** The flag-traversing tour is an Euler tour of the
  incidence graph, but an Euler tour of the hypergraph is NP-complete to
  decide ([Bahmanian and Šajna](https://arxiv.org/abs/1608.01040)).
- **High-order walk measures.** s-triangles and other triadic s-measures
  cannot be recovered from the s-line graphs, and the vertex and edge
  views give different s-components ([Aksoy et
  al.](https://arxiv.org/abs/1906.11295)).
- **Null models and significance testing.** Randomising in hypergraph
  space and in the projected graph give different statistical
  conclusions ([Chodrow](https://arxiv.org/abs/1902.09302)).
- **Core decomposition.** Reductions to the clique or the bipartite
  graph are, per the source, not meaningful in some applications and
  inefficient ([Arafat et al.](https://arxiv.org/abs/2301.06426)).
- **Modularity.** Strict hypergraph modularity and modularity of the
  2-section lead to different partitions ([Kamiński et
  al.](https://arxiv.org/abs/1810.04816)).
- **Laplacians that see the whole edge.** The cut-preserving hypergraph
  Laplacian is non-linear ([Chan et
  al.](https://arxiv.org/abs/1605.01483); [Kapralov et
  al.](https://arxiv.org/abs/2106.02353)); methods that replace the
  hypergraph by a graph are approximations ([Hein et
  al.](https://arxiv.org/abs/1312.5179)). Counter-evidence, to be
  weighed: several learning formulations on hypergraphs reduce to the
  same graph problem ([Agarwal et
  al.](https://doi.org/10.1145/1143844.1143847)), and a random walk
  whose vertex weights do not depend on the edge is a random walk on a
  graph ([Chitra and Raphael](https://arxiv.org/abs/1905.08287)).
- **Tensor eigenvalues of uniform hypergraphs.** NP-hard, with no matrix
  substitute ([Hillar and Lim](https://arxiv.org/abs/0911.1393); [Cooper
  and Dutle](https://arxiv.org/abs/1106.4856)).
- **Realisability of degree sequences.** NP-complete for 3-uniform
  hypergraphs ([Deza et al.](https://arxiv.org/abs/1901.02272)).
- **Matching and packing.** k-set packing and 3-dimensional matching are
  NP-complete ([Cygan](https://arxiv.org/abs/1304.1424)); the graph case
  k = 2 is the tractable one `[unverified]`.
- **Tight Hamilton cycles** remain NP-hard even at high minimum degree
  ([Garbe and Mycroft](https://arxiv.org/abs/1609.03101)).
- **Planar supports.** Deciding whether a hypergraph has a planar
  support is NP-complete ([Johnson and
  Pollak](https://doi.org/10.1002/jgt.3190110306); [Buchin et
  al.](https://doi.org/10.7155/jgaa.00237)); by contrast, drawing in the
  edge standard reduces to graph drawing
  ([Mäkinen](https://doi.org/10.1080/00207169008803875)).
- **Spanning trees of hypergraphs** (area 8) and **simpliciality and
  encapsulation** (area 31), which are defined by containment between
  edges and vanish in every derived graph `[inference]`.

#### Label gaps

Proposed labels continue this survey's numbering.

| Gap | What the labels do today | Proposed label |
|---|---|---|
| Classes of hypergraphs and their recognition: Helly, conformal, König property, balanced, totally balanced, normal, unimodular, Mengerian, arboreal (area 18) | no label; H07 and H08 touch it only through their problems | H17 Classes and recognition |
| Generation of all minimal transversals, monotone dualization (area 14) | merged into H07 with single-optimum problems; different algorithms and a different complexity theory | H18 Transversal generation and dualization |
| Sub-structures, operations, products, factorisation (areas 3, 39) | H01 covers conversions only | H19 Operations, sub-structures and products |
| Eulerian and Hamiltonian structures (area 7) | no label | H20 Tours and Hamiltonian structures |
| Spanning trees, Steiner trees, tree packing, orientation, augmentation (area 8) | no label | H21 Spanning structures and connectivity design |
| Algorithms that consume a decomposition: acyclic joins, constraint satisfaction, model counting, worst-case optimal joins (area 21) | H08 names decompositions, not their use | H22 Decomposition-based evaluation |
| Cut and spectral sparsification, sketching (area 24) | falls between H06 and H09 | H23 Sparsification and sketching |
| Dynamic, temporal and streaming hypergraphs (areas 11, 36) | H11 means processes *on* a hypergraph; dynamic directed-hypergraph maintenance is hidden in H10 | H24 Dynamic, temporal and streaming |
| Learning on hypergraphs: hyperedge prediction, embedding, neural networks (area 37) | no label | H25 Learning and prediction |
| Variant models: oriented hypergraphs, edge-dependent vertex weights, multiset or ordered hyperedges (area 42) | no label | H26 Variant incidence models |
| Extremal and probabilistic theory (area 43) | no label; not algorithmic, kept as a boundary marker | H27 Extremal and probabilistic theory |

Blurs inside existing labels:

- H02 holds three things with different algorithms: Berge connectivity
  (incidence graph), s-connectivity (s-line graphs) and separation
  (blocks, cut vertices and edges).
- H05 holds degrees, cores, motifs, assortativity and nestedness; cores
  and dense sub-hypergraphs (area 32) and motif counting (area 33) are
  separate algorithmic areas.
- H06 holds three unrelated spectral theories: Laplacians of derived
  graphs (area 25), non-linear Laplacians (area 26) and tensor spectra
  (area 27). H01 also lists the incidence matrix.
- H07 holds five families: transversals and covers, matchings and
  packings, independent sets, colourings, and their fractional
  relaxations.
- H09 holds minimum cut (exact, polynomial) and balanced partitioning
  (NP-hard, heuristic); generalised splitting functions fit neither
  cleanly.
- H10 holds everything directed: reachability, shortest hyperpaths,
  closure and minimal covers, strongly connected components, flows and
  cuts, dynamic maintenance.
- H11 puts random walks, which define Laplacians and centralities,
  together with contagion and synchronisation.
- H16 puts isomorphism together with enumeration and design theory;
  sub-hypergraph matching and degree sequences have no clear home.
- Hypergraph planarity is a structural property that sits between H14
  and the proposed H17.

#### Could not check

- **Monographs.** Bretto's book on Springer's site (HTTP 503 for the
  book, chapter and front-matter pages): only chapter titles, from
  Crossref. Berge, *Graphs and Hypergraphs* (ScienceDirect, HTTP 403):
  not used. Duchet, "Hypergraphs", *Handbook of Combinatorics* vol. 1,
  ch. 7, pp. 381–432: only the bibliographic record, through a search
  summary; contents not read and not used. Voloshin, *Introduction to
  Graph and Hypergraph Theory*: the publisher's page is gone and the
  catalogue record has no contents. Schrijver, *Combinatorial
  Optimization: Polyhedra and Efficiency*, Part VIII on hypergraphs
  (author's page returned 404); Cornuéjols, *Combinatorial Optimization:
  Packing and Covering*; Colbourn and Dinitz, *Handbook of Combinatorial
  Designs*; Oxley, *Matroid Theory*: not opened.
- **Directed hypergraphs.** The publisher's page of Gallo et al. and a
  repository copy returned 403; the text read is the authors' revised
  manuscript of October 1992, which may differ from the printed article.
  Ausiello and Laura's survey (2017) could not be opened: everything
  attributed to it is `[secondary]`. The same holds for Ausiello,
  Franciosa, Frigioni (2001); Ausiello, Italiano, Nanni (1990); Thakur
  and Tripathi (2009); Alimonti et al. (2011); Bérczi and Bérczi-Kovács
  (2017); Cambini, Gallo, Scutellà (1997); Ramalingam and Reps (1996).
  Not retrieved at all: Knuth, "A generalization of Dijkstra's
  algorithm" (1977); Dowling and Gallier (1984), known here only as
  cited by Gallo et al.; Frank, Király, Király on orientation (2003);
  Nguyen and Pallottino on transit hyperpaths (1988).
- **No abstract or record available today.** Fredman and Khachiyan
  (1996; the bound is taken from two surveys); Karp (1972); Lovász,
  "Coverings and colorings of hypergraphs" (1973); Dinur, Regev, Smyth
  (2005); Conforti, Cornuéjols, Vušković, "Balanced matrices"; Rödl and
  Ruciński's survey of Dirac-type questions (2010); Karoński and Łuczak
  (2002); Chung, "The Laplacian of a hypergraph" (1993); Feng and Li
  (1996); Walsh, "Hypermaps versus bipartite maps" (1975); Babai and
  Codenotti (FOCS 2008).
- **Rate-limited before retrieval (HTTP 429).** Reff and Rusnak on
  oriented hypergraphs; Drewes, Kreowski, Habel on hyperedge replacement
  grammars; Dewdney on degree sequences; Guha, McGregor, Tench on
  hyperedge connectivity in dynamic streams; fully dynamic core
  decomposition; the hypergraph regularity method of Rödl et al.;
  force-directed hypergraph drawing.
- **Truncated readings.** Every full text was read to at most 100 000
  characters (Lee et al. to 200 000). Not read: the partitioning survey
  from §5.6 on (objective variants, parallel algorithms, experimental
  methodology, formats and benchmarks); Battiston et al. from §III.E on
  (models, dynamics, applications); Bick et al. from §4.2 on; the
  experimental results of Gainer-Dewar and Vera-Licona (§5.3);
  Brault-Baron's treatment of Berge-acyclicity and the end of his
  closure discussion; Lee et al. §6.3; the null-model details of Aksoy
  et al. Abstracts fetched in bulk were read to between 650 and 1100
  characters.
- **Topics for which no source was opened.** Counting and exhaustive
  generation of unlabelled hypergraphs; canonical forms as such; the
  file formats of partitioning tools; ordered hyperedges and hypergraph
  rewriting; b-matching; classification of designs; tree decompositions
  of the incidence graph as against the 2-section.
- **Statements marked `[unverified]`.** NP-completeness of hypergraph
  2-colourability (Lovász, 1973); whether tail and head of a hyperarc
  may intersect; polynomial solvability of the rank-2 matching case;
  NP-hardness of sub-hypergraph matching.
- No page read today contained instructions addressed to the reader.

## Synthesis

Everything in this section is drawn from the survey's inventories and from
the taxonomies above. Each statement names the inventory it rests on. This
edition keeps QuikGraph's alone, so the links that supported the others are
no longer here: see [Limits of this survey](#limits-of-this-survey). Depth
words (partial, substantial, extensive) are the surveyors' judgements
against the definitions under [Labels used](#labels-used).

### Feature matrix

Reading the tables: ● is partial support, ●● substantial, ●●● extensive,
and an empty cell means no support was found. Parentheses mark support
that exists outside the library's released public surface; the notes under
each table say how.

**General-purpose libraries outside .NET**

| Family | NetworkX | igraph | BGL | LEMON | JGraphT | petgraph | rustworkx | Graphs.jl | SageMath | NetworKit | graph-tool | OGDF |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| F01 Traversal and search | ●● | ●● | ●● | ●● | ●● | ●● | ●● | ●● | ●●● | ●● | ●● | ● |
| F02 Shortest paths | ●●● | ●●● | ●● | ●● | ●●● | ●● | ●● | ●● | ●●● | ●● | ●●● | ●● |
| F03 Connectivity and components | ●●● | ●●● | ●● | ●● | ●● | ●● | ●● | ●● | ●●● | ●● | ●●● | ●●● |
| F04 Spanning trees, arborescences, Steiner trees | ●●● | ●● | ●● | ● | ●● | ●● | ● | ●● | ●●● | ●● | ●●● | ●●● |
| F05 Flows and cuts | ●●● | ●● | ●● | ●●● | ●●● | ● | ● | ● | ●● | ●● | ●●● | ●●● |
| F06 Matching and assignment | ●● | ● | ●● | ●● | ●●● | ● | ● | (●●) | ●● | ● | ●● | ●● |
| F07 Cycles, Eulerian and Hamiltonian structures | ●● | ●● | ●● | ●● | ●●● | ● | ●● | ●● | ●●● | (●) | ●●● | ● |
| F08 DAGs and orderings | ●●● | ● | ● | ● | ●● | ●● | ●●● | ●● | ●● | ● | ●●● | ● |
| F09 Tree algorithms | ●● | ● |  |  | ●●● |  |  | ● | ● |  | ●● | ● |
| F10 Colouring | ●● | ● | ● | ● | ●● | ● | ●● | ● | ●●● | ● | ●● | ●● |
| F11 Cliques, independent sets, covers, cores | ●●● | ●●● | ● | ● | ●● | ● | ● | ●● | ●●● | ●● | ●●● | ● |
| F12 Planarity and embeddings | ●● |  | ●● | ●● | ●● |  | ● | ● | ●●● | ● | ●● | ●●● |
| F13 Isomorphism, automorphism, edit distance | ●●● | ●●● | ●● |  | ●● | ● | ●● | ●● | ●●● | (●) | ●●● |  |
| F14 Centrality and link analysis | ●●● | ●●● | ●● |  | ●● | ● | ●● | ●● | ●● | ●●● | ●●● | ● |
| F15 Community detection and clustering | ●●● | ●●● | ● |  | ●● |  |  | ●● |  | ●●● | ●●● | ● |
| F16 Distance and structural measures | ●●● | ●●● | ●● |  | ●● |  | ● | ●● | ●●● | ●●● | ●●● | ● |
| F17 Graph classes and recognition | ●● | ●● | ● | ● | ●● | ● | ● | ● | ●●● | ● | ●● | ● |
| F18 Decompositions and width parameters | ● | ● | ● |  | ● |  | ● |  | ●●● |  | ● | ●●● |
| F19 Operators, products, transformations, views | ●●● | ●●● | ● | ●● | ●● | ● | ●● | ●● | ●●● | ● | ●●● | ●● |
| F20 Link prediction and vertex similarity | ●● | ●● |  |  | ●● |  |  |  | ● | ●●● | ●●● |  |
| F21 Spectral and random-walk methods | ●●● | ●● | ● |  | ● |  | ● | ●● | ●● | ●● | ●●● |  |
| F22 Partitioning | ● |  |  |  |  |  |  | ● |  | ● | ● |  |
| F23 Hard optimisation and approximation | ●● | ● | ● | ●● | ●● |  | ● | ● | ●● | ● | ●● | ●● |
| F24 Dynamic, temporal and streaming | ● |  | ● |  | ● | ● |  | ● |  | ●●● | ● | ● |
| F25 Layout and drawing | ● | ●●● | ● | ● | ● |  | ●● | (●) | ●● | ● | ●●● | ●●● |
| F26 Enumeration and counting | ●● | ●●● | ● |  | ● | ● | ● | ● | ●●● | ● | ●●● | ● |
| F27 Hypergraph-specific algorithms |  |  |  |  |  |  |  |  | (●●) |  |  | ● |

- Graphs.jl: matching and layout come from satellite packages, not from
  the core package.
- NetworKit: its cycle algorithms exist only on the development branch, and
  its isomorphism test only in the C++ interface.
- SageMath: hypergraphs are a separate incidence-structure module, shown in
  the hypergraph table.
- LEMON: isomorphism exists only in unreleased code and is not shown.

**.NET: the five libraries named for the survey**

| Family | QuikGraph | MSAGL | OR-Tools (.NET surface) | Satsuma | Advanced.Algorithms |
|---|:-:|:-:|:-:|:-:|:-:|
| F01 Traversal and search | ●● |  |  | ● | ● |
| F02 Shortest paths | ●● | ● |  | ●● | ●● |
| F03 Connectivity and components | ●● | ● |  | ●● | ●● |
| F04 Spanning trees, arborescences, Steiner trees | ● | ● |  | ● | ● |
| F05 Flows and cuts | ● | (●) | ●● | ●● | ●● |
| F06 Matching and assignment | ● |  | ● | ● | ● |
| F07 Cycles, Eulerian and Hamiltonian structures | ● | (●) |  | ● | ● |
| F08 DAGs and orderings | ●● | ● |  | ● | ● |
| F09 Tree algorithms | ● |  |  |  |  |
| F10 Colouring | ● |  |  |  | ● |
| F11 Cliques, independent sets, covers, cores | ● |  |  | (●) | ● |
| F12 Planarity and embeddings |  |  |  |  |  |
| F13 Isomorphism, automorphism, edit distance |  |  |  | (●) |  |
| F14 Centrality and link analysis | ● | (●) |  |  |  |
| F15 Community detection and clustering |  |  |  |  |  |
| F16 Distance and structural measures |  |  |  |  |  |
| F17 Graph classes and recognition |  |  |  | ● |  |
| F18 Decompositions and width parameters |  |  |  |  |  |
| F19 Operators, products, transformations, views | ● |  |  | ●● |  |
| F20 Link prediction and vertex similarity |  |  |  |  |  |
| F21 Spectral and random-walk methods | ● | ● |  |  |  |
| F22 Partitioning | ● |  |  |  |  |
| F23 Hard optimisation and approximation | ● |  |  | ● | ● |
| F24 Dynamic, temporal and streaming | ● |  |  |  |  |
| F25 Layout and drawing |  | ●●● |  | ● |  |
| F26 Enumeration and counting |  |  |  |  |  |
| F27 Hypergraph-specific algorithms |  |  |  |  |  |

- MSAGL: the parenthesised algorithms are internal to the layout engine and
  are not public API.
- OR-Tools: the column shows what the .NET package exposes, which is three
  classes. The C++ module holds more.
- QuikGraph has had no release since 2022-07-04, and Satsuma none since
  2016 and no NuGet package of its own.
- Satsuma: the parenthesised families exist only on its development
  branch and in the community port.

**.NET: packages found by the NuGet sweep**

| Family | Net.Code.Graph | Yog.FSharp | Kemsekov.GraphSharp | Graphity |
|---|:-:|:-:|:-:|:-:|
| F01 Traversal and search | ●● | ●● | ● | ●● |
| F02 Shortest paths | ●●● | ●●● | ● |  |
| F03 Connectivity and components | ●●● | ●● | ●● | ●●● |
| F04 Spanning trees, arborescences, Steiner trees | ●● | ●● | ● |  |
| F05 Flows and cuts | ● | ●● | ● |  |
| F06 Matching and assignment | ●● | ●●● |  |  |
| F07 Cycles, Eulerian and Hamiltonian structures | ●● | ●● | ● | ● |
| F08 DAGs and orderings | ●● | ●● | ● | ●● |
| F09 Tree algorithms | ● | ● |  | ●● |
| F10 Colouring | ●● | ●● | ●● |  |
| F11 Cliques, independent sets, covers, cores | ●● | ●● | ● |  |
| F12 Planarity and embeddings |  | ●● |  |  |
| F13 Isomorphism, automorphism, edit distance | ●● | ● | ● |  |
| F14 Centrality and link analysis | ●● | ●●● | ● |  |
| F15 Community detection and clustering | ●● |  |  |  |
| F16 Distance and structural measures | ●● |  | ● |  |
| F17 Graph classes and recognition | ● | ●● |  | ● |
| F18 Decompositions and width parameters |  | ● |  |  |
| F19 Operators, products, transformations, views | ● | ●●● | ●● | ● |
| F20 Link prediction and vertex similarity |  |  |  |  |
| F21 Spectral and random-walk methods | ● |  |  |  |
| F22 Partitioning | ● |  |  |  |
| F23 Hard optimisation and approximation | ● | ● | ● |  |
| F24 Dynamic, temporal and streaming | ● |  |  |  |
| F25 Layout and drawing |  |  | ● |  |
| F26 Enumeration and counting | ● |  |  |  |
| F27 Hypergraph-specific algorithms |  |  |  |  |

- These cells record what each package's documentation names. Nothing was
  run. The Kemsekov.GraphSharp column rests on file names.
- Net.Code.Graph reached 1.1.0 two days before the survey date, has 614
  downloads and claims `net11.0` only. Yog.FSharp is an F# library whose
  API is declared unstable.
- Graph1x is left out: see the introduction to
  [.NET libraries](#net-libraries).

**Supplementary systems**

| Family | Guava | gonum | LEDA | LAGraph | cuGraph | SNAP | Wolfram | Maple | MATLAB | Neo4j GDS |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| F01 Traversal and search | ● | ● | ● | ● | ● | ● | ●● | ● | ● | ● |
| F02 Shortest paths |  | ●● | ●● | ● | ● | ● | ●● | ●● | ●● | ●●● |
| F03 Connectivity and components | ● | ● | ●● | ● | ● | ●● | ●●● | ●● | ●● | ●● |
| F04 Spanning trees, arborescences, Steiner trees |  | ● | ● | (●) | ● |  | ●● | ●● | ● | ●● |
| F05 Flows and cuts |  | ● | ●● | (●) |  | ● | ●● | ● | ● | ● |
| F06 Matching and assignment |  |  | ●●● | (●) | ● |  | ● | ● | ● |  |
| F07 Cycles, Eulerian and Hamiltonian structures | ● | ● | ● |  |  |  | ●●● | ●● | ● |  |
| F08 DAGs and orderings |  | ● | ● |  |  |  | ● | ●● | ● | ● |
| F09 Tree algorithms |  |  |  |  |  |  | ● | ● |  |  |
| F10 Colouring |  | ●● | ● | (●) |  |  | ●● | ●●● |  | ● |
| F11 Cliques, independent sets, covers, cores |  | ● | ● | (●) | ● | ● | ●●● | ●● |  | ● |
| F12 Planarity and embeddings |  |  | ●● |  |  |  | ● | ● |  |  |
| F13 Isomorphism, automorphism, edit distance |  |  | ●● |  |  | ● | ●● | ●● | ● |  |
| F14 Centrality and link analysis |  | ●● |  | ● | ●● | ● | ●●● | ●● | ●● | ●●● |
| F15 Community detection and clustering |  | ●● |  | (●) | ●● | ●● | ●● |  |  | ●●● |
| F16 Distance and structural measures |  | ● |  | (●) |  | ●● | ●● | ●● |  | ● |
| F17 Graph classes and recognition |  |  | ● |  |  |  | ● | ●● |  |  |
| F18 Decompositions and width parameters |  |  |  |  |  |  |  |  |  |  |
| F19 Operators, products, transformations, views | ● | ●● |  |  | ● |  | ●●● | ●●● | ● | ● |
| F20 Link prediction and vertex similarity |  |  |  |  | ●● | ● | ● |  |  | ●● |
| F21 Spectral and random-walk methods |  | ● | ● | (●) | ● | ● | ● | ●● | ● | ● |
| F22 Partitioning |  |  |  |  |  |  | ● |  | ● |  |
| F23 Hard optimisation and approximation |  |  |  |  |  |  | ● | ● |  | ● |
| F24 Dynamic, temporal and streaming |  | ● |  |  |  | ● |  |  |  |  |
| F25 Layout and drawing |  | ● | ●● |  | ● |  | ●●● | ●● | ●● |  |
| F26 Enumeration and counting |  |  |  | ● | ● | ● |  | ● | ● | ● |
| F27 Hypergraph-specific algorithms |  |  |  |  |  |  |  |  |  |  |

- LAGraph: the parenthesised families are in its experimental tier.
- GBBS and Ligra are benchmark programs and SNAP is dormant; the first is
  left out of the table.

**Hypergraph libraries**

| Family | HyperNetX | XGI | Hypergraphx | halp | SimpleHypergraphs.jl | SageMath | KaHyPar / Mt-KaHyPar | OGDF | Topos.Hypergraph (.NET) |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| H01 Representations and conversions | ●● | ●● | ●● | ● | ●● | ●● | ● | ● | ● |
| H02 Walks, connectivity and distance | ●● | ● | ●● |  | ● | ● |  |  | ●● |
| H03 Centrality | ●● | ●●● | ●● |  |  |  |  |  | ● |
| H04 Clustering, community detection, modularity | ●● | ● | ●●● |  | ●● |  | (●) |  | ● |
| H05 Degrees, cores and structural statistics | ● | ●●● | ●●● | ● | ● | ● | ● |  | ● |
| H06 Matrices, Laplacians, spectral methods | ● | ●●● | ●● | ● | ● | ● |  |  |  |
| H07 Transversals, covers, matchings, colourings | ● |  |  |  |  | ●● |  |  |  |
| H08 Acyclicity, decompositions and width |  |  |  |  |  | ● |  |  |  |
| H09 Cuts and partitioning |  |  |  | ● | ● |  | ●●● |  |  |
| H10 Directed-hypergraph algorithms |  |  |  | ●● |  |  |  |  | ● |
| H11 Dynamics and processes | ●● |  | ●● | ● | ● |  |  |  |  |
| H12 Simplicial complexes and topology | ●● | ●● | ● |  |  | (●●) |  |  |  |
| H13 Generators, random models and null models | ● | ●●● | ●●● |  | ●● | ●● |  |  |  |
| H14 Drawing | ●●● | ●● | ●● |  | ●● | ● |  | ● |  |
| H15 I/O | ● | ●● | ●● | ● | ●● | ● | ●● | ● | ● |
| H16 Isomorphism, enumeration, design-theoretic properties |  |  |  |  |  | ●●● |  |  |  |

- SageMath: simplicial complexes are a separate type with no shared
  interface.
- KaHyPar: community detection is an internal step of the partitioner.
- Topos.Hypergraph is a prerelease built for agent memory. Its centrality
  and community functions run on the clique projection, not on the
  hypergraph.

**Families at a glance**

The first two columns count the twelve general-purpose libraries. The last
two give the best depth found in .NET. A parenthesised cell counts as
support, and not as substantial.

| Family | General libraries with support (of 12) | With substantial or extensive support (of 12) | Best among the five named .NET libraries | Best among all .NET packages in the matrices |
|---|:-:|:-:|---|---|
| F01 Traversal and search | 12 | 11 | substantial | substantial |
| F02 Shortest paths | 12 | 12 | substantial | extensive |
| F03 Connectivity and components | 12 | 12 | substantial | extensive |
| F04 Spanning trees, arborescences, Steiner trees | 12 | 10 | partial | substantial |
| F05 Flows and cuts | 12 | 9 | substantial | substantial |
| F06 Matching and assignment | 12 | 7 | partial | extensive |
| F07 Cycles, Eulerian and Hamiltonian structures | 12 | 9 | partial | substantial |
| F08 DAGs and orderings | 12 | 7 | substantial | substantial |
| F09 Tree algorithms | 7 | 3 | partial | substantial |
| F10 Colouring | 12 | 6 | partial | substantial |
| F11 Cliques, independent sets, covers, cores | 12 | 7 | partial | substantial |
| F12 Planarity and embeddings | 10 | 7 | none | substantial |
| F13 Isomorphism, automorphism, edit distance | 10 | 8 | partial | substantial |
| F14 Centrality and link analysis | 11 | 9 | partial | extensive |
| F15 Community detection and clustering | 8 | 6 | none | substantial |
| F16 Distance and structural measures | 10 | 8 | none | substantial |
| F17 Graph classes and recognition | 12 | 5 | partial | substantial |
| F18 Decompositions and width parameters | 8 | 2 | none | partial |
| F19 Operators, products, transformations, views | 12 | 9 | substantial | extensive |
| F20 Link prediction and vertex similarity | 6 | 5 | none | none |
| F21 Spectral and random-walk methods | 9 | 6 | partial | partial |
| F22 Partitioning | 4 | 0 | partial | partial |
| F23 Hard optimisation and approximation | 11 | 6 | partial | partial |
| F24 Dynamic, temporal and streaming | 8 | 1 | partial | partial |
| F25 Layout and drawing | 11 | 5 | extensive | extensive |
| F26 Enumeration and counting | 11 | 4 | none | partial |
| F27 Hypergraph-specific algorithms | 2 | 0 | none | none |

### Table stakes

A family is table stakes when nearly every general-purpose library covers
it at substantial depth. By the counts above:

- **Covered substantially by nine or more of the twelve:** traversal
  (F01), shortest paths (F02), connectivity and components (F03), spanning
  trees (F04), flows and cuts (F05), cycles and Euler tours (F07),
  centrality (F14), and operators and views (F19). Shortest paths and
  connectivity are substantial in all twelve.
- **Present in all twelve, substantial in five to seven:** matching (F06),
  DAG algorithms (F08), colouring (F10), cliques and cores (F11), and class
  recognition (F17). A consumer expects these to exist; depth varies.
- **Present in ten, substantial in seven or eight:** planarity (F12),
  isomorphism (F13), and distance and structural measures (F16).

Two things outside the family labels are table stakes as well:

- **Generators.** Grid or lattice generators are named by eleven of the
  twelve inventories, regular graphs and trees by nine, complete graphs by
  eight, and the Erdős–Rényi, Barabási–Albert and Watts–Strogatz models by
  at least seven each. NetworkX documents 147 generators
  (NetworkX). QuikGraph has one, a random-edge generator, and
  no named graphs ([QuikGraph](#quikgraph-and-the-quickgraph-lineage)).
- **Exchange formats.** GraphML and DOT are named by all twelve
  inventories, GML and edge lists by ten, graph6 by eight, GEXF by seven
  and DIMACS by six.

These two counts come from a keyword match over the inventories' generator
and I/O sections, so a format or model that an inventory names differently
is missed: read them as lower bounds.

The catalogue built for industry use weights the list differently
(Neo4j Graph Data Science):
it is extensive in shortest paths, centrality and community detection,
substantial in similarity, and has nothing for matching, isomorphism,
planarity or Euler and Hamilton structures.

### Rare and valuable

**Families that few libraries cover, and that have mature algorithms.**

- **Decompositions and width (F18).** Only SageMath and OGDF are
  extensive; four of the twelve have nothing. NetworkX lacks modular and
  split decomposition and SPQR trees (NetworkX). JGraphT has
  had a pull request for tree decompositions open since 2018
  (JGraphT). No .NET package computes a tree decomposition
  (NuGet sweep).
- **Class recognition in depth (F17).** SageMath stands alone at
  extensive: recognisers that return certificates, and a database of 30
  named classes with their inclusions
  (SageMath). In .NET the family stops at
  bipartite and chordal tests and simple structural checks.
- **Dynamic algorithms (F24).** NetworKit is the only library with more
  than a token: twelve algorithms behind one update interface, some of
  them accepting edge insertions only (NetworKit).
- **Partitioning (F22).** No general-purpose library is substantial. The
  specialist tools METIS, KaHIP and Scotch hold the field
  ([specialists](#cross-cutting-observations-catalogues-and-specialists)).
- **Planarity beyond a test (F12).** OGDF and SageMath are extensive, and
  OGDF builds a whole planarization pipeline on it (OGDF). In
  .NET the only C# planarity test is a package from 2019.
- **Minimum-cost flow and weighted general matching.** LEMON has four
  minimum-cost-flow algorithms (LEMON), and JGraphT and LEDA are
  extensive in matching. In .NET the independent, maintained source of
  minimum-cost flow is OR-Tools' native wrapper. Weighted matching in
  general graphs exists only in Satsuma's unreleased code and its
  community port, by integer programming.
- **Canonical labelling and automorphism groups (F13).** SageMath and
  Maple delegate to nauty or bliss
  ([specialists](#cross-cutting-observations-catalogues-and-specialists)),
  and NetworkX and JGraphT have none. QuikGraph users asked for
  isomorphism and never got it.

**Qualities that few libraries have, whatever the family.**

- **Complexity stated per algorithm.** igraph has 446 time-complexity
  statements, 31 of them placeholders (igraph). The Boost Graph
  Library and graph-tool state it per page, with gaps. NetworkX mentions it
  in 27 of 183 algorithm modules, and QuikGraph nowhere.
- **Certificates.** SageMath returns a witness with a decision on request:
  an odd hole or antihole, a Kuratowski subgraph. LEMON returns
  dual solutions with flows and matchings. LEDA ships result checkers
  beside its algorithms (LEDA).
- **A stated position on degenerate inputs.** graph-tool says per function
  how self-loops, parallel edges and direction are treated
  (graph-tool). LEMON states the conventions for the empty
  graph. Where the inventories record a position, it is stated function by
  function and not once for the library, and igraph reversed its answer to
  whether the graph with no vertices is connected.
- **Weights that are not fixed to one type.** JGraphT and QuikGraph fix
  weights to `double`, and OR-Tools to integers, with overflow as a
  documented outcome. LEDA and LEMON take the number type as a parameter,
  and LEDA states when floating-point results are exact.

**Hypergraphs.**

- **No general-purpose graph library treats hypergraphs as first-class.**
  Of the twelve, OGDF has a hypergraph class with three expansions and one
  layout, and SageMath has an immutable design-theory object. The others
  have nothing: Graphs.jl excludes hypergraphs in so many words, and
  NetworkX has no hypergraph class.
- **No maintained general-purpose hypergraph library exists in a
  statically typed, garbage-collected language**
  (scan of other hypergraph software). JUNG had a
  hypergraph interface, for which no algorithms were identified, and
  removed it.
- **Whole problems are implemented by no library.** Tests for alpha, beta
  and gamma acyclicity and join trees (H08; SageMath tests Berge
  acyclicity only), and exact minimum cut as opposed to balanced
  partitioning (H09). Hypertree decompositions exist only as research
  code. Minimal transversals (H07) appear in one small Go package and,
  proprietary, in Maple. Matchings and colourings (H07) are in SageMath,
  with approximate matchings in HyperNetX, and canonical forms and
  enumeration (H16) in SageMath alone.
- **Directed-hypergraph algorithms (H10) are thin.** halp, dormant and
  GPL-licensed, has k-shortest hyperpaths (halp).
  SimpleDirectedHypergraphs.jl has strong components and exact shortest
  hyperpaths. Topos.Hypergraph has traversal directed by member roles, not
  by tail and head sets.

### Where the .NET ecosystem is weakest

- **The established library is stranded.** QuikGraph has 18.9 million
  downloads, and its lineage about 11.5 million more. Its last release is
  2.5.0 of 2022-07-04, it targets `netstandard2.0` without nullable
  annotations, and its maintainer has been silent in the tracker since
  2022-09. No member of the family has a maintained release on a current
  target ([QuikGraph](#quikgraph-and-the-quickgraph-lineage)).
- **Its coverage is the table stakes at partial depth.** QuikGraph is
  substantial in four families and partial in thirteen. It has nothing for
  planarity, isomorphism, community detection, structural measures, class
  recognition, decompositions, link prediction or enumeration. Dominators,
  maximum clique and centrality were removed at 1.0.0 as wrong or
  unfinished and never restored.
- **The other named libraries are narrow.** MSAGL is a layout engine whose
  graph algorithms are internal (MSAGL). OR-Tools exposes three
  classes to .NET, without minimum cut, and needs five native runtime
  packages (OR-Tools). Satsuma is
  dormant. Advanced.Algorithms is a general algorithms collection whose
  1.0.2 audit
  corrected A*, Johnson, Bellman–Ford, all three maximum-flow algorithms
  and more (Advanced.Algorithms).
- **What most consumers install is single-purpose.** The most-downloaded
  packages of the sweep are a topological sort with 43 million downloads
  and a cycle detector with 13.9 million, neither with a graph type.
- **Breadth is new and unproven.** The broad independent packages took
  their present shape in 2026: Net.Code.Graph and the F# library
  Yog.FSharp. The third, Kemsekov.GraphSharp, has had no release since
  2024-02-14. Net.Code.Graph is the nearest competitor: it positions itself
  against QuikGraph with a migration guide, and documents complexity per
  operation, result certificates and generic weights. It has 614
  downloads, a repository created in 2026, and claims `net11.0` only.
- **What no .NET package offers.** Minimum arborescence, Gomory–Hu
  trees, a combinatorial algorithm for weighted general matching,
  canonical labelling, computing a tree decomposition, modular or split
  decomposition or SPQR trees, recognition of interval, cograph, perfect,
  split or series-parallel graphs, link prediction beyond one measure in a
  stale F# package, spectra, simple-cycle enumeration, edge colouring, and
  a managed multilevel partitioner.
- **Hypergraphs.** NuGet holds four hypergraph packages, all first
  published in 2025 or 2026, the largest with about 1,500 downloads. Only
  one has hypergraph algorithms, and it is a prerelease. Transversals,
  acyclicity, partitioning, generators, a standard file format and
  directed hyperedges as tail and head sets are absent from all of them.
- **No demand signal for hypergraphs from QuikGraph's users.** Neither
  tracker in the lineage holds a request for hypergraphs or mixed graphs.
  What its users ask for is isomorphism, cycle enumeration, minimum cut,
  minimum-cost flow, constrained shortest paths, early exit, lazy
  traversal, and less allocation.

### What the design mistakes of existing libraries teach

QuikGraph first, since its users are the likeliest adopters. Each lesson
then names the other libraries that record the same mistake.

**1. Getting a result should not take a ceremony.** In QuikGraph a result
takes a constructor, an observer, a `using` block, a `Compute` call and a
`Try` call. Only 36 extension-method wrappers exist. Users report failing
to run a depth-first search for cycle detection. The Boost Graph Library's
README describes its call site as painful: its Dijkstra example takes
eleven arguments. Net.Code.Graph's migration guide is a list of these
complaints.

**2. Result shapes are part of the contract.** QuikGraph returns results
as delegates, caller-allocated dictionaries, public mutable dictionaries
and out-parameters, depending on the algorithm, and the sentinel distance
for an unreachable vertex differs between algorithms. Its maintainer agreed
in 2020 that this leaks implementation; the fix is still open. JGraphT has
35 family interfaces with nested result types, yet reports "no result" as
`null` or positive infinity. Graphs.jl returns edges from A* and a state
structure from Dijkstra. rustworkx moved to twenty typed read-only result
types, and the move was a breaking change. The cost of settling result
shapes late is a break.

**3. Vertex and edge identity is the decision everything else rests on.**

- A caller-defined edge type promised less than algorithms assumed in
  QuikGraph: value-type edges broke maximum flow, and equal but distinct
  vertex instances leave different instances in different places.
- Identity by `equals` and `hashCode` is what JGraphT's documentation
  names as the main source of user bugs.
- Dense integer identity that renumbers on removal is documented by
  Graphs.jl as a trap for any data keyed by vertex.
  igraph's interfaces layer a name attribute over it. petgraph needed a second
  graph type that keeps indices, and that type reuses freed ones silently.
  NetworKit has had deleted-node defects open since 2017.
- A handle passed to the wrong graph is what Satsuma's troubleshooting
  page exists to explain.
- gonum fixed 64-bit integer identity, and its users keep their own maps
  from keys to identifiers (gonum).

**4. An interface hierarchy that splits by storage or orientation forces
conversions.** QuikGraph has 27 graph interfaces in disjoint
directed and undirected hierarchies, and algorithms bound to narrow
interfaces make callers convert their graph first. "Bidirectional"
is repeatedly read as undirected. In the Boost Graph Library an algorithm
works with one storage selector and not another. JGraphT dropped its
directed, undirected and weighted interfaces for one interface and a
run-time type. petgraph is rewriting its capability traits as a
separate core crate. Guava documents the cost of three sibling
graph types: one implementation per type of anything that returns a graph
(Guava). Arborescence and SCGraphTheory, the two
abstraction-first .NET designs, stayed at traversal and Dijkstra.

**5. Where weights live, and what type they have, decides which defects
follow.**

- Fixed to `double`: QuikGraph, by delegate; JGraphT, one per edge on the
  graph, with an arbitrary-precision variant added for one centrality.
- Passed per call as a parallel vector or matrix: igraph, where one vector
  meant strength in some functions and length in others until 1.0 told
  them apart; Graphs.jl, where a zero-weight edge vanishes in the sparse
  weighted type.
- External maps: LEMON; and graph-tool, which passes them under three
  different argument names.
- A type's default value as "absent": Advanced.Algorithms, which cannot
  store a zero weight in its matrix graphs.

**6. Views are powerful and each one needs a stated mutation rule.**
Satsuma's live views are its distinctive strength, and each adaptor has a
different rule for mutating the underlying graph. The Boost Graph
Library's filtered view reports the underlying graph's counts. QuikGraph's
reversed view changes the edge type, so results no longer match the
caller's edges. Graphs.jl returned its live adjacency vector and fixed it
with a breaking change in a minor release. JGraphT documents what its live views cost in
time.

**7. Unvalidated arguments are a standing defect class.** An open report
against petgraph lists thirteen entry points that panic, accept a deleted
node or return a fabricated result on an invalid node id. Satsuma skips
validation for speed and fails silently.
LEMON and OGDF check preconditions only in debug builds. NetworKit's
unchecked accessors are documented to crash the process. OR-Tools signals
failure four different ways within one module.

**8. Degenerate inputs need a decision, written down once.**

- QuikGraph admits parallel edges, and a traversal defect with them has
  been open since 2020.
- petgraph and rustworkx are multigraphs by default with algorithms that
  assume simple graphs in prose only.
- NetworkX's tutorial says many algorithms are not well defined on
  multigraphs.
- NetworKit calls multi-edges unsupported and lets them be inserted.
- igraph reversed whether the graph with no vertices is connected.
- KaHyPar warns on an empty hyperedge and Mt-KaHyPar rejects it.

**9. Coupling the core to serialization, rendering or a solver blocks the
core.** QuikGraph's serializable core types and `BinaryFormatter` are
the stated reason no .NET 5 target shipped. Its GraphML support generates
code at run time and fails where dynamic code is unavailable.
Its SVG export depended on a public web service that closed. OGDF's exact
algorithms depend on a bundled solver that is a recurring maintenance
cost. graph-tool's build takes over an hour and about a quarter of its
issue titles concern building or installing. SageMath selects among its
own code and many wrapped backends by a string argument, and the
implementations disagree in non-essential output.

**10. Inherited algorithms were wrong, and generic tests did not catch
it.** QuikGraph's A* ignored the heuristic on tree edges, a fault traced
back to the original code, and its maintainer noted that the tests did not
check algorithm output in depth. Advanced.Algorithms' audit, four years
after its 1.0.0, corrected A*, Johnson, Bellman–Ford, three maximum-flow
algorithms, Hopcroft–Karp and topological sort, and added cross-check
oracles. An open pull request against OR-Tools shows its assignment solver
reporting a feasible problem as infeasible when costs have mixed signs,
which its header documents as allowed.

**11. The freeze is where naming and conventions get paid for.** igraph
made mass-breaking releases at 0.10 and at 1.0, and keeps an experimental
tier outside semantic versioning. NetworkX broke its API at 2.0 and 3.0,
and its return shapes have changed across releases. XGI made a batch of
breaking changes immediately before committing 1.0 to semantic
versioning. Guava kept its graph package in beta for about a decade.
gonum declares its API frozen while still at version zero.
Advanced.Algorithms froze misspelled public names into its 1.0. LEMON's
move from 0.x to 1.x renamed its core types and needed a migration guide.
HyperNetX rebuilt its core incompatibly twice.

**12. Performance complaints are about allocation, not asymptotics.**
QuikGraph's are boxing, closures, and per-vertex initialisation on every
query, which makes a local query cost the whole graph; game developers on
Unity are a visible share of its reporters. JGraphT retrofitted sparse and
succinct graphs after memory complaints. The Boost Graph Library's
algorithms allocate hidden scratch memory sized to the whole graph, and
users report leaving the library over it. NetworkX prefers readability to
speed by stated policy.

**13. For hypergraphs, the model questions are unsettled everywhere.**

- **Hyperedge identity.** HyperNetX and XGI give a hyperedge an identity
  apart from its member set and admit duplicates. halp identifies a
  hyperedge by its content. SageMath stores a multiset of blocks.
- **Isolated vertices and empty hyperedges.** HyperNetX cannot represent
  either. XGI admits both, since a release that ended a long
  inconsistency.
- **Data on the incidence.** HyperNetX has it. XGI does not, which blocks
  Laplacians with edge-dependent vertex weights. SimpleHypergraphs.jl puts
  the weight on the incidence and has no hyperedge weight.
- **Directed hyperedges.** Three models compete: tail and head sets, an
  ordered vertex sequence, and separate in- and out-incident sets.
- **Inheritance between models.** XGI's simplicial complex subclasses its
  hypergraph and overrides mutation methods to raise. JUNG built its
  graph interfaces on a hypergraph interface and removed it. SageMath has four
  overlapping set-system types with no shared interface.
- **Reduction to a graph.** SimpleHypergraphs.jl exposes the bipartite and
  2-section forms as live views onto the Graphs.jl interface, and its
  2-section view refuses overlapping hyperedges. Topos.Hypergraph documents
  that a cycle test on its clique projection is true on almost any real
  hypergraph.

### Cross-check against the field

The two field taxonomies were derived without looking at any library.
Compared with the inventories, they show three things.

**Areas of the field that the family labels missed.** The graph taxonomy
has 61 areas, and 13 of them fall under no label at all. It proposes ten
more labels: spanners, distance oracles and labellings;
matroid and submodular optimisation; parameterized and exact algorithms;
vertex orderings and linear layouts; random models and generators as a
family; parallel, distributed and external-memory variants; processes on
networks; graph mining and query processing; geometric and proximity
graphs; and network design. It also proposes splitting nine labels that
blur areas the field keeps apart, among them connectivity (F03), cycles
(F07), isomorphism (F13) and dynamic algorithms (F24). The hypergraph
taxonomy has 45 areas, 9 of them under no label, and proposes eleven more
labels, among them classes
and recognition, transversal generation as its own area, tours, spanning
structures, and variant incidence models. A roadmap should use the refined
labels: see the "Label gaps" section of each taxonomy
([graphs](#field-taxonomy-algorithmic-graph-theory),
[hypergraphs](#field-taxonomy-hypergraph-theory-and-algorithms)).

**Areas with mature practical algorithms that libraries cover thinly or
not at all.**

| Area of the field | What the taxonomy says | What the inventories show |
|---|---|---|
| Modular and split decomposition | Linear-time algorithms | SageMath only; split decomposition is an open pull request even there |
| Graph classes and recognition | Linear-time recognition for the common classes | SageMath extensive; five of twelve substantial |
| Optimisation on restricted classes | A body of algorithms of its own | No label; SageMath in part |
| Spanners, distance oracles, labellings | Applications reported | OGDF's spanner module; contraction hierarchies and transit-node routing in JGraphT |
| Route planning and constrained paths | Experimental literature | Resource-constrained paths in the Boost Graph Library; requested by QuikGraph users |
| Stable matching and matching under preferences | A field of its own | Absent from NetworkX; in .NET one F# package and one C# package from 2016 |
| Edge colouring | A chapter or part in six of the sources read | Absent from NetworkX and JGraphT; no .NET package |
| Cycle bases and feedback sets | Mature | Feedback sets absent from NetworkX; simple-cycle enumeration absent from .NET |
| Dynamic graph algorithms | Experimental literature | NetworKit only |
| Temporal graphs | Time-dependent routing is mature | No library is more than partial |
| Vertex ordering and linear layout | Mature heuristics | Sparse-matrix ordering in the Boost Graph Library, which SageMath reuses for bandwidth |
| Matroids and submodular functions | A part or chapter in at least eight of the texts read | No family label, and no inventory records it |
| Network design beyond Steiner trees | Mature approximations | OGDF's ten Steiner tree algorithms; little else |
| Minimal transversal generation (hypergraphs) | About twenty algorithms compared experimentally | One small Go package and Maple; otherwise research code |
| Acyclicity testing and join trees (hypergraphs) | Alpha-acyclicity in linear time, beta and gamma in polynomial time | No library beyond SageMath's test for Berge acyclicity |
| Hypertree decompositions | Implementations and a benchmark exist | Research code only |
| Hypergraph minimum cut | Three published algorithms | No library call; one research code |
| Directed-hypergraph traversal and shortest hyperpaths | Linear-time visits, stated bounds | halp (dormant) and one Julia package |
| Hypergraph motif counting | Counting, significance profiles and sampling | Hypergraphx |

**Problems that are genuinely hypergraph problems.** The hypergraph
taxonomy lists the problems that no reduction to the incidence graph, the
2-section or the line graph solves without loss, each with the source that
says so. They are where a library that only converts hypergraphs to graphs
gives wrong or weaker answers: partitioning with cut-net and connectivity
objectives, generation of minimal transversals, the degrees of acyclicity
(which coincide on graphs and separate only on hypergraphs), hypertree
width, hyperpaths in directed hypergraphs (a path is a sub-hypergraph, not
a vertex sequence), Euler tours, high-order walk measures, null models,
core decomposition, modularity, and Laplacians that see the whole edge.
The same section records counter-evidence: some learning formulations and
some random walks reduce to a graph problem exactly.

**Definitions the literature does not agree on.** The hypergraph taxonomy
opens with them, each with the sources on each side: whether a hyperedge
may be empty, whether repeated hyperedges are allowed, whether isolated
vertices are allowed, what a singleton edge is, what a directed hyperedge
is, which of several notions of path, cycle and connectivity is meant, and
what "dual" and "simple" mean. No source read admits a vertex repeated
within a hyperedge; multisets are treated as a separate structure. The
transposed-incidence dual is closed only if repeated and empty edges are
admitted. Each of these is a domain decision for Graphmatter, and the
libraries' inventories show that each has been decided both ways.

**Areas that are mainly theoretical.** The graph taxonomy places planar
approximation schemes, genus and crossing numbers, exact treewidth, and
parameterized, streaming and sublinear algorithms here; the hypergraph
taxonomy places tensor spectra, non-linear Laplacians, fractional and
submodular width, and the polyhedral theory of hypergraph classes. Thin
library coverage of these is expected and is not a gap of the same kind.

### Limits of this survey

- **Depth labels are not calibrated.** Each surveyor judged depth against
  the same three definitions, alone. graph-tool's column has sixteen
  families at extensive and NetworkX's twelve, and that difference
  reflects the surveyors as well as the libraries. The matrix is reliable
  for presence and absence, less so for the difference between substantial
  and extensive.
- **Absence is harder to establish than presence.** An empty cell means no
  support was found on the pages read. Each inventory ends with what it
  could not check.
- **The inventories were not verified a second time.** They were written
  by parallel agents from pages opened on the survey date, and assembled
  here with three kinds of edit: wording about the survey process was
  rewritten, "licence" was respelled, and headings were retitled. A claim
  is as good as the page linked beside it.
- **The synthesis was checked against the inventories, not against the
  sources.** A reviewer who had not written it compared about 205 of its
  statements, and the matrices cell by cell, with the inventories. It found
  17 statements that the inventories contradicted or supported only in a
  weaker form, and all 17 were corrected. Of the supplementary matrix it
  checked one column of ten.
- **Link check.** Each of the 3,576 distinct links the survey held before it
  was trimmed was requested on 2026-12-24, and those that failed were
  requested a second time. 3,484 resolved. 51 are DOI links that redirect to
  publishers refusing automated requests, and 17 more were refused or
  rate-limited by MathWorks, Maven Central, npm, SourceForge and OpenAlex:
  none of these was shown to be dead. 24 do not resolve. Of those, 22 are
  license and repository addresses in the NuGet sweep's package table, which
  records what each package declares, dead or not, and 2 are in the Satsuma
  inventory, cited as evidence that the package pages do not exist. One link
  that named the wrong branch was corrected. A link that resolves shows that
  the page exists, not that it says what the inventory reports.
- **Sources that refused automated access.** Publisher pages on Springer
  and ScienceDirect could not be fetched directly. Chapter lists for
  several books come from bibliographic records, and many classical bounds
  in the graph taxonomy rest on encyclopaedia pages, all marked
  `[secondary]`.
- **Sources read as text only.** Nothing was installed or run. Statements
  about behaviour are statements about documentation. Several inventories
  rest partly on source-tree listings and documentation comments where a
  project publishes no reference.
- **The NuGet sweep is a keyword search.** It tabulates 273 packages from
  about 8,900 distinct identifiers returned by some 140 queries. The
  contents of several general-purpose collections that include graph code
  were not read and could change individual cells.
- **Counts of formats and generators are keyword matches**, as noted
  under [Table stakes](#table-stakes).
- **This edition leaves the inventories and profiles out, and they are not
  kept.** A statement that names an inventory or a profile other than
  QuikGraph's can no longer be traced to its source from this document. It
  rests on the check described above, which was made while they existed.
  Nothing was reworded in the sections that were kept, beyond the sentences
  that pointed at a section this edition does not hold.
