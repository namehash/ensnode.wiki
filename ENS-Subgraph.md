# Reference materials

* [Official ENS Docs](https://docs.ens.domains/web/subgraph)
* [ENS Subgraph Source Code](https://github.com/ensdomains/ens-subgraph)

# Official Hosted ENS Subgraph

[The Graph](https://thegraph.com/) network provides an ["official" hosted ENS Subgraph](https://thegraph.com/explorer/subgraphs/5XqPmWe6gjyrJtFn9cLy237i4cWw2j9HcUJEXsP5qGtH?view=Query&chain=arbitrum-one).

# NameHash Labs Hosted Graph Node Instance

NameHash Labs is operating their own [Graph Node](https://thegraph.com/docs/en/indexing/tooling/graph-node/) instance which can be found at http://prod-appli-y5h8alo7ts7p-1240096476.us-east-1.elb.amazonaws.com:8030. An [interactive GraphQL Playground](http://prod-appli-y5h8alo7ts7p-1240096476.us-east-1.elb.amazonaws.com:8030/graphql/playground) is also available.

This Graph Node instance is currently indexing two variations of the ENS Subgraph:
1. (OLD) Subgraph Id: QmZaaikhjGyyRoZ8pmLa7Kb6qEHocGmpAHy2FtRNzyRjsj
   * This is an older version of the ENS Subgraph, published MMM, DD, YYYY.
   * As of the time of writing this wiki page, the indexing of this subgraph is fully synced with the latest block on mainnet.
2. (NEW) Subgraph Id: QmVsj1tYQ84DZH3NHAbZKjQ5agQ5Gt6VusUBf67CU32FWP
   * As of the time of writing this wiki page:
     * This is the latest version of the ENS Subgraph, published [Feb 14, 2024](https://github.com/ensdomains/ens-subgraph/commit/c8447914e8743671fb4b20cffe5a0a97020b3cee).
     * The subgraph is NOT fully synced with the latest block on mainnet.

These Subgraph Ids are understood to be distinct from the "official" hosted ENS subgraph because they are associated with our own hosted Graph Node instance that is not participating in The Graph's distributed network of indexers.

This server is running Graph Node version XXX. This is not the latest version, but it is understood that version updates have no impact on the  data being indexed.

[This query](http://prod-appli-y5h8alo7ts7p-1240096476.us-east-1.elb.amazonaws.com:8030/graphql/playground?query=%7B%0A%20%20indexingStatuses%20%7B%0A%20%20%20%20subgraph%0A%20%20%20%20health%0A%20%20%20%20historyBlocks%0A%20%20%20%20paused%0A%20%20%20%20synced%0A%20%20%20%20chains%20%7B%0A%20%20%20%20%20%20network%0A%20%20%20%20%20%20chainHeadBlock%20%7B%0A%20%20%20%20%20%20%20%20number%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20latestBlock%20%7B%0A%20%20%20%20%20%20%20%20number%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D) can be sent to the Graph Node instance linked above to check the live indexing status of each subgraphs.

## Querying the new ENS subgraph

New subgraph queries can be executed here: http://prod-appli-y5h8alo7ts7p-1240096476.us-east-1.elb.amazonaws.com:8000/subgraphs/name/namehash/ens-subgraph-2/graphql

