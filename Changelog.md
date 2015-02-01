## 0.8

**Breaking changes**
* Elasticsearch config variable is now static. Please update any __es_config variables to be static. ([commit](https://github.com/iverberk/larasearch/commit/c8adecc99fb583172231d761d9165f37cc6697a8))

**Bugfixes**
* Only use lowercase index names [[GH-44](https://github.com/iverberk/larasearch/pull/44)]

**Improvements**
* Custom Elasticsearch document identifiers [[commit](https://github.com/iverberk/larasearch/commit/58de9bdacfc7a499a3b255c4bb402999075ae358)]
* User-defined logic to control the reindexing of changed models [[commit](https://github.com/iverberk/larasearch/commit/042a8d187290cf30d39a55828b1b67be33097aa9)]
* Convenience function to easily send custom queries to Elasticsearch [[commit](https://github.com/iverberk/larasearch/commit/15b5ba499b2550f20ccefc19bb9d6ce682dd5338)]
* Search directly on a document identifier [[commit](https://github.com/iverberk/larasearch/commit/127138d03cabc90e46c19882f50190f38aded52b)]
* Proxy class variable is now protected to allow inheritance ([commit](https://github.com/iverberk/larasearch/commit/744546628cd3fca1297789e8286b9e34da70ec10))
* (Re)indexing can now be enabled or disabled globally [[commit](https://github.com/iverberk/larasearch/commit/5cb9576e679e1e552cb12bd7fe235fa958cd06e6)]

## 0.7.1

Start of changelog