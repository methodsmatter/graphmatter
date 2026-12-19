# Domain decisions

What Graphmatter's graphs and hypergraphs are is decided in this repository,
for this library.

- A decision about the domain — which structures a graph or hypergraph
  admits, which classes of input a contract must take a position on, how an
  operation treats each — is made in the context of Graphmatter alone, and
  the maintainer approves it.
- An example in a tool this repo uses, or in any other repository, shows how
  that tool works. It is an example and nothing more: never the source of a
  domain decision here.
- The domain input classes are defined in this repo: they go in the
  `context:` field of `openspec/config.yaml`, under a line reading
  `Input classes:`. Each is stated in Graphmatter's own terms, with no
  reference to a plugin or to another repository.
- No domain input class is defined yet. Each is added when the feature that
  makes it possible is specified.
