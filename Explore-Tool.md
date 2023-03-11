# Overview of the Explore Tool 👓 

To enable users to simply explore the data available on our servers, we have created an "Explore" tool ✨ 

This tool consists of a filter panel with many options for a user to click through if they want to. The results are shown in a few visualisations in the output section, followed by downloadable table including the properties of the filtered samples.

# Getting started

To showcase how to use the explore tool on an example, we are showing the steps on how to filter and use the explore tool for the example written in our paper manuscript (https://doi.org/10.1101/2023.02.03.526935).

### 1. Select the Explore tool 

This is chosen by default, when you press on the tool page: https://mpoxradar.net/Tool

|<kbd><img  src="https://user-images.githubusercontent.com/11502220/224144984-bc68c4ff-d561-45e7-a0d4-5ba866eff934.png" width="800" height="300"></kbd>|
|-|

### 2. Filter panel

![image](https://user-images.githubusercontent.com/11502220/224148919-f9c66ab5-802f-4476-90eb-c513beab9c53.png)

* A. Choose if you want to include only "complete genomes" in the next steps or both "complete and partial genomes" (term definitions: https://www.ncbi.nlm.nih.gov/assembly/help/). In our example, we chose both complete and partial genomes.
![image](https://user-images.githubusercontent.com/11502220/224292719-04cbe99c-2134-4ea8-a788-4406e51a713a.png)

* B. Choose based on which reference genome you want to explore variants. In our example, we chose the reference genome: "MT903344.1".

|<kbd><img src="https://user-images.githubusercontent.com/11502220/224292813-99843c91-9bd5-484f-8acf-e97648c7cb1f.png" width="200" height="200"></kbd>|
|-|

* C. Choose which genes you want included. Here all are selected per default. In our example, we are interested only in relevant genes for the APOBEC3A gene, namely "MPXV-UK_P2-076", ”MPXV-UK_P2-182”, ”MPXV-UK_P2-157”. (This is the subset used in the paper, there are definitely more relevant genes one could filter for.)
This can be done by unselecting all genes (click on the blue button next to "Select All"). Then you can press on the text field and type "MPXV-UK_P2-076" and click on the gene, and continue searching for the other genes.

![image](https://user-images.githubusercontent.com/11502220/224154136-4b111a29-c390-408c-9eeb-8867a2aea5cb.png)

* D. Choose the sequencing technologies you want the samples from. In our example, we selected all as per default.

* E. Choose the countries you want the samples originating from. In our example, we selected all as per default.

* F. Choose amino acid mutations you want included in the output plots. Keep in mind that the resulting table includes all amino acid mutations in samples which have any of the mutations in them.
 In our example, we selected "".



-------

### 3. Loading results

* Note: The filters take effect as soon as you press them. There is no need for a submission of the request in any form.
The loading screen indicates that the query is currently processing and loading. 

|<kbd><img src="https://user-images.githubusercontent.com/8342780/223695807-1971e8b3-3064-4a97-a722-8abd64d9441e.png" width="500" height="200"></kbd>|
|-|

### 4. Map Output

|<kbd><img src="https://user-images.githubusercontent.com/8342780/223696280-75ee03db-6543-4962-b35a-e211d0dddbc8.png" width="800" height="500"></kbd>|
|-|

* Map will be updated when the table result gets an update.
* Map legends display mutations in accordance with their sizes.
* For more flexibility in map rendering, some mutations with frequencies less than a certain number are filtered out (please download the full result from the table for downstream analysis).

### 5. Plots Output

|<kbd><img src="https://user-images.githubusercontent.com/8342780/223696280-75ee03db-6543-4962-b35a-e211d0dddbc8.png" width="800" height="500"></kbd>|
|-|

* Map will be updated when the table result gets an update.
* Map legends display mutations in accordance with their sizes.
* For more flexibility in map rendering, some mutations with frequencies less than a certain number are filtered out (please download the full result from the table for downstream analysis).

### 6. Table Output

|<kbd><img src="https://user-images.githubusercontent.com/8342780/223696193-a9959403-45d3-4eb7-8341-39cd2e86e60d.png" width="800" height="500"></kbd>|
|-|

**Note:** User can click export button to download the result.



