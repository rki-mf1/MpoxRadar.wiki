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

* C. Choose which genes you want included. Here all are selected per default. In our example, we are interested only in relevant genes for the APOBEC3A gene, namely "MPXV-UK_P2-076", ”MPXV-UK_P2-182”, ”MPXV-UK_P2-157”, and "MPXV-UK_P2-133". (This is the subset used in the paper, there are definitely more relevant genes one could filter for.)
This can be done by unselecting all genes (click on the blue button next to "Select All"). Then you can press on the text field and type "MPXV-UK_P2-076" and click on the gene, and continue searching for the other genes.

![Untitled Diagram drawio(1)](https://user-images.githubusercontent.com/11502220/230468379-924ad1d0-f299-4801-8067-3fe397960fd3.png)

* D. Choose the sequencing technologies you want the samples from. In our example, we selected all as per default.

* E. Choose the countries you want the samples originating from. In our example, we selected all as per default.

* F. Choose amino acid mutations you want included in the output plots. Keep in mind that the resulting table includes all amino acid mutations in samples which have any of the mutations in them.
 In our example, for "MPXV-UK_P2-076" we selected "D88K", "S30F"; for ”MPXV-UK_P2-182” we selected "D1604K", "D209K", "M1741K", "P722F", "S532F"; for ”MPXV-UK_P2-157” we selected "H221F", "V65G", "S195F"; and for "MPXV-UK_P2-133" we selected "N98K", "S307F", "Q69P".

![Untitled Diagram drawio(2)](https://user-images.githubusercontent.com/11502220/230471160-b5d4c608-d5f9-4288-aa9b-6e8846f01616.png)

* G. Choose number of days plotted on the global map at one time. The start/ end time can be changed interactively underneath the plot in the results. This number here is to give in the number of days aggregated in one frame of the plot. We chose 300 days in our example.

* H. Choose visualisation method with two options available: "Frequencies" showing how frequent a certain mutation is with different colours on the world map, and "Increase/decrease" showing the trend or slope of the changing trend of frequency of the mutations appearing in the countries for this period of time. In our example, we chose "Frequencies".

-------

### 3. Loading results

* Note: The filters take effect as soon as you press them. There is no need for a submission of the request in any form.
The loading screen indicates that the query is currently processing and loading. 

### 4. Map Output
![Untitled Diagram drawio(4)](https://user-images.githubusercontent.com/11502220/230475730-53c6f836-46c2-4e59-a3b5-5e182e9600b8.png)

*  A. The legend is shown on the right side of the map. Furthermore, if you hover over the map or legend section, a list of options appear. These allow the users to download the plot in PNG format, or pan on the map, or select a box or lasso shape area, or zoom in or out of the map and also to reset all these settings back to normal state.

![image](https://user-images.githubusercontent.com/11502220/230474245-1b03c782-d044-45f7-b173-0b9496472b48.png)

*  B. By moving this slider, the accumulative time section changes. The size of the accumulative time stays the same (this is controlled by the input given in the filter section, named "Interval"). In our example, we moved this to November 2022.

*  C. As mentioned in the note at the bottom of the plot, users can click on the country they are interested in investigating further. In our example, we clicked on the united Kingdom. 

### 5. Plots Output

![image](https://user-images.githubusercontent.com/11502220/230476151-07d52c54-2f9b-4788-9cae-b51bfda4103d.png)

* First plot shows the number of sequences with these selected mutations. The colours represent the different genes and are also shown on the x-axis legend.
* Last plot shows the mutation development trend over time. Here the lines and dots are again colour-coded with the genes. Each mutation selected from that gene has a different shape notation.

### 6. Table Output

![Untitled Diagram drawio(5)](https://user-images.githubusercontent.com/11502220/230477255-2bda40d8-2192-44a4-8b6f-cb9074b23261.png)

* A. Users can export the whole table as a CSV file by pressing this button.
* B. To simplify looking through all the results, each page shows 5 rows of the table and the users can click through all the pages at the bottom.




