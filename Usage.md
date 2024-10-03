Contents
1. Creating GRAViTy-V2 compatible input files
    1. Scrape latest VMR
1. Example workflows
    1. Premade workflows (new classification)
    1. End-to-end pipeline (new classification)
    1. Append new viruses to existing classification pipeline (update classification)
1. Input parameter descriptions

xxxxxxxx Mention general usage of GUI - preserve formatting

## Creating GRAViTy-V2 compatible input files
To run GRAViTy-V2, users need to provide a **vmr-like .csv document with details of viruses to be analysed**. Optionally, users can also provide **input sequences in GenBank format** for cases where sequences are not able to be scraped automatically from GenBank.

GRAViTy-V2 jobs are run on **reference sequences** (downloaded from GenBank), **user-provided sequences** or a **combination** of these.

GRAViTy-V2 is packaged with several utility functions to help you **generate VMR-like documents**, **scrape the latest VMR from the ICTV**, **convert multi-FASTA files to GenBank** format and **combine reference and user-provided sequence files**.

<img src="https://raw.githubusercontent.com/wiki/Mayne941/gravity2/figs/input_flowchart.png" alt="drawing" width="1000" />
**GRAViTy-V2 Input Data & Utility Functions**
Dashed line boxes are optional
A: Scrape VMR
B: Filter VMR
C: Convert FASTA to GenBank
D: Concatenate user sequences to VMR

### Scraping latest VMR
The ICTV's virus metadata resource (VMR) is a tabular file containing details of all of the currently classified taxa, which is used by GRAViTy-V2 as a template for metadata and downloading reference sequences. We provide this utility to download the latest VMR and structure it ready to be filtered for use in your experiments.

Instructions (GUI):
1. Start and open GRAViTy-V2's API
1. Find the ```scrape_vmr``` endpoint. Expand the dialogue box.
1. Click "try it now". If required, change the output file name (what you want your VMR to be called) and save directory.
1. Click "execute"

Instructions (CLI):
To follow
xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

### Filter VMR
Two filter functions exists to take your newly-downloaded VMR and refine it to a smaller list of viruses to use as reference sequences in your classification.

xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

### Convert FASTA 
Used to convert user-provided sequences in FASTA format to GenBank format. N.b. this also generates a VMR-like document!

xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

### Concatenate user sequences to VMR
Use to join your (a) vmr documents and (b) GenBank files, when you have both reference and user-provided sequences. N.b. this is not required if you have only reference sequences or only user-provided sequences.

xxxxxxxxx red labelling for unclassified?? 

## Types of workflow
There are two types of analysis that GRAViTy-V2 can perform:
1. Creating a new taxonomic classification
1. Appending new virus genomes to an existing classification from (1)

For (1), users may opt for either a **premade workflow**, in which we've created several easy-to-use pipeline entrypoints, or an **new classification pipeline** over which users may have full control. For (2), we don't offer premade workflows, so users must make define a custom end-to-end job using the **update classsification pipeline**.

### Premade workflows (new classification)
xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Premade pipelines are adapted for common use cases --- datasets comprising similar viruses, divergent viruses and viruses with long, single ORFs --- and require only minimal user input to run. This guide specifically examines using the `similar_viruses` pipeline, but the other two premade pipelines function in exactly the same manner.

1. Open the GRAViTy-V2 GUI. Expand the `similar_viruses` box, then hit the "try it now" button to make the dialogue box editable.
1. Input the following three fields, which are described below. N.b. you must preserve the formatting of the dialogue! This means that double quote marks, colons, commas, brackets etc. must not be deleted or moved. If you want to run this on your own data, edit the field in double quote marks AFTER the colon.
* GenomeDescTableFile: This is your VMR-like document, which must be in CSV format and contain at least the columns: [Realm,Order,Family,Genus,Species,Exemplar or additional isolate,Virus name(s),Virus name abbreviation(s),Virus isolate designation,Virus GENBANK accession,Virus REFSEQ accession,Genome coverage,Genome composition,Host source,Baltimore Group,Genetic code table]. Refer to the ICTV VMR (https://ictv.global/vmr) and example file referenced below for format.
* ExpDir: This is the directory to save your experiment output. If it doesn't already exist, GRAViTy-V2 will create it.
* GenomeSeqFile: This is the location of your GenBank file, containing all of the sequence data for the viruses you are analysing. If it doesn't already exist, GRAViTy-V2 will attempt to download all of the sequence data according to accesion numbers in your VMR-like document (GenomeDescTableFile), then save it to this file name.
```
{
  "GenomeDescTableFile": "./data/eval/example_vmr.csv",
  "ExpDir": "./output/quick_start_example",
  "GenomeSeqFile": "./output/quick_start_example.gb"
}
```
1. Observe the output in the terminal and check for errors. When the analysis has finished, examine the output in your ./output/quick_start_example directory.
xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx


### End-to-end pipeline (new classification)

### Append new viruses to existing classification pipeline (update classification)


## Input parameter descriptions
* GenomeDescTableFile: Path to VMR-like document (CSV)
* ExpDir: Directory to save output data. If doesn't exist, GRAViTy-V2 will create.
* GenomeSeqFile: Path to GenBank file containing sequence data. If doesn't exist, GRAViTy-V2 will attempt to download from NCBI Entrez, using virus accession IDs from input VMR (GenomeDescTableFile)
* TaxoGrouping_Header: Column title in VMR to draw taxon boundaries around in output. Choose from "Family", "Genus" "Taxonomic grouping", where latter is a custom column that users can create in the input CSV document.
* genbank_email: Provide an email address for use in the NCBI Entrez sequence download system.
* ProteinLength_Cutoff: Miminum length (in AA) for a protein sequence to be used in GRAViTy-V2 analysis. Recommended range: 70-100.
* Mash_p_val_cutoff: p value above which Mash hit will be ignored (as part of initial ORF clustering, during PPHMMDb construction). Recommended to not change.
* Mash_sim_score_cutoff: similarity score below which Mash hit will be ignored (as part of initial ORF clustering, during PPHMMDb construction). Recommended range 0.7-0.95.
* ProtClustering_MCLInflation: mcl algorithm inflation score (as part of initial ORF clustering, during PPHMMDb construction). Recommended range 2.0-4.0.
* N_AlignmentMerging: Number of iterations for alignment merging rounds (as part of initial ORF clustering, during PPHMMDb construction). Warning: this can dramatically increase run times and has only a few, highly specific applications. Recommended to not change.
* PPHMMClustering_MCLInflation_ForAlnMerging: mcl algorithm inflation score (as part of alignment merging). Argument is ignored if N_AlignmentMerging == 0. Recommended to not change.
* HHsuite_evalue_Cutoff: [IF SORTING PPHMMS]
* HHsuite_pvalue_Cutoff:
* HHsuite_QueryCoverage_Cutoff:
* HHsuite_SubjectCoverage_Cutoff:
* HMMER_C_EValue_Cutoff: Hmmer E value above which to ignore hits (as part of PPHMM signature generator). Recommended to not change.
* HMMER_HitScore_Cutoff: Hmmer hitscore below which to ignore hits (as part of PPHMM signature generator). Recommended range 0-40 (use will be contextual; 25 is a good starting point, although 0 is default).
* p: Scale factor for similarity matrix. Recommended to not change.
* Dendrogram_LinkageMethod: Select from ["single", "complete", "average", "weighted", "centroid", "median", "ward"]
* N_Bootstrap: If > 0, calculate bootstrap support for dendrograms with n iterations (recommended 10 or 0).
* Bootstrap_method: Method for calculating bootstrap support. Select from ["sumtrees", "booster"]
* VirusGrouping: Perform virus grouping (as part of virus classification). Recommended true.
* SimilarityMeasurementScheme: Scheme for constructing similarity matrix. Choose from: ["P", "G", "L", "PG", "PL", "R", "RG", "PR"], based on whether PPHMM signatures (P), GOM signatures (G), distance correlation (L), PPHMM ratios (R) or combinations of these are used. Recommended "PG".
* Heatmap_DendrogramSupport_Cutoff: Threshold for bootstrap support to be shown on GRAViTY-V2 heatmap dendrograms.
* PphmmNeighbourhoodWeight: Apply weighting to profile scores when all genomes being analysed are highly similar (as part of similarity matrix construction). Recommended to not change.
* PphmmSigScoreThreshold: Disregard protein profiles where signature scores are below (as part of similarity matrix construction). Recommended to not change.
* UseBlast: If true, use BLASTp instead of Mash (as part of initial ORF clustering, during PPHMMDb construction). Recommended when comparing datasets comprising mostly very similar viruses (e.g. all within a single family).
* NThreads: Number of threads for multiprocessing. Choose from either an integer or "auto". Recommended to not change, unless users experience out of memory errors or are working on HPCs.
* ClustAlnScheme: Determines which algorithm is used to do protein alignments (as part of initial ORF clustering, during PPHMMDb construction). Choose from ["local", "global", "auto"], to correspond to Mafft L-INS-i, G-INS-i and auto algorithms, respectively. Recommended to "auto" if unsure, as this is the fastest option.
* RemoveSingletonPPHMMs: If true, disregard scores from PPHMMs shared by only *n* genomes (see N_VirusesOfTheClassToIgnore). Recommended to not change.
* N_VirusesOfTheClassToIgnore: If true and RemoveSingletonPPHMMs true, number of genomes above which must possess a PPHMM for it to be included in the analysis. Recommended to not change.
* PPHMMSorting: If true, sort PPHMMs (as part of PPHMMDb construction). This can dramatically increase run times and will rarely increase performance. Recommended false.
* N_Sampling: Number of mutual information scores sample size. Recommended to not change.
* SamplingStrategy: If N_Sampling > 0, strategy for calculating mutual information.
* SampleSizePerGroup: If N_Sampling > 0, sample size for each group.
* MutualInformationScoring: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx