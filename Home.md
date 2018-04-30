List of available scripts in the kegg_go source folder:
 
### addAllCounts2DB.py

This script processes the interproscan XML output for GO term annotations and adds them to the neo4j database.
Please change hostname, username and password. 
Change levels for more or less details (line 89)
Input: interproscan.xml [proteinFiles.fasta]+ 
```bash
python3 addAllCounts2DB interproscan.xml proteinFiles*.fasta)
```

### addCount2DBorthoGroups.py

Processes GO term statistics for orthogroups.
Input: text file (csv for example) with genes belonging to a set of orthogroups (for example 'only in S.endo.'), interproscan XML output and [proteinFiles.fasta]+
```bash
python3 addCounts2DBorthoGroups.py sendo_specific.csv interproscan.xml *.fasta
```
Output: GO terms statistics on each protein files

### comparePathways.py

Processes the Interproscan output for KEGG pathway information. Gets all relevant pathways from KEGG and creates per grouping a PDF.
The enzymes in the pathway are colored based on present/absent in the group of species.
Input: kegg.txt: gene ids (<xref id=) + kegg ids from interproscan output, *.faa': protein files for IDs
```bash
python3 drawPathways.py kegg.txt *.faa'
```

### controlPathways.py

Script to process Interproscan output of a reference species. The pathway PDFs are colored for TP, FP,TN and FN.  
Input: keggmap: KEGG map identifier, kegg.txt: gene ids (<xref id=) + kegg ids, control.faa: protein file for IDs
```bash
python3 drawPathways.py keggmap kegg.txt control.faa
```

### getEC.py

Basic script to query KEGG for information on an EC number
```bash
python3 getEC.py 1.2.3.4
```

### getKO.py

Basic script to query KEGG for information on an KO number
```bash
python3 getKO.py KO01234
```

### go2excel.py

This script outputs a .csv per protein file with gene identifiers and GO terms found in Interproscan results.
```bash
python3 go2excel.py interproscan.xml proteins*.fasta
```

### goGrouping.py

Sets per group of species statistics on the GO terms in a Neo4j database and reports these in a tsv file on level 1 and 2 of GO.
```bash
python3 goGrouping.py interproscan.xml *.fasta
```

### goOrtho.py

Sets per orthogroup statistics on the GO terms in a Neo4j database and reports these in a tsv file on level 1 and 2 of GO.
```bash
python3 goGrouping.py interproscan.xml *.fasta
```

### goTerms.py

Adds the GO basic file to the Neo4j database.
```bash
python3 goTerms.py go-basic.obo
```

### linkEC2Gene.py

Reports per organism which ECs are found in which genes by Interproscan TSV output (not XML!).
```bash
python3 linkEC2Gene.py kegg.tsv listOfECsOfInterest.csv *.fasta
```

### linkKEGG2GO.py

Links enzymes to compounds and GO terms.
```bash
python3 linkKEGG2GO.py 
```

### orthoPathways.py

Processes the Interproscan output for KEGG pathway information. Gets all relevant pathways from KEGG and creates for this orthogroup a TSV with statistics.
```bash
python3 orthoPathways.py orthoGroups.tsv Interproscan.xml *.fasta
```

### pathways2db.py

Adds KEGG pathway information based on the Interproscan output to a Neo4j database. Calculates statistics on each of the groups.
```bash
python3 interproscan.xml *.faa
```

### prepareTbl2asn.py

Annotates a species for tbl2asn use prior to submission.
```bash
python3 prepareTbl2asn.py keggIDs.csv output/goIDs.csv interproscan.tsv species.faa
```

