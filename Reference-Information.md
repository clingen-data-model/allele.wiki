Below are a list of some external resources that may be incorporated into the model specifications.

1. GA4GH paper on [Mapping to a Reference Genome Structure](http://arxiv.org/pdf/1404.5010v1.pdf)
2. [Decision Tree for ACMG Guidelines](https://ncbiconfluence.ncbi.nlm.nih.gov/download/attachments/9341912/ACMGDecisionTree5.pptx?version=1&modificationDate=1422564657240&api=v2) by Tam Sneddon and Curation WG 
3. [Decision Tree Rule Definition Table](https://ncbiconfluence.ncbi.nlm.nih.gov/display/CLIN/Proposed+Variant+Curation+Data+Fields)
4. [CURIEs](https://github.com/monarch-initiative/dipper/blob/afd2d11bd6356f37333c5514c8d38071e02f1e58/dipper/curie_map.yaml) Compact URIs for industry related resources defined by the monarch intiative

    > Subset of CURIEs that potentially pertain to the current modeling work:
    >* 'HP': 'http://purl.obolibrary.org/obo/HP_'_'
    >* 'RO': 'http://purl.obolibrary.org/obo/RO_'
    >* 'GENO': 'http://purl.obolibrary.org/obo/GENO_'
    > * 'OMIM' : 'http://purl.obolibrary.org/obo/OMIM_'
    > * 'ORPHANET' : 'http://purl.obolibrary.org/obo/ORPHANET_'
    > * 'SO' : 'http://purl.obolibrary.org/obo/SO_'
    > * 'OMIM' : 'http://purl.obolibrary.org/obo/OMIM_'
    > * 'DOID': 'http://purl.obolibrary.org/obo/DOID_'
    > * 'PMID': 'http://www.ncbi.nlm.nih.gov/pubmed/'
    > * 'HPO' : 'http://human-phenotype-ontology.org/'  #to be used for persons, though they don't resolve with this
    > * 'dbSNP' : 'http://identifiers.org/dbSNP:'  #FIXME
    > * 'NCBIGene' : 'http://www.ncbi.nlm.nih.gov/gene/'
    > * 'HGNC' : 'http://www.genenames.org/cgi-bin/gene_symbol_report?hgnc_id=HGNC:'
    > * 'HPRD' : 'http://www.hprd.org/protein/'
    > * 'ENSEMBL' : 'http://identifiers.org/ENSEMBL:'
    > * 'RefSeq' : 'http://www.ncbi.nlm.nih.gov/refseq/?term='
    > * 'UniProtKB' : 'http://identifiers.org/UniProt:'
    > * 'SwissProt' : 'http://identifiers.org/SwissProt:'

5. [ClinGen Individual Level Database (ILDB) Github site](https://github.com/snehitp/ClinGen-ILDB)