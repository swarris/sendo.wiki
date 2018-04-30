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

Get all elements in pathway _ec00300_ and show relationships _produces, usedby, ECrel,reaction_.
```CYPHER
MATCH 
path=(n:pathway{name:'path:ec00300'}) <-[:in]-(a) WITH a,n 
OPTIONAL MATCH 
p=(a)-[r:produces|usedby|ECrel|reaction]-(b)
WHERE (b)-[:in]->(n) 
RETURN p,n
```

## GO+KEGG
match p = (e:enzyme)-[:crossConnect]-(:GOTerm) where (e)-[:in]-(:pathway{name:'path:ec00300'}) with p,e optional match q =(e)-[]-(e2:enzyme) where (e2)-[:in]-(:pathway{name:'path:ec00300'}) return q,p

MATCH (n:pathway{name:'path:ec00062'}) <-[:in]-(a) where a.group <> 'unclassified' with a,n match p=(a)-[:usedby|produces]-(b)  where (b)-[:in]->(n) with n,p,a optional match go=(a)-[:crossConnect]->() return n, a,p, go
Production missing
match(p:pathway{name:'path:ec00630'})<-[:in]-(e:enzyme) where e.group = 'noChytObl' with e optional match prod = (c1)-[:usedby]->(e)-[:produces]-(c2) return prod, e

match(p:pathway{name:'path:ec00630'})<-[:in]-(e:enzyme) where e.group = 'noChytObl' with e optional match prod = (c1)-[:usedby]->(e)-[:produces]-(c2), optional match go=(g)<-[:crossConnect]-(e) return go, prod, e

match(p:pathway{name:'path:ec00630'})<-[:in]-(e:enzyme) where e.group = 'noChytObl' with e optional match prod = (c1)-[:usedby]->(e)-[:produces]-(c2) optional match go=(g)<-[:crossConnect]-(e) with prod, go,g optional match fullGo=(headNode)<-[:ISA*]-(g) where headNode.name = 'biological_process' or headNode.name = 'cellular_component' or headNode.name = 'molecular_function'  return go, prod, fullGo
