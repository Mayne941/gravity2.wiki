# Troubleshooting
The following information is designed to help troubleshoot common issues.
1. *GRAViTyV2 can't find a VMR file*. Download an up-to-date VMR via the scrape_vmr endpoint, or construct your own and point to it with the API call parameter "GenomeDescTableFile".
1. *Can't access GRAViTyV2 API in browser*. Ensure program is running in shell/Docker container. Ensure address (localhost/IP of Docker container) and port are correct; if deployed on a server, network or cloud resource, contact your administrator as complex infrastructure such as network loops and proxies are likely to be in place.
1. *GRAViTyV2 is taking a very long time to compute and/or crashes with memory overflow errors*. The software is extremely resource-intensive and incorrect usage will lead to intractable compute jobs. Best practice for optimising GRAViTy-V2 is included in [Usage](https://github.com/Mayne941/gravity2/wiki/Usage) and [Advanced Usage](https://github.com/Mayne941/gravity2/wiki/Advanced-usage).
1. *How do I find out what all of the parameters for the API functions mean?* See [Usage](https://github.com/Mayne941/gravity2/wiki/Usage) and our article in Nucleic Acids Research: Genomics and Bioinformatics.
1. *Labels in my output heatmap/dendrogram don't seem to correspond with my input VMR labels* Ensure that there are no commas in your free text fields in the input VMR: GRAViTyV2 works by reading in comma-delimited (CSV) files, which struggle when commas are present in strings. The simplest, non-programmatic way of doing this is to do find-replace all commas with semicolons, via Excel or similar spreadsheet software.

Can't find an answer to your issue? Try emailing us or opening an issue :)

