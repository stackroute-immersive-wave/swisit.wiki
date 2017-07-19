
***
**Intent Graph**


The next graph used in neo4j is intent graph.

In intent graph, we have two types of nodes-intent and terms.

The terms are linked to intent with a relationship of indicatorof or counterindicatorof with a property named weight.

The indicator of specifies that the term is relevant to the intent and the weight specifies to how extent the term is linked with that intent.

The counterindicator of specifies that the term is not relevant to the intent and the weight here specifies to how extent the term is not linked with that intent.