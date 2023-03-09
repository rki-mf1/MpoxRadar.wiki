# Overview of the Explore Tool 👓 

To enable users to simply explore the data available on our servers, we have created an "Explore" tool ✨ 

This tool consists of a filter panel with many options for a user to click through if they want to. The results are shown in a few visualisations in the output section, followed by downloadable table including the properties of the filtered samples.

# Getting started

### 1. Select the Explore tool 

This is chosen by default, when you press on the tool page: https://mpoxradar.net/Tool

|<kbd><img  src="https://user-images.githubusercontent.com/11502220/224144984-bc68c4ff-d561-45e7-a0d4-5ba866eff934.png" width="800" height="300"></kbd>|
|-|

### 2. Filter panel

![image](https://user-images.githubusercontent.com/11502220/224148919-f9c66ab5-802f-4476-90eb-c513beab9c53.png)

* A. Choose if you want to include only "complete genomes" in the next steps or both "complete and partial genomes" (term definitions: https://www.ncbi.nlm.nih.gov/assembly/help/).

* B. Choose based on which reference genome you want to explore variants.

* C. Choose which genes you want included. Here all are selected per default. If you want only one gene to look at, for example, the Gene "OPG210" with importance in the immune response (as mentioned in this paper: https://pubmed.ncbi.nlm.nih.gov/35906185/), we can unselect all genes, by clicking on the blue button next to "Select All". Then you can press on the text field and type "OPG210" and click on the gene.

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

