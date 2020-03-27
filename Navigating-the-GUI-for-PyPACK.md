## Running the GUI

1. If you haven't already run the command ```conda activate pypack```
2. Once, completed run the command ```pypack_gui```
3. The GUI will then display similar to the below image:

<b> Picture of the GUI </b>
<img width="768" alt="GUI_Display" src="https://user-images.githubusercontent.com/22155398/77783481-2de81f80-7016-11ea-8b93-2d7bb784054c.png">

4. The steps then for generating your first map is:
   + Select TSV (Tab Separated Files) or CSV (Comma Separated Values)
   + Select the input file using the <b> Browse for Input File </b>
   + Select the output file using the <b> Browse for Output Directory </b>
   + Select the Shapefile you care to parse using the <b> Browse for Shape File </b>
   + Select the column from the CSV/TSV File you wish to parse (this column should contain the data you wish to 
     analyze
   + Select one of the four options in the bottom right corner

## Outputs from the GUI

### Choropleth Outputs
Generating a Choropleth Map should result in an image in PNG format and a CSV file with the column 'locs' at the end.

![choropleth](https://user-images.githubusercontent.com/22155398/77783094-7eab4880-7015-11ea-81f4-6a1124f2a7bb.png)

### Heatmap Outputs
Generating a Heatmap should result in a similar image in PNG format and a CSV file with the column 'locs' at the end.

<img width="358" alt="heatmap" src="https://user-images.githubusercontent.com/22155398/77783105-82d76600-7015-11ea-9145-8639b2d039cc.png">

### Overlay Outputs
Generating an Overlay Map should result in a similar image in PNG format and a CSV file with the columns 'locs' at the end.

<img width="555" alt="overlays" src="https://user-images.githubusercontent.com/22155398/77783893-de562380-7016-11ea-82ac-ca67ffb89c8b.png">

### Webscraping Outputs

When selecting a column to scrape the URLs inside that column, running the 'Scrape Websites' will result in a CSV file with the scraped web content called: ```scraped_website_data.csv```, you will also get an output file called: ```scraped_website_data_locs.csv```

You can then run the scrapwed_website_data_locs.csv through the GUI by loading it, and then selecting the column to generate the maps.