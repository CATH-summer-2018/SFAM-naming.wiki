# This page is dedicated to the best approach to naming various superfamilies

## How to name superfamilies - step by step guide

1.	sort by %shared proteins or % shared residues
* %shared proteins, %shared residues >=70-80% -> good mapping

2.	check UniProt keyword pairs and get an idea on what keywords to look for in the papers

* what keyword pairs are most abundant? – get an idea on what the superfamily contains

3.	check SwissProt entries

* may be difficult when there are many uncharacterised proteins
* difficult when there are several proteins that seem to be very different from each other and it's hard to establish a common name that will include the structure or the function of all of them, since the citing literature does not specify that for all the proteins, only for a few

* check UniProt pages of proteins (especially when the members of the superfamily have various names and seem different)

4.	check species tab

* in case they are only relevant in e.g. invertebrates then it is worth mentioning in the description that the domain is significantly represented in e.g. arachnids, plants, bacteria, viruses etc

5.	check GO terms and enzymes tabs to get an idea of what functions the proteins have overall and then keep that in mind when reading the papers

* also check FunFam when available

6. check Pfam and InterPro for suggested names and descriptions (the descriptions will be discussed in the next section)

7. check PDBs and access the papers that describe a certain protein/domain/motif etc

* find the figures and confirm the where the representative domain is, what it does, what name it has (if suggested by the authors of the paper)
* read the research papers available about one protein (or more) and find what it does, where the domain of interest is located, what function it has; 
* also check PDB IDs links
* if there are less than 10-15 PDBs for a superfamily it is worth checking all the papers to confirm that the suggested superfamily name is good

8. in difficult situations:

* search PDBe, InterPro, Pfam, or just google the structure or name or code
* ask for help, write down the issues etc

## How to write a good description

* generally, the description should include what protein(s)/domain(s)/region(s)/motif(s) etc the superfamily describes, their function(s), key roles and structural characteristics or, where it is the case, briefly include some distinctive features of the superfamily that make it different from other superfamilies. The descriptions vary according to the amount of information available from the scientific literature and other annotation sources, such as InterPro or Pfam.
* the description should include: 
* * a short introduction about the superfamily - mentioning what the superfamily includes, mention the organisms where the domain was characterised or where it is often found, describe what the entry represents. Often background information about the superfamily function or importance was added.
* * description of what the superfamily entry represents, what conformation, topology or fold it has and where it is located - for instance: C-terminal/N-terminal, functional domain, helical bundle or beta-sheet domain, subunit of a protein, monomer/homodimer, full-length protein etc.
* * description of the domain function (if known)
* * all descriptions have references, usually at the end of the description - PMID or doi where cited directly or modified from research papers, Pfam ID and InterPro ID when descriptions are based on their annotations.

**Example 1**: "The CRISPR-Cas system is a prokaryotic defense mechanism against foreign genetic elements. There are two essential components of this defense system, the Cas proteins and the CRISPR RNA. The defense reaction is divided into three stages. In the adaptation stage, the invader DNA is cleaved and a piece of it is selected to be integrated as a new spacer into the CRISPR locus, where it is stored as an identity tag for future attacks by this invader. During the second stage, the expression stage, the CRISPR RNA (pre-crRNA) is transcribed and subsequently processed into the mature crRNAs. In the third stage, the interference stage, Cas proteins, together with crRNAs, identify and degrade the invader (PubMed: 17379808, PubMed: 16545108, PubMed: 21699496). Structural domains comprising this superfamily share the structure of the Cse2 family of CRISPR-associated proteins, found in the CRISPR/Cas subtype E. coli regions of many bacteria (most of which are mesophiles), but not in Archaea (PubMed: 16292354)." _[superfamily 1.10.520.40, edited by Fatima; suggested name: CRISPR-associated protein Cse2]_

**Example 2**: "The filoviridae are a group of viruses that cause haemorrhagic fevers with a high mortality rate. The family currently contains three viruses: Ebola virus sp., Lake Victoria marburgvirus and Reston ebolavirus, named after their corresponding outbreak regions. This entry includes the Ebola VP35 protein, which acts as a component of the viral RNA polymerase complex, a viral assembly factor, and an inhibitor of host interferon (IFN) production. This superfamily represents the C-terminal beta-sheet subdomain of the inhibitory domain located at the C-terminus of VP35. VP35 contains an N-terminal coiled-coil domain required for its oligomerisation and a C-terminal dsRNA-binding region (inhibitory domain, IID). The C-terminus mediates the dsRNA binding activity, which is critical for viral suppression of innate immunity and for virulence [PMID: 19122151]. The VP35 IID structure is organised into 2 subdomains: an N-terminal alpha-helical subdomain and a C-terminal beta-sheet subdomain. The beta-sheet subdomain (residues 294-340) is composed of a 4-stranded mixed beta-sheet and a short helical segment [PMID: 19122151]. [Pfam PF02097, InterPro IPR002953]" _[superfamily 2.10.10.70, edited by Andra; suggested name: Filoviridae VP35, C-terminal inhibitory domain, beta-sheet subdomain]_

### Uncharacterised protein superfamilies
* score with little confidence since there is little information available so any annotations or descriptions are poor.
* mention DUF domain ID from Pfam
* include Pfam and InterPro ID