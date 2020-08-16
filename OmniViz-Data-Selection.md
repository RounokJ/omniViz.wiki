# Data Selection for Stock Data
<img src="https://github.com/RounokJ/omniViz/blob/master/wiki_images/omniViz_searchlist.png" width="500">

After data intake OmniViz uses its own Searchlist class to offer selection options to the user. These options are organized to make it fast and simple for users. The Searchlist section can be considered a chain where each chainlink allows selections from each data element. In the case of stock data, this would be the dates of interest and then each ticker of interest. Inside any chainlink there are selection options for every column in the dataset. The list of columns can be searched through using the search boxes below.

However, stock data does not show the full power of the Searchlist class because it is very unlikely that one would want to compare unalike stock prices. Generally one will select Adjusted Close prices across the board. A more complex example is shown below.

# Texas Instruments modViz Software
<img src="https://github.com/RounokJ/omniViz/blob/master/wiki_images/omniViz_TI_version.png" width="500">

Texas Instruments uses a version of omniViz called modViz. This software is used internally at TI to plot and analyze mosfet data. Intake parses their own database structure. 

The Searchlist class truly shines here, where each chainlink actually informs the creation of the subsequent link. Making a selection at the start of the chain causes OmniViz to then populate the next link with the appropriate data selection options. It will remove any data that doesnt exist given the prior selection. This makes it easier on the user to move through the data.