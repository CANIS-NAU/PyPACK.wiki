### Running the GUI

1. If you haven't already run the command ```conda activate pypack```
2. Once, completed run the command ```pypack_gui```
3. The GUI will then display similar to the below image:
<b> Picture of the GUI </b>
<img width="768" alt="GUI_Display" src="https://user-images.githubusercontent.com/22155398/77783481-2de81f80-7016-11ea-8b93-2d7bb784054c.png">
4. The steps then for generating your first map is:
   * Select TSV (Tab Separated Files) or CSV (Comma Separated Values)
   * Select the input file using the <b> Browse for Input File </b>
   * Select the output file using the <b> Browse for Output Directory </b>
   * Select the Shapefile you care to parse using the <b> Browse for Shape File </b>
   * Select the column from the CSV/TSV File you wish to parse (this column should contain the data you wish to 
     analyze
   * Select one of the four options in the bottom right corner

## Outputs from the GUI

Generating a Choropleth Map should result in an image and a CSV file with the column 'locs' at the end.
<b> Choropleth Map Output </b>
![choropleth](https://user-images.githubusercontent.com/22155398/77783094-7eab4880-7015-11ea-81f4-6a1124f2a7bb.png)

<b> Picture of the GUI </b>
![](<img width="768" alt="GUI_Display" src="https://user-images.githubusercontent.com/22155398/77783102-81a63900-7015-11ea-89cc-0e21e7ac5006.png">)

Generating a Heatmap should result in a similar image and a CSV file with the column 'locs' at the end.
<img width="358" alt="heatmap" src="https://user-images.githubusercontent.com/22155398/77783105-82d76600-7015-11ea-9145-8639b2d039cc.png">

Generating an Overlay Map should result in a similar image and a CSV file with the columns 'locs' at the end.
![overlay](https://user-images.githubusercontent.com/22155398/77783110-84a12980-7015-11ea-94dc-bc09f39d7fe0.png)
