# Overview of the Compare Tool 👓 

To enable users to simply explore the differences between two subsets of our data on our servers, we have created an "Compare" tool ✨ 

This tool consists of two filter panels with many options for users to click through and choose which differences they want to see. The results are shown in an overview table (counts) as well as three separate tables for the subsets unique to each search category and the subset in common between the two chosen sets. All tables are easily downloadable.

# Getting started

To showcase how to use the compare tool on an example, we are showing the steps on how to filter and use the compare tool for the example written in our paper manuscript (https://doi.org/10.1101/2023.02.03.526935).

### 1. Select the Compare tool 

|<kbd><img  src="https://user-images.githubusercontent.com/11502220/224307025-462659a4-12e9-4cca-b4ff-c2a98d29fe13.png" width="820" height="300"></kbd>|
|-|

### 2. Filter panel

![image](https://user-images.githubusercontent.com/11502220/224309530-ea00c1a1-5227-433a-8b5e-a8dd26066945.png)

* A. Choose if you want to include only "complete genomes" in the next steps or both "complete and partial genomes" (term definitions: https://www.ncbi.nlm.nih.gov/assembly/help/). In our example, we chose both complete and partial genomes.
![image](https://user-images.githubusercontent.com/11502220/224292719-04cbe99c-2134-4ea8-a788-4406e51a713a.png)

* B. Choose based on which reference genome you want to explore variants. In our example, we chose the reference genome: "MT903344.1".

|<kbd><img src="https://user-images.githubusercontent.com/11502220/224292813-99843c91-9bd5-484f-8acf-e97648c7cb1f.png" width="200" height="200"></kbd>|
|-|

* C. Choose which genes you want included. Here all are selected per default. In our example, we are interested only in relevant genes for the APOBEC3A gene, namely "MPXV-UK_P2-076", ”MPXV-UK_P2-182”, ”MPXV-UK_P2-157”. (This is the subset used in the paper, there are definitely more relevant genes one could filter for.)
This can be done by unselecting all genes (click on the blue button next to "Select All"). Then you can press on the text field and type "MPXV-UK_P2-076" and click on the gene, and continue searching for the other genes.

![image](https://user-images.githubusercontent.com/11502220/224154136-4b111a29-c390-408c-9eeb-8867a2aea5cb.png)

* D. Choose which genes you want included. Here all are selected per default. If you want only one gene to look at, for example, the Gene "OPG210" with importance in the immune response (as mentioned in this paper: https://pubmed.ncbi.nlm.nih.gov/35906185/), we can unselect all genes, by clicking on the blue button next to "Select All". Then you can press on the text field and type "OPG210" and click on the gene.

|<kbd><img src="https://user-images.githubusercontent.com/11502220/224153553-aa7cf661-40e7-4d96-9ced-5fe01711b56d.png" width="300" height="200"></kbd>|
|-|

**Note: The filters take effect as soon as you press them. There is no need for a submission of the request in any form.
-------

**Note: User can find more example queries with tooltips at "example command tab".**

|<kbd><img  src="https://user-images.githubusercontent.com/8342780/223692418-bf9f31e5-a38a-4b90-88c2-35a003a35ec1.png" width="700" height="300"></kbd>|
|-|

### 3. Once after clicking

The loading screen indicates that the query is currently processing and loading. 

|<kbd><img src="https://user-images.githubusercontent.com/8342780/223695807-1971e8b3-3064-4a97-a722-8abd64d9441e.png" width="500" height="200"></kbd>|
|-|

### 4. Table Output

|<kbd><img src="https://user-images.githubusercontent.com/8342780/223696193-a9959403-45d3-4eb7-8341-39cd2e86e60d.png" width="800" height="500"></kbd>|
|-|

**Note:** User can click export button to download the result.

### 5. Map Output

|<kbd><img src="https://user-images.githubusercontent.com/8342780/223696280-75ee03db-6543-4962-b35a-e211d0dddbc8.png" width="800" height="500"></kbd>|
|-|

* Map will be updated when the table result gets an update.
* Map legends display mutations in accordance with their sizes.
* For more flexibility in map rendering, some mutations with frequencies less than a certain number are filtered out (please download the full result from the table for downstream analysis).

