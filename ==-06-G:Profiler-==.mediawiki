== 06 G:Profiler ==
Estimated duration: 1.5 hours <br/>
Start: 2024/03/05 16:35 <br/>
End: 2024/03/05 

=== Goals ===
* Use G:Profiler to run an enrichment analysis

=== Results ===
Answers to homework questions are as follows:

'''What is the top term returned in each annotation source?'''

* immune system process (GO: 0002376) from GO biological processes annotation source
* Immune system (R-HSA-168256) from reactome
* TYROBP causal network in microglia (WP3945) from WikiPathways

'''How many genes are in each of the above genesets returned?''' 

* 2776 genes in "immune system process"
* 2052 genes in "Immune system"
* 60 genes in "TYROBP causal network in microglia"

'''How many genes from our query are found in the above genesets?'''
* 287 in "immune system process"
* 218 in "Immune system"
* 27 in "TYROBP causal network in microglia"

'''Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?'''



'''Which of the 4 ovarian cancer expression subtypes do you think this list represents?'''

This list likely represents the "none" type. 

'''Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?'''
