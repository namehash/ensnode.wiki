# Reference materials

* [Official ENS Docs](https://docs.ens.domains/web/subgraph)
* [ENS Subgraph Source Code](https://github.com/ensdomains/ens-subgraph)

# Official Hosted ENS Subgraph

[The Graph](https://thegraph.com/) network provides an ["official" hosted ENS Subgraph](https://thegraph.com/explorer/subgraphs/5XqPmWe6gjyrJtFn9cLy237i4cWw2j9HcUJEXsP5qGtH?view=Query&chain=arbitrum-one).

# NameHash Labs Hosted Graph Node Instance

NameHash Labs is operating an independent [Graph Node](https://thegraph.com/docs/en/indexing/tooling/graph-node/) instance and making it freely available for the ENS community. It can be found at http://graphnode.namehashlabs.org:8030. An [interactive GraphQL Playground](http://graphnode.namehashlabs.org:8030/graphql/playground) is also available.

This server is running [Graph Node version 0.33.0](https://github.com/graphprotocol/graph-node/releases/tag/v0.33.0). The latest Graph Node release (as of this writing) is [version 0.36.0](https://github.com/graphprotocol/graph-node/releases), however it is understood that this version update has no impact on the data being indexed.

## NameHash Labs Hosted ENS Subgraphs

Our Graph Node instance is currently indexing two variations of the ENS Subgraph. The live status can be monitored with [this query](http://graphnode.namehashlabs.org:8030/graphql/playground?query=%7B%0A%20%20indexingStatuses%20%7B%0A%20%20%20%20subgraph%0A%20%20%20%20health%0A%20%20%20%20historyBlocks%0A%20%20%20%20paused%0A%20%20%20%20synced%0A%20%20%20%20chains%20%7B%0A%20%20%20%20%20%20network%0A%20%20%20%20%20%20chainHeadBlock%20%7B%0A%20%20%20%20%20%20%20%20number%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20latestBlock%20%7B%0A%20%20%20%20%20%20%20%20number%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D).
1. (OLD) Subgraph Id: QmZaaikhjGyyRoZ8pmLa7Kb6qEHocGmpAHy2FtRNzyRjsj
   * This is an older version of the ENS Subgraph, published [Jan 08, 2024](https://github.com/graphprotocol/ens-subgraph/commit/c68a889e0bcdc6d45033778faef19b3efe3d15fe).
   * As of the time of writing this wiki page, the indexing of this subgraph is fully synced with the latest block on mainnet.
   * [Interactive GraphiQL Explorer](http://graphnode.namehashlabs.org:8000/subgraphs/name/namehash/ens-subgraph/graphql)
2. (NEW) Subgraph Id: QmVsj1tYQ84DZH3NHAbZKjQ5agQ5Gt6VusUBf67CU32FWP
   * As of the time of writing this wiki page:
     * This is the latest version of the ENS Subgraph, published [Feb 15, 2024](https://github.com/graphprotocol/ens-subgraph/commit/c8447914e8743671fb4b20cffe5a0a97020b3cee).
     * The subgraph is NOT fully synced with the latest block on mainnet.
   * [Interactive GraphiQL Explorer](http://graphnode.namehashlabs.org:8000/subgraphs/name/namehash/ens-subgraph-2/graphql)

These Subgraph Ids are understood to be distinct from the "official" hosted ENS subgraph because they are associated with our own hosted Graph Node instance that is not participating in The Graph's distributed network of indexers.