# Quick-start: GUI
This guide section covers use of the three GRAViTy-V2 premade pipelines, using the graphical user interface (GUI). These pipelines are adapted for common use cases --- datasets comprising similar viruses, divergent viruses and viruses with long, single ORFs --- and require a minimum of user input to run. This guide specifically examines using the `similar_viruses` pipeline, but the other two premade pipelines function in exactly the same manner.

1. Navigate to your GRAViTy-V2 directory with ```$ cd```
1. Start the GRAViTy-V2 server with ```$ gravity``` (or, if not using a Bash shell/not followed the final step of installation instructions, activate your Conda environment with ```$ conda activate gravity``` then start the server with ```$ uvicorn app.api:app --reload --port 8000```)
1. Visit the graphical user interface in your browser at ```http://127.0.0.1:8000/docs```
1. Trigger an example run using the dataset included in the repository. Expand the `similar_viruses` box, then hit the "try it now" button to make the dialogue box editable.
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

## Quick-start: CLI
CLI readme to follow shortly!