Comparison of commonalities and differences between LDP, Hydra and LDF APIs

## Specs

* http://www.w3.org/TR/ldp/
* http://www.w3.org/TR/ldp-paging/
* http://www.hydra-cg.com/spec/latest/core/
* http://www.hydra-cg.com/spec/latest/linked-data-fragments/
* http://www.hydra-cg.com/spec/latest/triple-pattern-fragments/

## Issues

Hydra
* [Interoperability with Linked Data Platform (especially regarding collections and paging)](https://github.com/HydraCG/Specifications/issues/36)
* [Add support for describing headers accepted in supported operations](https://github.com/HydraCG/Specifications/issues/99)
* [The TPF spec should recommend paging](https://github.com/HydraCG/Specifications/issues/92)
* [Discuss how usage of Collections "breaks" relationships](https://github.com/HydraCG/Specifications/issues/41)

## Data vs. API

LDP and Hydra/LDF provide vocabularies for describing APIs, distinct from vocabularies to describe data which agents can pragmatically access through those interfaces.

### Vocabulary terms linking Data and API

* Link relations [describedBy](http://www.w3.org/TR/ldp/#link-relation-describedby) & [describes](https://tools.ietf.org/html/rfc6892)
* [foaf:primaryTopic](http://xmlns.com/foaf/spec/#term_primaryTopic)
* [void:inDataset](http://vocab.deri.ie/void#inDataset)

## Collections
* http://www.w3.org/TR/ldp/#ldpdc | http://www.w3.org/TR/ldp/#ldpic
* http://www.hydra-cg.com/spec/latest/core/#collections | https://www.w3.org/community/hydra/wiki/Collection_Design
* http://www.w3.org/TR/2015/WD-activitystreams-core-20151006/#collections

### Paging
* http://www.w3.org/TR/ldp-paging/
* http://www.hydra-cg.com/spec/latest/core/#collections
* http://www.hydra-cg.com/spec/latest/triple-pattern-fragments/#paging
* http://www.w3.org/TR/2015/WD-activitystreams-core-20151006/#collections

## Describing responses
One of main difference between LDP and Hydra/LDF seems to relate to difference in where one can find statements about the response. While LDP puts it in HTTP Headers, Hydra/LDF include it in the body of response.

See also:

* http://ruben.verborgh.org/blog/2015/10/06/turtles-all-the-way-down/