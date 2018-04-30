# Some example cypher queries

## GO example

Get path from top-level _biological process_ to GO term 0032940 and *only single subsequent* level:
```SQL
MATCH 
p = (n:GOTerm {name:'biological process'})<-[:ISA*]-(m:GOTerm {id:'GO:0032940'} )<-[:ISA]-(o) 
RETURN p
```

Get path from top-level _biological process_ to GO term 0032940 and *all subsequent* levels:
```SQL
MATCH 
p = (n:GOTerm {name:'biological process'})<-[:ISA*]-(m:GOTerm {id:'GO:0032940'} )<-[:ISA*]-(o) 
RETURN p
```

## KEGG Example

Get all elements in pathway _ec00300_ and show relationships _produces, usedby, ECrel,reaction_:
```SQL
MATCH 
path=(n:pathway{name:'path:ec00300'}) <-[:in]-(a) WITH a,n 
OPTIONAL MATCH 
p=(a)-[r:produces|usedby|ECrel|reaction]-(b)
WHERE (b)-[:in]->(n) 
RETURN p,n
```

## GO+KEGG

Show links between enzymes from pathway _ec00300_ and GO terms:
```SQL
MATCH
p = (e:enzyme)-[:crossConnect]-(:GOTerm) 
WHERE (e)-[:in]-(:pathway{name:'path:ec00300'}) 
WITH p,e 
OPTIONAL MATCH
q =(e)-[]-(e2:enzyme) 
WHERE (e2)-[:in]-(:pathway{name:'path:ec00300'}) 
RETURN q,p
```

Show only enzymes in pathway _ec00062_ which where found in Interproscan and give related compounds and GO terms
```SQL
MATCH 
(n:pathway{name:'path:ec00062'}) <-[:in]-(a) 
WHERE a.group <> 'unclassified' 
WITH a,n 
MATCH 
p=(a)-[:usedby|produces]-(b)  
WHERE (b)-[:in]->(n) 
WITH n,p,a 
OPTIONAL MATCH 
go=(a)-[:crossConnect]->() 
RETURN n, a,p, go
```


## Production missing in 'ChytObl' 

Only KEGG data:
```SQL
MATCH 
(p:pathway{name:'path:ec00630'})<-[:in]-(e:enzyme) 
WHERE e.group = 'noChytObl' 
WITH e 
OPTIONAL MATCH 
prod = (c1)-[:usedby]->(e)-[:produces]-(c2) 
RETURN prod, e
```

KEGG and GO terms:
```SQL
MATCH
(p:pathway{name:'path:ec00630'})<-[:in]-(e:enzyme) 
WHERE e.group = 'noChytObl' 
WITH e 
OPTIONAL MATCH 
prod = (c1)-[:usedby]->(e)-[:produces]-(c2), 
OPTIONAL MATCH 
go=(g)<-[:crossConnect]-(e) 
RETURN go, prod, e
```

With KEGG and GO terms, tracing back to the top-level GO terms:
```SQL
MATCH
(p:pathway{name:'path:ec00630'})<-[:in]-(e:enzyme) 
WHERE e.group = 'noChytObl' 
WITH e 
OPTIONAL MATCH 
prod = (c1)-[:usedby]->(e)-[:produces]-(c2) 
OPTIONAL MATCH 
go=(g)<-[:crossConnect]-(e) 
WITH prod, go,g 
OPTIONAL MATCH 
fullGo=(headNode)<-[:ISA*]-(g) 
WHERE headNode.name = 'biological process' or headNode.name = 'cellular component' or headNode.name = 'molecular function'  
RETURN go, prod, fullGo
```