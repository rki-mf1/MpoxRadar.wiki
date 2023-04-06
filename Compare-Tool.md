# Overview of the Compare Tool 👓 

To enable users to simply explore the differences between two subsets of our data on our servers, we have created an "Compare" tool ✨ 

This tool consists of two filter panels with many options for users to click through and choose which differences they want to see. The results are shown in an overview table (counts) as well as three separate tables for the subsets unique to each search category and the subset in common between the two chosen sets. All tables are easily downloadable.

# Getting started

To showcase how to use the compare tool on an example, we are showing the steps on how to filter and use the compare tool for the example written in our paper manuscript (https://doi.org/10.1101/2023.02.03.526935).

### 1. Select the Compare tool 

|<kbd><img  src="https://user-images.githubusercontent.com/11502220/224307025-462659a4-12e9-4cca-b4ff-c2a98d29fe13.png" width="820" height="300"></kbd>|
|-|

### 2. Filter panel

![StepByStep](https://user-images.githubusercontent.com/11502220/230479092-3c566e79-570c-4086-a62f-19143d680e5b.png)

* A. Choose if you want to include only "complete genomes" in the next steps or both "complete and partial genomes" (term definitions: https://www.ncbi.nlm.nih.gov/assembly/help/). In our example, we chose both complete and partial genomes.

* B. Choose if you want to compare on genomic or protein level. In our example, we chose "nucleotide" level comparison.

* C. Choose based on which reference genome you want to explore variants. In our example, we chose the reference genome: "ON563414.3".

* D. and E. are the two filter settings users can choose to compare different things from.

* F. Choose which genes you want included. Here all are selected per default.

* G. Choose which sequencing technologies to compare. In our example, we chose all Illumina sequencing technologies on one side and all Oxford Nanopore sequencing technologies on the other side, excluding mixed methods and other undefined methods.

![image](https://user-images.githubusercontent.com/11502220/224512541-4e0ba18c-b215-4963-aff7-f488e59fadae.png)

![image](https://user-images.githubusercontent.com/11502220/224512554-1154ec9c-f2ce-4bbf-9f28-339ec9705f2c.png)

* H. Choose countries to compare.  We selected all in our example.

* I. Choose Date intervals to compare samples from. We left the default setting.

* J. Press the "compare" button to submit the queries.

-------

### 3. Submit request

The loading screen indicates that the query is currently processing and loading. 

### 4. Output Section
![image](https://user-images.githubusercontent.com/11502220/224512596-cd3b4992-75cc-4abd-8aef-6113e1d88370.png)

**Note:** User can click export button to download the result.

### 5. Mutation lists
The amino acid mutations unique to the each selection as well as the mutations in common are listed here. Users can further filter these here as well.

### 6. Overview table
An overview table of counts unique to the each selection as well as the mutations in common is shown here to provide the user with a quick overview of the results without the need to download the three tables.

### 7. Result tables
The three data subsets are shown at the bottom and are available for download.

