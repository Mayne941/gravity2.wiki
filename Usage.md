# GRAViTy-V2 Pipelines
GRAViTy-V2 pipelines offer total control over a user's workflow. Entrypoints may be found in the GUI under the "Custom pipelines" header. Users can run the full pipeline (`pipeline_i_full`), or from individual stages in the pipeline.

Descriptions for each parameter may be found below. Argument typing (i.e. expected input formats) for each may be found at the bottom of the GUI page, in the `schemas` section.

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
* Bootstrap: If true, calculate bootstrap support for dendrogram.
* N_Bootstrap: If Bootstrap is true, number of iterations to calculate.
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