# Roadmap

Status: draft for the maintainer's approval, 2026-12-26.

This document proposes the path from the empty scaffold to Graphmatter
1.0, and gives an overview of what could follow. It rests on the
[landscape analysis][landscape].

It decides nothing about the domain. [Section 6][decisions] lists the
decisions that are the maintainer's, each with its options, trade-offs
and a recommendation, and every feature names the decisions it waits
for. The plan is drawn under the recommended option of each decision.
Where another option would change the plan, the decision says how.

Sizes are relative. There are no dates.

## How to read it

- **Feature.** One run of `/library-author:feature`: one OpenSpec change
  on one `feature/` branch, from contract to verification.
- **A feature is a problem with a contract, not an algorithm.** Two
  algorithms that meet the same contract are one feature, and the
  library-architect chooses between them. They are separate features
  only when their input classes or their bounds differ, as with shortest
  paths for non-negative weights and for negative ones.
- **Size.** S is one operation with a small contract. M is one operation
  with several input classes to take a position on, or a data structure
  of its own. L is a foundation type, or an algorithm whose invariants
  or whose brute-force oracle are intricate; it is the most one run
  should carry. To compare milestones, S counts 1 point, M 2 and L 4.
- **Complexity.** "yes" means the contract carries a `Complexity:`
  requirement, which adds the performance phase and its gate. This
  column follows the recommendation of decision [S1][s1].
- **Gates.** Four per feature (contract, design, implementation,
  verification) and a fifth with a `Complexity:` requirement. An
  implementation split into waves adds a gate for each further wave.
  After the last gate, the branch gets its agent review and the
  maintainer's approval before the squash-merge.
- **Decide first.** The decisions of section 6 that must be answered
  before the run starts. Positions on single input classes, such as
  whether a self-loop is a cycle, are not listed: the contract takes
  them and the maintainer approves them at its gate.
- **Profile.** A suggestion. Q is the `quality` profile, for a feature
  that introduces a foundation type or the first result of a new shape,
  whose surface later features copy, and for every L. V is `value`.

## 1. What 1.0 means

### The promise

From 1.0 on, Graphmatter follows semantic versioning: no released public
type or member changes its signature or its contracted behaviour before
2.0. Until then every 0.x release may break its predecessor.

1.0 therefore freezes what is expensive to change: the graph and
hypergraph models, identity, the treatment of weights, the shapes of
results, the rules for views and change, and the error behaviour. It
ships enough algorithms to do three things:

- prove each of those abstractions under at least two unlike algorithm
  families;
- cover what every general-purpose library has, so that a QuikGraph user
  can move;
- make "hypergraphs are first-class" true, by solving the problems that
  no conversion to a graph solves.

Whatever can be added later without touching the frozen surface waits.

### Scope

This is the boundary the maintainer approved with the landscape. It says
which families 1.0 covers, and it answers none of the decisions of
[section 6][decisions]. Where a row rests on one, it follows that
decision's recommended option and changes with the answer. Among them:
directed and undirected graphs, with no mixed ones, rest on D3, frozen
graphs and views on D6, the two models and their conversions on D9, the
form of a directed hyperedge on D11, and the exchange package on S3.
Frozen graphs and frozen hypergraphs were not in the approved boundary.
Frozen graphs are here under the recommendation of D6, and frozen
hypergraphs under that of D9, which gives both models one vocabulary for
freezing.

| | In 1.0 |
|---|---|
| Graph models | Directed and undirected graphs, mutable and frozen, with views |
| Graph algorithms every library has | Traversal, shortest paths, connectivity, spanning trees and arborescences, flows and cuts, matching, cycles and Euler tours, DAGs, centrality, operators |
| Graph algorithms at standard depth | Colouring, cliques and cores, isomorphism, measures, basic recognition, generators |
| Hypergraph models | Undirected and directed hypergraphs, mutable and frozen, with conversions to and from graphs |
| Hypergraph algorithms | Connectivity, statistics, generators, acyclicity, hyperpaths, minimal transversals, minimum cut |
| Exchange | Text formats for both models, outside the core package |

That is 98 features in 17 milestones, and an eighteenth that freezes the
surface. If it proves too wide, the cut that costs the API nothing is
the last phase before the freeze: its milestones add algorithms on
shapes that are already settled.

### Exit criteria for API stability

1.0 is released when all of these hold.

1. **Scope.** Every feature of milestones 1 to 17 is merged, or the
   maintainer has moved it after 1.0 and this roadmap says so.
2. **Each foundation abstraction has two unlike consumers.** The table
   in [section 3][order] is complete, and no foundation type has had a
   breaking change in the last three milestones.
3. **One surface review.** Every public type and member has been read
   against the naming rule (decision D8), the result shapes and the
   error behaviour, in one pass over the whole surface, and its findings
   are resolved.
4. **Nothing provisional ships.** The 1.0 package holds no type or
   member marked experimental or preview. What is not ready stays out.
   igraph keeps an experimental tier outside semantic versioning and
   Guava kept its graph package in beta for about a decade ([lesson
   11][lessons]).
5. **Every contract is complete.** Each operation's contract answers
   every row of its input-class and guarantee tables: time, space,
   determinism, input mutation and thread safety. Each `Complexity:`
   requirement has a baseline recorded in `docs/`.
6. **Decisions are recorded.** Every decision of section 6 that 1.0
   depends on is written in `.claude/rules/project/`, and every domain
   input class is in `openspec/config.yaml`, added by the feature that
   made it possible.
7. **Compatibility is checked by a tool.** CI compares each build's
   public surface with the last release, so that a break after 1.0 fails
   the build. Enabling that check is a toolchain change of its own.
8. **The documents are true.** The package readme states the 1.0 status,
   XML documentation is complete, and the migration guide of decision
   S7, if it is chosen, covers every QuikGraph algorithm that has an
   equivalent.
9. **A release candidate has stood.** `1.0.0-rc.1` is published, and no
   breaking finding is open against it when 1.0.0 is tagged.

### Deliberately left out of 1.0

- Planarity and embeddings; decompositions and width; canonical
  labelling and automorphism groups.
- Community detection, link prediction and spectral methods, for graphs
  and for hypergraphs.
- Partitioning; hard optimisation and approximation; dynamic and
  temporal algorithms; route planning and constrained paths.
- Tree algorithms, recognition of further classes, edge colouring and
  exact chromatic number.
- Mixed graphs, hypergraphs with repeated vertices, simplicial
  complexes.
- Layout and drawing; persistence beyond exchange formats; parallel and
  GPU execution.

[Section 5][after] gives each of them a value, a rough cost, and what
the 1.0 surface must leave room for.

## 2. Phases and milestones

| Phase | Milestone | Version | Features | S / M / L | Points | Gates |
|---|---|---|:-:|:-:|:-:|:-:|
| 1 Foundations | 1 Graphs and traversal | 0.1 | 6 | 2 / 3 / 1 | 12 | 30 |
| | 2 Data, components and shortest paths (MVP) | 0.2 | 6 | 2 / 4 / 0 | 10 | 30 |
| | 3 Representation and generation | 0.3 | 5 | 1 / 4 / 0 | 9 | 24 |
| 2 Hypergraphs as peers | 4 Hypergraph model | 0.4 | 5 | 1 / 2 / 2 | 13 | 24 |
| | 5 Hypergraph structure | 0.5 | 6 | 1 / 5 / 0 | 11 | 29 |
| | 6 Exchange | 0.6 | 9 | 6 / 3 / 0 | 12 | 36 |
| | 7 Hypergraph acyclicity and hyperpaths | 0.7 | 3 | 0 / 1 / 2 | 10 | 15 |
| 3 The algorithms every library has | 8 Paths | 0.8 | 6 | 2 / 4 / 0 | 10 | 30 |
| | 9 Connectivity and spanning structures | 0.9 | 6 | 3 / 3 / 0 | 9 | 30 |
| | 10 Flows and cuts | 0.10 | 6 | 1 / 3 / 2 | 15 | 30 |
| | 11 Matching | 0.11 | 5 | 1 / 2 / 2 | 13 | 25 |
| | 12 Cycles and enumeration | 0.12 | 7 | 3 / 4 / 0 | 11 | 34 |
| 4 Depth | 13 Hypergraph transversals and cuts | 0.13 | 4 | 1 / 2 / 1 | 9 | 19 |
| | 14 Isomorphism and colouring | 0.14 | 5 | 2 / 2 / 1 | 10 | 23 |
| | 15 Centrality | 0.15 | 5 | 1 / 4 / 0 | 9 | 25 |
| | 16 Measures and recognition | 0.16 | 7 | 5 / 2 / 0 | 9 | 33 |
| | 17 Construction | 0.17 | 7 | 5 / 2 / 0 | 9 | 32 |
| 5 Freeze | 18 Release | 1.0 | | | | |
| **Total** | | | **98** | **37 / 50 / 11** | **181** | **469** |

A gate count is the least a milestone needs: four per feature, and one
more for each of the 77 features with a `Complexity:` requirement. Each
feature also ends in one branch review and one squash-merge.

**Common exit criteria.** A milestone is complete when each of its
features has passed its gates, been reviewed and been squash-merged;
`dotnet build`, `dotnet test`, `dotnet format --verify-no-changes` and
`dotnet pack` pass on the default branch; the package readme states the
new status; and each new `Complexity:` requirement has its baseline in
`docs/`. Each milestone adds its own criteria below.

### Phase 1: Foundations

The phase ends with a graph library that a consumer can adopt, and with
the graph foundations reviewed once.

#### Milestone 1: Graphs and traversal (0.1)

**Goal.** A directed or an undirected graph can be built, queried and
traversed, and the two needs that most .NET consumers install a package
for, topological order and cycle detection, are met.

**Depends on.** Nothing.

| # | Feature | Size | Complexity | Decide first | Profile |
|---|---|:-:|:-:|---|:-:|
| 1.1 | Directed graph: add and remove vertices and edges, query out- and in-edges, under a declared structure policy | L | yes | D1, D2, D3, D4, D8, D9, S1, S9, S10 | Q |
| 1.2 | Undirected graph, readable through the same capabilities as the directed one | M | yes | | Q |
| 1.3 | Breadth-first search from one or more sources: lazy visit order, levels, search forest | M | yes | D6 | Q |
| 1.4 | Depth-first search: lazy pre- and post-order, edge classification, search forest | M | yes | | V |
| 1.5 | Topological order of a directed graph, or a cycle that prevents one | S | yes | | Q |
| 1.6 | Find a cycle in a directed or an undirected graph, or report that there is none | S | yes | | V |

**Exit criteria.**

- The four algorithms run on both models without a version for each:
  they are written against what they need to read, not against a type.
- A traversal can stop early and costs nothing for the part of the graph
  it did not reach.
- Feature 1.1 carries the scaffold's first-feature duties: CI runs the
  tests on the claimed operating systems (decision S9) and for the
  claimed target frameworks (decision S10), the property-test
  configuration is recorded in the toolchain rule, the benchmark project
  exists, and `CLAUDE.md` no longer describes an empty scaffold.

#### Milestone 2: Data, components and shortest paths (0.2, the MVP)

**Goal.** A caller can use its own vertex values, attach weights, and
get the component and shortest-path answers that most consumers ask for.

**Depends on.** Milestone 1. The milestone as a whole waits for decision
S7.

| # | Feature | Size | Complexity | Decide first | Profile |
|---|---|:-:|:-:|---|:-:|
| 2.1 | Vertex and edge data maps: attach caller data and weights to the elements of a graph | S | yes | D5 | Q |
| 2.2 | Keyed vertices: use the caller's own values as vertices | M | yes | | Q |
| 2.3 | Connected components, and weakly connected components of a directed graph | S | yes | | Q |
| 2.4 | Strongly connected components and the condensation | M | yes | | Q |
| 2.5 | Single-source shortest paths for non-negative weights | M | yes | | Q |
| 2.6 | A* search with a caller's heuristic, over a graph or an implicit successor function | M | yes | D7 | V |

**Exit criteria.**

- No result uses a sentinel value: a vertex that cannot be reached is
  told apart by the result's type.
- The condensation maps each of its vertices back to the vertices it
  stands for, which is the pattern every later graph-valued result
  follows.
- If decision S7 chooses a migration guide, its first version covers
  what this milestone and the first one offer.

[Section 4][mvp] says why this is the MVP.

#### Milestone 3: Representation and generation (0.3)

**Goal.** A graph can be frozen, viewed without copying and generated
from a seed, so that every later algorithm has a stable representation
and cheap inputs.

**Depends on.** Milestones 1 and 2.

| # | Feature | Size | Complexity | Decide first | Profile |
|---|---|:-:|:-:|---|:-:|
| 3.1 | Frozen graph: an immutable snapshot of a graph, safe for concurrent readers | M | yes | S5 | Q |
| 3.2 | Reversed view of a directed graph, and undirected view of a directed graph | S | yes | | Q |
| 3.3 | Induced and filtered subgraph views | M | yes | | V |
| 3.4 | Classic graph families: paths, cycles, complete and complete multipartite graphs, stars, wheels, grids, hypercubes, balanced trees | M | no | | V |
| 3.5 | Random graphs with a given edge probability or a given number of edges, from a seed | M | yes | S8 | Q |

**Exit criteria.**

- Every algorithm of milestones 1 and 2 runs unchanged on a frozen graph
  and on each view, and its property tests pass on them.
- Each view states what happens to it when its graph changes.
- **Checkpoint 1.** The graph foundations get a surface review. A change
  it asks for is made before milestone 4 starts, or dropped.

### Phase 2: Hypergraphs as peers

The phase brings the second model in before the bulk of the algorithms,
puts both models on disk, and ends with hypergraph algorithms that no
library in a comparable language has.

#### Milestone 4: Hypergraph model (0.4)

**Goal.** An undirected or a directed hypergraph can be built, queried
and frozen, with the same vocabulary as a graph.

**Depends on.** Milestones 2 and 3.

| # | Feature | Size | Complexity | Decide first | Profile |
|---|---|:-:|:-:|---|:-:|
| 4.1 | Undirected hypergraph: vertices, hyperedges and incidences, under a declared structure policy | L | yes | D10, D12, D15 | Q |
| 4.2 | Directed hypergraph: hyperedges with a tail and a head | L | yes | D11 | Q |
| 4.3 | Frozen hypergraph, for both models | M | yes | | V |
| 4.4 | Incidence graph of a hypergraph as a view, and a graph as a 2-uniform hypergraph | M | yes | | Q |
| 4.5 | Hypergraph statistics: degrees, hyperedge sizes, rank, uniformity, regularity | S | no | | V |

**Exit criteria.**

- Identity, structure policies, data maps and freezing work for
  hypergraphs as they do for graphs. Where they do not, the difference
  is a finding, and it is resolved on the graph side now.
- A graph algorithm of phase 1 runs on the incidence graph view, and the
  view states its cost.

#### Milestone 5: Hypergraph structure (0.5)

**Goal.** A hypergraph can be converted, cut down, measured for
connectivity and generated, with every conversion saying what it loses.

**Depends on.** Milestone 4.

| # | Feature | Size | Complexity | Decide first | Profile |
|---|---|:-:|:-:|---|:-:|
| 5.1 | 2-section and s-line graphs of a hypergraph | M | yes | | V |
| 5.2 | Dual hypergraph, and partial and induced sub-hypergraphs | M | no | D13 | V |
| 5.3 | Hypergraph connectivity: components, s-components and s-distance | M | yes | | V |
| 5.4 | Berge acyclicity, with a Berge cycle as certificate | S | yes | | V |
| 5.5 | Reachability in a directed hypergraph: B-, F- and BF-visits | M | yes | | Q |
| 5.6 | Hypergraph generators: complete uniform, random uniform, random with given degrees and sizes | M | yes | | V |

**Exit criteria.**

- Components computed on the hypergraph and on its incidence graph agree
  on every generated input.
- The dual of the dual is the original, for every hypergraph the
  structure policy admits.

#### Milestone 6: Exchange (0.6)

**Goal.** Both models can be read from and written to the formats other
tools use, from a package the core does not know.

**Depends on.** Milestones 3 and 4.

| # | Feature | Size | Complexity | Decide first | Profile |
|---|---|:-:|:-:|---|:-:|
| 6.1 | Edge-list and adjacency-list text | S | no | S3 | Q |
| 6.2 | graph6, sparse6 and digraph6 | S | no | | V |
| 6.3 | DOT writer, with the labels and attributes of vertices and edges taken from data maps | S | no | S4 | V |
| 6.4 | DOT reader | M | no | | V |
| 6.5 | GraphML reader and writer | M | no | | V |
| 6.6 | DIMACS problem files | S | no | | V |
| 6.7 | Hypergraph Interchange Format reader and writer | M | no | | V |
| 6.8 | hMETIS hypergraph files | S | no | | V |
| 6.9 | Mermaid flowchart writer, with the labels of vertices and edges taken from data maps | S | no | | V |

**Exit criteria.**

- Each format that is read and written round-trips what it can carry,
  and its contract names what it cannot: graph6 carries simple
  undirected graphs only. Mermaid is written and never read, and its
  contract says so.
- A label reaches the file whole: each writer escapes the characters its
  format reserves, and a generated label with quotes, line breaks and
  brackets comes back unchanged from the DOT reader.
- The core package does not reference the exchange package and carries
  no serialization attribute.
- The exchange package generates no code at run time, and the SDK's
  trimming and ahead-of-time analysers report no warning for it.
  QuikGraph's GraphML support fails where dynamic code is unavailable
  ([lesson 9][lessons]).

#### Milestone 7: Hypergraph acyclicity and hyperpaths (0.7)

**Goal.** The degrees of acyclicity and the shortest hyperpaths, which
no conversion to a graph answers, are answered on the hypergraph.

**Depends on.** Milestone 5.

| # | Feature | Size | Complexity | Decide first | Profile |
|---|---|:-:|:-:|---|:-:|
| 7.1 | Alpha-acyclicity, with a join tree as certificate | L | yes | | Q |
| 7.2 | Beta- and gamma-acyclicity | M | yes | | V |
| 7.3 | Shortest hyperpaths in a directed hypergraph | L | yes | D14 | Q |

**Exit criteria.**

- On every generated input the four tests respect the known chain: a
  Berge-acyclic hypergraph is gamma-acyclic, a gamma-acyclic one is
  beta-acyclic, and a beta-acyclic one is alpha-acyclic.
- A join tree and a hyperpath are results that name elements of the
  hypergraph they came from, in the pattern set by the condensation.
- **Checkpoint 2.** The foundations of both models get a surface review.
  From here a breaking change to a foundation type needs a decision
  recorded in this roadmap.

### Phase 3: The algorithms every library has

Milestones 8 to 12 cover families that all twelve general-purpose
libraries have. At least nine of the twelve are substantial in shortest
paths, connectivity, spanning trees, flows and cycles, and seven in
matching ([table stakes][table-stakes]). Milestones 8 and 9 are
independent of each other, and so are 11 and 12.

#### Milestone 8: Paths (0.8)

**Goal.** The shortest-path questions beyond one source and non-negative
weights are answered, and so are the path questions of a DAG.

**Depends on.** Milestones 2 and 3.

| # | Feature | Size | Complexity | Decide first | Profile |
|---|---|:-:|:-:|---|:-:|
| 8.1 | Single-source shortest paths with negative weights, or a negative cycle | S | yes | | V |
| 8.2 | Shortest path between two vertices, searched from both ends | M | yes | | V |
| 8.3 | All-pairs shortest paths | M | yes | | V |
| 8.4 | The k shortest simple paths between two vertices, in order | M | yes | | V |
| 8.5 | Longest and shortest paths in a DAG, critical path and layering | S | yes | | V |
| 8.6 | Transitive closure and transitive reduction | M | yes | | V |

**Exit criteria.**

- All-pairs results agree with a single-source run from every vertex.
- The k shortest paths arrive lazily and in non-decreasing order.

#### Milestone 9: Connectivity and spanning structures (0.9)

**Goal.** The remaining connectivity questions and the spanning trees of
undirected and directed graphs are answered.

**Depends on.** Milestones 2 and 3.

| # | Feature | Size | Complexity | Decide first | Profile |
|---|---|:-:|:-:|---|:-:|
| 9.1 | Incremental connectivity with disjoint sets | S | yes | | V |
| 9.2 | Bridges, articulation points, biconnected components and the block-cut tree | M | yes | | V |
| 9.3 | Dominator tree of a flow graph | M | yes | | V |
| 9.4 | Minimum spanning forest | S | yes | | V |
| 9.5 | Minimum spanning arborescence | M | yes | | V |
| 9.6 | Uniform random spanning tree | S | yes | | V |

**Exit criteria.**

- Spanning results are correct on graphs with parallel edges and
  self-loops, wherever the structure policy admits them.

#### Milestone 10: Flows and cuts (0.10)

**Goal.** Maximum flow, minimum cut and minimum-cost flow are answered,
each with the certificate that proves it.

**Depends on.** Milestones 2, 3 and 8.

| # | Feature | Size | Complexity | Decide first | Profile |
|---|---|:-:|:-:|---|:-:|
| 10.1 | Maximum flow between two vertices, with a minimum cut | L | yes | | Q |
| 10.2 | Feasible circulation with demands and lower bounds | S | yes | | V |
| 10.3 | Edge and vertex connectivity, and maximum sets of disjoint paths | M | yes | | V |
| 10.4 | Global minimum cut of an undirected graph | M | yes | | V |
| 10.5 | Gomory–Hu tree | M | yes | | V |
| 10.6 | Minimum-cost flow | L | yes | | Q |

**Exit criteria.**

- No operation changes the caller's graph. QuikGraph's maximum flow and
  bipartite matching do ([QuikGraph][quikgraph]).
- Every maximum flow comes with a cut of the same value.
- Integer capacities and costs give exact results, and the contract says
  what happens when a sum does not fit its type.
- Antiparallel edges are handled. MATLAB limits two of its maximum-flow
  algorithms to digraphs without them ([catalogues and
  specialists][specialists]), and the audit of Advanced.Algorithms
  corrected all three of its own ([lesson 10][lessons]).

#### Milestone 11: Matching (0.11)

**Goal.** Maximum matchings are found in bipartite and in general
graphs, by cardinality and by weight.

**Depends on.** Milestone 2. Feature 11.2 may build on milestone 10.

| # | Feature | Size | Complexity | Decide first | Profile |
|---|---|:-:|:-:|---|:-:|
| 11.1 | Maximum matching in a bipartite graph, with a minimum vertex cover | M | yes | | Q |
| 11.2 | Assignment: minimum-cost matching in a bipartite graph | M | yes | | V |
| 11.3 | Maximum matching in a general graph | L | yes | | Q |
| 11.4 | Stable matching | S | yes | | V |
| 11.5 | Maximum-weight matching in a general graph | L | yes | | Q |

**Exit criteria.**

- A bipartite matching comes with a vertex cover of the same size.
- Feature 11.5 is the one feature of this phase that can move after 1.0
  without a change to the surface, since it returns what 11.3 returns.

#### Milestone 12: Cycles and enumeration (0.12)

**Goal.** Euler tours are found, and cycles, paths and cliques are
enumerated lazily, under one contract for enumerations that may not end
soon.

**Depends on.** Milestones 1 and 2.

| # | Feature | Size | Complexity | Decide first | Profile |
|---|---|:-:|:-:|---|:-:|
| 12.1 | Eulerian trails and circuits | M | yes | | V |
| 12.2 | Cycle basis | S | yes | | V |
| 12.3 | Enumerate the simple cycles of a graph | M | yes | S2 | Q |
| 12.4 | Enumerate the simple paths between two vertices, up to a length | S | yes | | V |
| 12.5 | Enumerate the maximal cliques of a graph | M | yes | | V |
| 12.6 | Maximum clique | M | no | | V |
| 12.7 | Core decomposition and degeneracy ordering | S | yes | | V |

**Exit criteria.**

- Every enumeration is lazy, can be cancelled, and either states its
  order or states that it has none.
- Euler tours are correct on multigraphs and with self-loops.

### Phase 4: Depth

Milestone 13 completes the hypergraph problems. Milestones 14 to 17 add
algorithms on shapes that are settled by then: they are independent of
each other, so demand can decide their order, and they are what a
narrower 1.0 would move after the release.

#### Milestone 13: Hypergraph transversals and cuts (0.13)

**Goal.** Minimal transversals are enumerated and minimum cuts are found
on the hypergraph itself.

**Depends on.** Milestones 5, 10 and 12.

| # | Feature | Size | Complexity | Decide first | Profile |
|---|---|:-:|:-:|---|:-:|
| 13.1 | Enumerate the minimal transversals of a hypergraph | L | no | | Q |
| 13.2 | Greedy hitting set | S | yes | | V |
| 13.3 | Minimum cut between two vertices of a hypergraph | M | yes | | V |
| 13.4 | Global minimum cut of a hypergraph | M | yes | | V |

**Exit criteria.**

- For every generated hypergraph in which no hyperedge contains another,
  the minimal transversals of its minimal transversals are its
  hyperedges.
- The enumeration follows the contract that milestone 12 set.

#### Milestone 14: Isomorphism and colouring (0.14)

**Goal.** Two graphs can be tested for isomorphism, a pattern can be
searched for in a graph, and a graph can be coloured by the standard
heuristics.

**Depends on.** Milestones 1 to 3 and 12.

| # | Feature | Size | Complexity | Decide first | Profile |
|---|---|:-:|:-:|---|:-:|
| 14.1 | Graph isomorphism, with the mapping | L | no | | Q |
| 14.2 | Subgraph isomorphism, enumerating the matches | M | no | | V |
| 14.3 | Colour refinement (Weisfeiler–Leman) | S | yes | | V |
| 14.4 | Vertex colouring by greedy orderings and by DSATUR | M | yes | | V |
| 14.5 | Maximal independent set, and approximate vertex cover | S | yes | | V |

**Exit criteria.**

- An operation that takes two graphs rejects an element of the wrong
  one.

#### Milestone 15: Centrality (0.15)

**Goal.** The standard centralities of vertices and edges are computed.

**Depends on.** Milestone 2.

| # | Feature | Size | Complexity | Decide first | Profile |
|---|---|:-:|:-:|---|:-:|
| 15.1 | Degree, closeness and harmonic centrality | M | yes | | V |
| 15.2 | Betweenness centrality of vertices and of edges | M | yes | | V |
| 15.3 | PageRank | M | yes | | Q |
| 15.4 | Eigenvector and Katz centrality | M | yes | | V |
| 15.5 | Hubs and authorities | S | yes | | V |

**Exit criteria.**

- Each iterative method states its stopping rule and what it returns
  when it does not converge.

#### Milestone 16: Measures and recognition (0.16)

**Goal.** The standard distance and structural measures are computed,
and the basic graph classes are recognised with a certificate.

**Depends on.** Milestone 2.

| # | Feature | Size | Complexity | Decide first | Profile |
|---|---|:-:|:-:|---|:-:|
| 16.1 | Eccentricity, radius, diameter, centre and periphery | M | yes | | V |
| 16.2 | Triangles and clustering coefficients | S | yes | | V |
| 16.3 | Density, degree statistics and degree assortativity | S | no | | V |
| 16.4 | Girth | S | yes | | V |
| 16.5 | Bipartite test, with a 2-colouring or an odd cycle | S | yes | | V |
| 16.6 | Structural predicates: tree, forest, complete, regular | S | no | | V |
| 16.7 | Chordal recognition by lexicographic breadth-first search, with an elimination ordering or a chordless cycle | M | yes | | V |

**Exit criteria.**

- Every answer on the graph with no vertices follows the one convention
  of decision D4.

#### Milestone 17: Construction (0.17)

**Goal.** Graphs can be built from other graphs, and from the remaining
standard models.

**Depends on.** Milestones 2 and 3.

| # | Feature | Size | Complexity | Decide first | Profile |
|---|---|:-:|:-:|---|:-:|
| 17.1 | Complement, union, intersection and difference | S | no | | V |
| 17.2 | Line graph | S | yes | | V |
| 17.3 | Quotient of a graph by a partition, and edge contraction | M | yes | | V |
| 17.4 | Graph products | S | no | | V |
| 17.5 | Named small graphs | S | no | | V |
| 17.6 | Random models: preferential attachment, small world, random regular | M | yes | | V |
| 17.7 | Degree sequences: test whether one is graphical, and realise it | S | yes | | V |

**Exit criteria.**

- Every graph-valued result maps its elements back to the graphs it was
  built from.

### Phase 5: Freeze

#### Milestone 18: Release (1.0)

**Goal.** The surface is reviewed once as a whole, fixed where the
review asks, and released under the promise of section 1.

**Depends on.** Every earlier milestone, or the maintainer's note that
moves a feature after 1.0.

This milestone has tasks, not features. A finding that changes the
surface goes through the pipeline as a change of its own.

1. Review the whole public surface against exit criteria 3 to 6.
2. Resolve each finding.
3. Enable the compatibility check of exit criterion 7.
4. Bring the package readme and the migration guide up to date.
5. Publish `1.0.0-rc.1`. Release 1.0.0 when exit criterion 9 holds.

## 3. Why this order

**Each abstraction meets a consumer in the milestone that introduces
it.** No milestone ships a model alone. Milestone 1 pairs the two graph
types with four algorithms written against what they read, because two
libraries that published their abstractions first, Arborescence and
SCGraphTheory, stayed at traversal and one shortest-path algorithm
([lesson 4][lessons]).

**The second model arrives before the bulk of the algorithms.**
Identity, structure policies, data maps, freezing and views must fit
hypergraphs as well as graphs. A mismatch found at 0.4 changes 17
features. Found at 0.13, it would change 70.

**A new result shape comes before its repetitions.** The first result of
each shape is where its form is decided, so it comes early and runs with
the `quality` profile. QuikGraph's results come as delegates, as
dictionaries the caller allocates and as out-parameters, depending on
the algorithm, and rustworkx's move to typed results was a breaking
change ([lesson 2][lessons]).

**What QuikGraph's users asked for is spread over the phases.**

| Asked for in QuikGraph's trackers | Arrives |
|---|---|
| Multi-source breadth-first search, early exit, lazy traversal | 0.1 |
| A reader for DOT | 0.6 |
| Bidirectional search, longest paths, DAG layering | 0.8 |
| Dominators | 0.9 |
| Minimum cut, minimum-cost flow | 0.10 |
| Simple-cycle enumeration, bounded all-paths, maximum clique | 0.12 |
| Isomorphism, better colouring | 0.14 |
| Centrality | 0.15 |
| Resource-constrained shortest paths | After 1.0 |
| Less allocation | Every `Complexity:` feature: the performance phase measures how allocation grows, not only time |

**Which milestone stresses which abstraction.** An abstraction is safe
to freeze when two unlike families have consumed it.

| Abstraction | Decision | Introduced | Stressed again by |
|---|---|---|---|
| Vertex and edge identity | D1 | 1 | 2 (caller's keys), 3 (freezing), 6 (round trips), 14 (two graphs at once) |
| Structure policy: loops and parallel edges | D2 | 1 | 9 (spanning trees), 10 (antiparallel edges), 12 (Euler tours) |
| What directed and undirected graphs share | D3 | 1 | 2 (strong against plain components), 3 (undirected view), 9 (arborescence against spanning forest) |
| Conventions for degenerate inputs | D4 | 1 | 2 (components), 5 (hypergraphs), 16 (recognition) |
| Weights and number types | D5 | 2 | 8 (negative weights), 10 (integer capacities and costs), 11 (weighted matching), 15 (floating-point results) |
| Change: mutable, frozen, views | D6 | 1 and 3 | 4 (frozen hypergraph, cross-model view), 9 (incremental connectivity) |
| Result: order and search forest | | 1 | 9 (spanning forest, dominator tree), 7 (join tree) |
| Result: answer or certificate | | 1 | 8 (negative cycle), 10 (minimum cut), 11 (vertex cover), 16 (odd cycle) |
| Result: partition | | 2 | 9 (biconnected components), 12 (cores), 14 (colour classes) |
| Result: graph that maps back to its origin | | 2 | 3 (views), 5 (expansions), 17 (operators) |
| Result: assignment to elements | | 10 | 11 (matching), 14 (colouring) |
| Result: lazy enumeration with cancellation | S2 | 12 | 13 (transversals), 14 (subgraph matches) |
| Result that crosses the two models | D9 | 4 | 5 (expansions), 7 (join tree, hyperpath) |
| Hypergraph structure policy and incidences | D10 to D12 | 4 | 5, 6 (the [interchange format][hif] carries incidence data and empty hyperedges), 7, 13 |
| Seeded randomness | S8 | 3 | 5, 9, 17 |
| Reading and writing, and the errors of malformed input | S3 | 6 | Each format of milestone 6 |

**The freeze is staged.** A breaking change to a foundation type is free
up to checkpoint 1 at 0.3. Between the checkpoints it needs a stated
reason in the change's proposal. After checkpoint 2 at 0.7 it needs a
decision recorded here. igraph, NetworkX and XGI each paid for late
changes with releases that broke their users in bulk ([lesson
11][lessons]).

**Heavy features are spread.** No milestone holds more than two L
features. Milestones 10 and 11 hold two each and are the heaviest
stretch; milestone 12 can come between them.

## 4. The MVP

**The MVP is 0.2**, the end of milestone 2: twelve features, 22 of the
181 points.

**What it holds.** Directed and undirected graphs with the caller's own
vertex values and data; breadth-first and depth-first search;
topological order; cycle finding; connected and strongly connected
components; shortest paths for non-negative weights; A*.

**Why there.**

- It is what most .NET consumers install today. The most-downloaded
  packages of the NuGet sweep are a topological sort with 43 million
  downloads and a cycle detector with 13.9 million, and shortest paths
  and components are substantial in all twelve general-purpose libraries
  ([where .NET is weakest][weakest]).
- 0.1 is not enough: without data maps and keyed vertices a QuikGraph
  user has to keep the maps by hand, and without weights there is no
  shortest path.
- 0.3 is more than needed: a consumer can adopt the library without
  frozen graphs, views or generators.
- It exercises the whole pipeline on every kind of feature before the
  second model starts: a foundation type, a traversal, a result with a
  certificate, a partition, a weighted result and a graph-valued result.

**What it leaves out on purpose.** Hypergraphs, which arrive at 0.4;
flows, matching and enumeration; reading and writing files. The package
readme of 0.2 says so, and says that the API is not stable.

**Releases before it.** 0.1 is packed like every build. Whether it is
published is part of decision S9.

## 5. After 1.0

Themes, not a plan. Cost is in features of the sizes used above.

| Theme | Value | Rough cost | What 1.0 must leave room for |
|---|---|---|---|
| Planarity and embeddings | The only C# planarity test on NuGet is a package from 2019; seven of the twelve libraries are substantial | 6 to 8 features, two or three L | An embedding as a structure beside the graph: the cyclic order of edges at a vertex, keyed by stable edge identity |
| Decompositions and width | Two of the twelve libraries are extensive, and no .NET package computes one | 8 to 10 features, four L | A tree whose nodes are sets of vertices: the join tree of milestone 7 has that shape |
| Canonical labelling and automorphisms | SageMath delegates it to nauty or bliss, and NetworkX and JGraphT have none | 3 or 4 features, all L | Isomorphism results that do not rule out a canonical form later |
| Network analysis: communities, link prediction, spectral methods | The industry catalogue surveyed is extensive in community detection, and six of the twelve libraries are substantial | 10 to 12 features, mostly M; spectral methods need a decision on linear algebra | The partition result; export of adjacency and Laplacian entries without a dependency |
| Partitioning, of graphs and of hypergraphs | No managed multilevel partitioner exists; hypergraph partitioning is the most engineered hypergraph area | 6 to 8 features, several L | Vertex weights as data maps; the partition result |
| Hard optimisation and approximation | Travelling salesman, Steiner trees, maximum cut, exact colouring, feedback sets, postman tours | Open-ended; each is one M or L | The cancellation contract of milestone 12 |
| Dynamic and temporal algorithms | One library of twelve is more than partial | 6 to 10 features | Nothing in the mutable graph that rules out notifying an observer of a change |
| Route planning and constrained paths | Constrained shortest paths are asked for by QuikGraph's users, and the area is one the libraries cover thinly | 4 to 6 features, two L | Preprocessing on a frozen graph that later queries use |
| Classes and trees | Recognition of interval, cograph, split and series-parallel graphs is absent from .NET; three of the twelve libraries are substantial in tree algorithms | 10 to 12 features, mostly M | Certificates in the pattern of milestone 16 |
| Colouring in depth | Edge colouring is absent from NetworkX, JGraphT and .NET | 3 or 4 features | The assignment result of milestone 14, on edges |
| Counting | Motifs, spanning-tree counts, subgraph counts; four of the twelve libraries are substantial in enumeration and counting | 4 to 6 features | Number types wider than 64 bits in results |
| Hypergraph analysis | Centrality, community detection, Laplacians and null models are each extensive in at least one hypergraph library surveyed | 10 to 14 features | Data on incidences (decision D12) |
| Hypergraph theory in depth | Hypertree decompositions, matchings and colourings, tours, canonical forms, repeated vertices | 8 to 12 features, several L | A structure policy that can grow a new option |
| Areas the libraries barely cover | Matroid and submodular optimisation, which no library surveyed records; spanners and distance oracles, for which the landscape names one module of OGDF and two techniques in JGraphT | Open-ended | Nothing known |
| Further models | Mixed graphs, simplicial complexes | 2 to 4 features each, and a position in many contracts | Decisions D3 and D15 |
| Layout and drawing | Among the named .NET libraries layout is already extensive, in MSAGL, and QuikGraph leaves layout to it, to GraphShape and to Graphviz | A package of its own | Coordinates as data maps; decision S4 |
| Parallel execution | Every parallel system surveyed runs on dense indices and a static representation | Per algorithm | The frozen graph of milestone 3; decision S5 |
| Further formats | GML and GEXF are named by ten and seven of the twelve libraries | One S or M each | The exchange package of milestone 6 |

## 6. Decisions that are the maintainer's

None of these is decided here. How another library chose is evidence and
never the source of the decision
(`.claude/rules/project/domain-decisions.md`). Each entry gives the
question, the options, the trade-offs with their evidence, a
recommendation, and the milestone that needs the answer. An answered
decision is recorded in `.claude/rules/project/` by the feature that
first needs it.

**In the order they are needed.**

| Needed before | Decisions |
|---|---|
| 0.1, feature 1.1 | D1, D2, D3, D4, D8, D9, S1, S9, S10 |
| 0.1, feature 1.3 | D6 |
| 0.2 | D5, D7, S7 |
| 0.3 | S5, S8 |
| 0.4 | D10, D11, D12, D15 |
| 0.5 | D13 |
| 0.6 | S3, S4 |
| 0.7 | D14 |
| 0.12 | S2 |
| 1.0 | S6 |

### Domain: graphs

#### D1. What a vertex is, and what an edge is

- **Question.** Is a vertex the caller's own value or an identifier the
  library issues? Does an edge have an identity of its own? Does an
  identifier still name the same element after others are removed?
- **Options.** (a) Caller's values, compared by equality. (b)
  Identifiers issued by the library, with the caller's data kept beside
  the graph. (c) Identifiers underneath, and a keyed layer that maps the
  caller's values to them.
- **Trade-offs.** (a) is what QuikGraph's users know, and it needs no
  map from the caller. It hashes on every access, and JGraphT names
  identity by `equals` and `hashCode` as its main source of user bugs.
  (b) gives arrays and compact storage, and every parallel or GPU system
  surveyed uses a dense index. Its users keep their own maps, as gonum's
  do, and removal becomes the problem: Graphs.jl and igraph renumber,
  petgraph needed a second type, and NetworKit has had deleted-node
  defects open since 2017. (c) has two ways to name a vertex, and more
  surface. Evidence: [lesson 3][lessons].
- **Recommendation.** (c). Vertices and edges both have identifiers of
  their own, never renumbered, and rejected when passed to another
  graph. Feature 2.2 adds the keyed layer.
- **Needed by.** 0.1, feature 1.1. Under (a) or (b), feature 2.2 goes
  and feature 1.1 changes.

#### D2. Self-loops and parallel edges

- **Question.** Does a graph admit self-loops and parallel edges, and
  how does a graph say so?
- **Options.** (a) One type that admits both, with each algorithm saying
  what it does. (b) Separate types for simple graphs and multigraphs.
  (c) One type with a structure policy declared at construction,
  enforced on every change and readable by algorithms.
- **Trade-offs.** (a) is the least surface, and it is where petgraph and
  rustworkx are: multigraphs by default, with algorithms that assume
  simple graphs in prose only. (b) gives a static guarantee and doubles
  every type that D3 and D6 already multiply. (c) checks at run time,
  and every contract must take a position on both classes of input.
  Evidence: [lesson 8][lessons].
- **Recommendation.** (c).
- **Needed by.** 0.1, feature 1.1.

#### D3. Directed, undirected and mixed

- **Question.** How do directed and undirected graphs relate, and is a
  graph with both kinds of edge admitted?
- **Options.** (a) Two families of types with separate interfaces. (b)
  One type with a direction flag read at run time. (c) Separate types
  that share small capability interfaces, so that an algorithm asks for
  what it reads. (d) As (c), and mixed graphs as a third model.
- **Trade-offs.** (a) is QuikGraph's 27 interfaces in disjoint
  hierarchies, with callers converting between them. (b) is what JGraphT
  moved to, and it turns a wrong argument into a run-time failure. (c)
  keeps the compiler's check, at the price of a set of interfaces that
  must stay small. (d) adds a position on mixed input to almost every
  contract; neither QuikGraph tracker holds a request for it, and Guava
  and gonum, the two typed-language APIs profiled, both refuse it.
  Evidence: [lesson 4][lessons], [typed APIs and scale][scale].
- **Recommendation.** (c) for 1.0. Mixed graphs wait, and the capability
  interfaces must not assume that direction belongs to the whole graph.
- **Needed by.** 0.1, feature 1.1. Under (d), milestone 3 gains one M
  feature.

#### D4. The graph with no vertices, and other degenerate inputs

- **Question.** Is the graph with no vertices a graph? If so, is it
  connected, a tree, a forest, bipartite, acyclic?
- **Options.** (a) Not admitted. (b) Admitted, with one written
  convention that every contract cites. (c) Admitted, and decided
  operation by operation.
- **Trade-offs.** (a) makes "remove the last vertex" an error and every
  empty result a special case. (c) is where the libraries are: those
  that state a position state it function by function, and igraph
  reversed its answer on connectedness. (b) costs one document and the
  discipline to cite it. Evidence: [rare and valuable][rare].
- **Recommendation.** (b), with the convention that a graph is connected
  when it has exactly one component. The graph with no vertices is then
  not connected and not a tree, and it is a forest, bipartite and
  acyclic.
- **Needed by.** 0.1, feature 1.1.

#### D5. Weights and number types

- **Question.** Is a weighted graph a kind of graph, or a graph together
  with a weight function given to the operation? Which number types may
  a weight have, and what do a negative weight, an overflow and an
  unreachable vertex mean?
- **Options.** (a) One weight type, `double`, for the whole library. (b)
  Weights as a generic payload of the graph type. (c) Weights outside
  the structure, in data maps or computed, passed to the operation, of
  any number type the operation's contract admits.
- **Trade-offs.** (a) is QuikGraph and JGraphT; exact arithmetic is
  impossible, and "unreachable" becomes a sentinel distance, which
  differs between QuikGraph's algorithms. (b) fixes one weight per
  graph, where a flow needs a capacity and a cost. (c) asks the caller
  to pass one more argument, and asks every contract to state its number
  types; LEDA and LEMON take the type as a parameter, and LEDA states
  when floating-point results are exact. Under option (b) of decision
  S10 the number types cannot be named through the generic math
  interfaces, which `netstandard2.1` lacks, and (c) needs another way
  to state them. Evidence: [lesson 5][lessons].
- **Recommendation.** (c), with no sentinel anywhere, and with each
  contract stating what it does when an integer sum does not fit.
- **Needed by.** 0.2, feature 2.1.

#### D6. Change, snapshots and views

- **Question.** Which graphs can change? What happens to a view, and to
  a traversal in progress, when the graph under it changes?
- **Options.** (a) Mutable graphs only. (b) Mutable graphs and frozen
  snapshots that share what can be read. (c) As (b), with read-only
  views whose rule under change is one of: live, invalidated, or
  undefined.
- **Trade-offs.** (a) is the least surface and gives no representation
  that is compact or safe to share between threads; JGraphT retrofitted
  one after memory complaints. Views need a stated rule: Satsuma has a
  different one for each adaptor, the Boost Graph Library's filtered
  view reports its underlying graph's counts, and Graphs.jl handed out
  its internal storage and fixed it with a breaking change. Evidence:
  [lesson 6][lessons].
- **Recommendation.** (c). A view of a frozen graph is always valid. A
  view or a lazy traversal of a mutable graph fails on its next use
  after a change, as the collections of .NET do.
- **Needed by.** 0.1, feature 1.3, for traversals; 0.3 for snapshots and
  views.

#### D7. Implicit graphs

- **Question.** Is a successor function, with no stored vertices, a
  graph in Graphmatter?
- **Options.** (a) No: search functions may take one, and it is not a
  graph. (b) Yes, for the operations that only read successors.
- **Trade-offs.** (b) lets one search serve stored and implicit graphs,
  which grid and state-space search need; game developers are a visible
  share of QuikGraph's reporters. It makes "the number of vertices"
  unavailable to those operations, which the capability interfaces of D3
  must express. (a) keeps the model small and gives two search
  implementations.
- **Recommendation.** (b), limited in 1.0 to traversal and A*.
- **Needed by.** 0.2, feature 2.6.

#### D8. Terms and spelling

- **Question.** Which words name the domain in the public surface?
- **Options.** Vertex or node. One word, edge, for both models' graphs,
  or arc for a directed one. Source and target, or tail and head, for
  the ends of a directed edge. American or British spelling in
  identifiers.
- **Trade-offs.** QuikGraph's edges have a `Source` and a `Target`,
  undirected ones included, which a user reported as surprising. The
  directed-hypergraph literature says tail and head. The .NET naming
  guidelines, which the coding standards bind this repository to, use
  American spelling. Advanced.Algorithms froze misspelled names into its
  1.0.
- **Recommendation.** Vertex, edge and hyperedge; tail and head in both
  models, so that the two share one vocabulary; American spelling in
  identifiers and XML documentation.
- **Needed by.** 0.1, feature 1.1.

### Domain: hypergraphs

#### D9. Graphs and hypergraphs in the type system

- **Question.** Is a graph a hypergraph whose hyperedges have two ends,
  in the type system?
- **Options.** (a) One hierarchy: a graph is a 2-uniform hypergraph. (b)
  Two models side by side, with conversions and views in both
  directions.
- **Trade-offs.** (a) is one vocabulary, and every graph algorithm then
  accepts a type whose general case it cannot handle. JUNG built its
  graph interfaces on a hypergraph interface and removed it; XGI's
  simplicial complex subclasses its hypergraph and overrides mutation
  methods to raise. (b) keeps each model's invariants and writes each
  crossing down with its cost. None of the twelve general-purpose
  libraries treats hypergraphs as first-class. Evidence: [lesson
  13][lessons], [rare and valuable][rare].
- **Recommendation.** (b), in one package and with one vocabulary for
  identity, structure policy, data and freezing.
- **Needed by.** 0.1, feature 1.1. Under (a), milestone 4's two model
  features come before milestone 1.

#### D10. The structures a hypergraph admits

- **Question.** Does a hypergraph admit an empty hyperedge, a hyperedge
  with one vertex, two hyperedges with the same vertices, a vertex twice
  in one hyperedge, a vertex in no hyperedge? Is a hyperedge identified
  by its vertices or by an identifier?
- **Options.** For each structure: admitted, not admitted, or admitted
  under a structure policy as in D2.
- **Trade-offs.** The literature is split on the empty hyperedge, on
  repeated hyperedges and on isolated vertices, and no source read
  admits a vertex twice in a hyperedge. The dual is closed only where
  empty and repeated hyperedges are admitted. HyperNetX cannot represent
  an isolated vertex or an empty hyperedge; XGI admits both since a
  release that ended a long inconsistency; KaHyPar warns on an empty
  hyperedge and Mt-KaHyPar rejects it. HyperNetX and XGI identify a
  hyperedge apart from its members, and halp by its content. Evidence:
  [definitions the literature does not agree on][definitions].
- **Recommendation.** Identity by identifier, as in D1. Isolated
  vertices and single-vertex hyperedges admitted. Empty and repeated
  hyperedges under the structure policy. A vertex twice in a hyperedge
  not admitted in 1.0.
- **Needed by.** 0.4, feature 4.1.

#### D11. The directed hyperedge

- **Question.** What is a directed hyperedge?
- **Options.** (a) A tail set and a head set. (b) As (a), with a single
  head vertex. (c) An ordered sequence of vertices. (d) A role on each
  incidence.
- **Trade-offs.** (a) is the model of the directed-hypergraph
  literature; it leaves open whether the two sets may share a vertex and
  whether one may be empty. (b) is enough for Horn-clause applications
  and too little for the rest. (c) and (d) do not carry the literature's
  B- and F-notions. Among the hypergraph libraries three models compete:
  tail and head sets, an ordered vertex sequence, and separate in- and
  out-incident sets. The [interchange format][hif] carries a head or
  tail direction on each incidence. Evidence: [definitions the
  literature does not agree on][definitions], [lesson 13][lessons].
- **Recommendation.** (a), with the two sets disjoint, and with an empty
  tail or head under the structure policy.
- **Needed by.** 0.4, feature 4.2.

#### D12. Data on incidences

- **Question.** Can data be attached to a pair of a vertex and a
  hyperedge?
- **Options.** (a) No: data on vertices and hyperedges only. (b) Yes: an
  incidence can be named, and data maps can be keyed by it.
- **Trade-offs.** (a) is XGI, where it blocks Laplacians with
  edge-dependent vertex weights. (b) is HyperNetX and the [interchange
  format][hif], whose incidences carry a weight and attributes;
  SimpleHypergraphs.jl puts its only weight there. (b) costs an identity
  for incidences. Evidence: [lesson 13][lessons].
- **Recommendation.** (b).
- **Needed by.** 0.4, feature 4.1.

#### D13. Which path, which acyclicity, which dual

- **Question.** The literature has several notions of path, cycle,
  connectivity and acyclicity in a hypergraph, and two of dual. Which
  does an unqualified name mean?
- **Options.** (a) One notion of each owns the plain name. (b) No plain
  name: every operation carries its qualifier.
- **Trade-offs.** (a) reads well and is wrong for the reader who assumed
  the other notion. Topos.Hypergraph documents that a cycle test on its
  clique projection is true on almost any real hypergraph. (b) is longer
  and cannot be misread. Evidence: [problems that are genuinely
  hypergraph problems][hypergraph-problems].
- **Recommendation.** (b): Berge, s-, B- and F- for walks and
  connectivity; alpha, beta, gamma and Berge for acyclicity. "Dual"
  means the hypergraph with vertices and hyperedges exchanged, and the
  hypergraph of minimal transversals is called that.
- **Needed by.** 0.5, feature 5.2.

#### D14. The weight of a hyperpath

- **Question.** What does "shortest" mean for a hyperpath, which is a
  sub-hypergraph and not a sequence?
- **Options.** (a) A measure defined step by step from the tail of each
  hyperedge. (b) The total weight of the hyperedges used, each counted
  once. (c) Both, under different names.
- **Trade-offs.** (a) is what the literature's shortest-hyperpath
  procedures compute. (b) is the measure a reader may expect, and the
  field taxonomy records it as NP-hard already for the number of
  hyperedges. (c) puts a polynomial and a hard problem side by side
  under similar names.
- **Recommendation.** (a) in 1.0, under the names the literature gives
  each measure. (b) belongs to hard optimisation after 1.0.
- **Needed by.** 0.7, feature 7.3.

#### D15. Simplicial complexes

- **Question.** Is a simplicial complex part of Graphmatter's domain?
- **Options.** (a) No. (b) As a property of a hypergraph that can be
  tested and produced by closure. (c) As a model with its own
  algorithms.
- **Trade-offs.** (c) is topology, with algorithms of its own. XGI's
  simplicial complex subclasses its hypergraph and overrides mutation
  methods to raise. (b) is two operations.
- **Recommendation.** (a) for 1.0, and (b) with hypergraph theory in
  depth. Never by inheritance.
- **Needed by.** 0.4, only to confirm that the model need not carry it.

### Scope

#### S1. What every contract commits to

- **Question.** Does every operation state its complexity, and does
  every decision return a certificate?
- **Options.** Complexity: (a) for every algorithm and data-structure
  operation whose bound a consumer relies on; (b) only where the bound
  sets the library apart; (c) not before the freeze. Certificates: (i)
  wherever the algorithm produces one at no asymptotic cost; (ii) on
  request; (iii) none.
- **Trade-offs.** (a) is 77 of the 98 features and one more gate for
  each. QuikGraph states complexity nowhere, NetworkX in 27 of 183
  modules, and Net.Code.Graph for every operation; the complaints
  against QuikGraph are about allocation, which the performance phase
  measures. (c) leaves every bound unchecked until the surface is
  frozen. SageMath returns a witness with a decision on request, and
  LEDA ships result checkers beside its algorithms. Evidence: [rare and
  valuable][rare].
- **Recommendation.** (a) and (i).
- **Needed by.** 0.1, feature 1.1. Under (b), the gate count falls by
  about 40.

#### S2. Dependencies, and algorithms that may not end soon

- **Question.** May the core depend on another package or on native
  code? What does an operation with exponential worst case promise?
- **Options.** (a) No dependency; exact algorithms in managed code;
  every such operation can be cancelled and says so. (b) A solver behind
  a separate package.
- **Trade-offs.** (b) buys exact answers from a general solver, as Maple
  does with SAT encodings and KaHIP with integer programming. OGDF's
  bundled solver is a recurring maintenance cost, Satsuma's weighted
  matching is unreleased code that goes through integer programming, and
  the .NET package of OR-Tools needs five native runtime packages.
  Evidence: [lesson 9][lessons], [catalogues and
  specialists][specialists].
- **Recommendation.** (a).
- **Needed by.** 0.12, feature 12.3.

#### S3. Exchange formats and persistence

- **Question.** Which formats, in which package, and does Graphmatter
  persist graphs in a format of its own?
- **Options.** (a) Everything in one package. (b) The core, and one
  exchange package for text formats. (c) A package for each format. A
  binary format of its own: yes or no.
- **Trade-offs.** QuikGraph's serializable core types and
  `BinaryFormatter` are the stated reason no .NET 5 target shipped.
  GraphML and DOT are named by all twelve general-purpose libraries
  ([table stakes][table-stakes]). Mermaid is not among the formats the
  landscape counts: it is here as a writer only, because Fourthwall, one
  of the maintainer's two projects that need a graph library, exports
  its graphs as DOT and as Mermaid, with labels on vertices and edges.
  The [hypergraph interchange format][hif] is at version 0.1.2 and may
  still change. (c) multiplies the packed projects that the package
  rules govern.
- **Recommendation.** (b), with the nine formats of milestone 6 and no
  format of its own.
- **Needed by.** 0.6, feature 6.1, which creates the second packed
  project.

#### S4. Layout and drawing

- **Question.** Does Graphmatter compute positions for drawing?
- **Options.** (a) Never: it writes DOT, and positions are data a caller
  attaches. (b) In a package of its own after 1.0. (c) In 1.0.
- **Trade-offs.** MSAGL is a layout engine for .NET, and QuikGraph
  leaves layout to it, to GraphShape and to Graphviz. QuikGraph's SVG
  export depended on a web service that closed. Five of the twelve
  libraries are substantial in layout. (c) is a field of its own.
- **Recommendation.** (a) for 1.0, and (b) reconsidered with the
  planarity theme.
- **Needed by.** 0.6, feature 6.3, only if the DOT writer is to carry
  positions; otherwise 1.0.

#### S5. Parallel and GPU execution

- **Question.** Does Graphmatter run algorithms in parallel?
- **Options.** (a) No: algorithms are sequential, and a frozen graph is
  safe for concurrent readers. (b) Opt-in parallel variants after 1.0.
  (c) In 1.0. GPU: in or out.
- **Trade-offs.** Every parallel and GPU system surveyed needs dense
  indices and a representation that is loaded once, which is the frozen
  graph. Acceleration is hard to sustain: the GPU backend of NetworkX
  was retired with no successor. Evidence: [typed APIs and
  scale][scale].
- **Recommendation.** (a) for 1.0, which keeps (b) open. GPU out.
- **Needed by.** 0.3, feature 3.1, whose contract guarantees the
  concurrent readers.

#### S6. Network analysis

- **Question.** How far does Graphmatter go beyond combinatorial
  algorithms, into community detection, link prediction and processes on
  networks?
- **Options.** (a) Not at all. (b) After 1.0, in the core package. (c)
  After 1.0, in a package of its own. (d) A first set in 1.0.
- **Trade-offs.** Centrality is in 1.0 because nine of the twelve
  libraries are substantial in it. Community detection is substantial in
  six, and the industry catalogue surveyed is extensive in it. It is not
  among what QuikGraph's users asked for. (d) widens a 1.0 that is
  already 98 features.
- **Recommendation.** After 1.0, as the first theme that demand pulls
  in. (b) or (c) is decided then.
- **Needed by.** 1.0, for the list of what is left out.

#### S7. QuikGraph's users

- **Question.** Is moving QuikGraph's users over a goal?
- **Options.** (a) No. (b) A migration guide, kept current from the MVP
  on. (c) A package with QuikGraph-shaped adapters.
- **Trade-offs.** QuikGraph has 18.9 million downloads and no release
  since 2022-07-04, and its users keep asking which fork is real.
  Net.Code.Graph ships a migration guide. (c) would carry QuikGraph's
  interface hierarchy, which is what its users complain of, into
  Graphmatter's surface.
- **Recommendation.** (b).
- **Needed by.** 0.2, the MVP.

#### S8. What a seed promises

- **Question.** Is the output of a seeded generator, or of a randomised
  algorithm, part of its contract?
- **Options.** (a) No promise beyond one version. (b) The same seed
  gives the same output on every platform within a major version. (c)
  Forever.
- **Trade-offs.** (a) lets an implementation improve freely and breaks
  every consumer's recorded test. (c) makes any change to a generator a
  breaking change. (b) needs the sequence of random numbers to be
  specified by Graphmatter and not left to the runtime.
- **Recommendation.** (b).
- **Needed by.** 0.3, feature 3.5.

#### S9. Claimed operating systems, and what is published

- **Question.** Which operating systems does the package claim, and from
  which version on is it published?
- **Options.** Operating systems: Linux alone; Linux and Windows; Linux,
  Windows and macOS. Publishing: every milestone from 0.1; from the MVP;
  only release candidates.
- **Trade-offs.** The package rules have the maintainer name the claimed
  operating systems when CI first runs the tests, which feature 1.1
  does. The core is managed code with no platform call; the exchange
  package reads text, where line endings and culture differ between
  platforms. Each claimed system multiplies CI time.
- **Recommendation.** All three systems. Publish from 0.2.
- **Needed by.** 0.1, feature 1.1.

#### S10. Claimed target frameworks

- **Question.** Which target frameworks does the package claim? Is
  `net10.0` alone enough, or does a consumer that cannot load a
  `net10.0` assembly count?
- **Options.** (a) `net10.0` alone, which is the standing claim. (b)
  `net10.0` and `netstandard2.1`, from feature 1.1. (c) `net10.0` alone
  until 1.0, with `netstandard2.1` considered afterwards.
- **Trade-offs.** The package rule states `net10.0` and no other target
  framework, and one is added on the maintainer's instruction alone.
  Unity is the consumer that cannot load such a package: the rule set's
  Unity package archetype has every library that feeds a Unity package
  claim `netstandard2.1`, because Unity loads no assembly built for
  `net5.0` or later. Game developers on Unity are a visible share of
  QuikGraph's reporters, and no member of the QuikGraph line has a
  maintained release on a current .NET target ([QuikGraph][quikgraph]).
  Of the maintainer's two projects that need a graph library, Fourthwall
  targets `net10.0` alone, and Slipgate's analysis library must have a
  `netstandard2.1` build. (b) builds and tests every feature twice and
  needs a test TFM named for the `netstandard2.1` build. That test TFM
  must be older than `net10.0`, because a test project on `net10.0` or
  later takes the `net10.0` build, and every such release is out of
  Microsoft's support: .NET 8 and .NET 9 left it on 2026-11-10. The
  library rule keeps a test TFM whose release is out of support, and has
  the maintainer decide what to do when the SDK, a package or a tool
  reports it. (b) also gives up what `netstandard2.1` lacks: the generic
  math interfaces, static abstract interface members and the built-in
  priority queue. The `netstandard2.1` build is tested on its test TFM
  and not in Unity, so the claim says nothing about Unity itself. (c)
  stays open only while the public surface uses nothing that
  `netstandard2.1` lacks; after that, adding the framework is a breaking
  change. Removing a claimed framework is a breaking change as well. The
  landscape does not survey when Unity will load assemblies built for
  current .NET.
- **Recommendation.** (b). It is the only option under which Slipgate
  can use Graphmatter, and it costs least at feature 1.1, before any
  surface exists. No size changes under any option: under (b), feature
  1.1 also brings the second build and its test TFM into CI, and
  decision D5 is answered with it in view.
- **Needed by.** 0.1, feature 1.1, which sets the first packed project's
  target frameworks and records the answer in the package rule. The
  exchange package makes its own claim when feature 6.1 creates it.

[landscape]: landscape.md
[decisions]: #6-decisions-that-are-the-maintainers
[s1]: #s1-what-every-contract-commits-to
[order]: #3-why-this-order
[lessons]: landscape.md#what-the-design-mistakes-of-existing-libraries-teach
[after]: #5-after-10
[mvp]: #4-the-mvp
[table-stakes]: landscape.md#table-stakes
[quikgraph]: landscape.md#quikgraph-and-the-quickgraph-lineage
[weakest]: landscape.md#where-the-net-ecosystem-is-weakest
[rare]: landscape.md#rare-and-valuable
[definitions]: landscape.md#definitions-the-literature-does-not-agree-on
[hypergraph-problems]: landscape.md#problems-that-are-genuinely-hypergraph-problems
[scale]: landscape.md#cross-cutting-observations-typed-apis-and-scale
[specialists]: landscape.md#cross-cutting-observations-catalogues-and-specialists
[hif]: https://github.com/HIF-org/HIF-standard
