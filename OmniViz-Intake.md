# Intake GUI

## Running OmniViz Starts Here
<img src="https://github.com/RounokJ/omniViz/blob/master/wiki_images/omniViz_intake_screen.png" width="500">

Top Row > Intake Data Entry Box, Load Button, Load from Config, Reset to starting layout, Log Scale options, Plot button

Second Row > Multiple tabs, each tab is independent from the rest, so multiple datasets can be worked on without needing to reset

## Intake Data for Stocks
Stock Tickers can be called by ticker names separated by commas. OmniViz uses the yfinance library to then pull the data. Additionally previous inputs can be called from save states that are stored in a json config file.

<img src="https://github.com/RounokJ/omniViz/blob/master/wiki_images/omniViz_load_from_config.png" width="700">

## Other Data Intake
WARNING! This functionality is currently offline

Any local csv data can be used simply by browsing to the local file. This can also intake entire directory data structures. This functionality is used in the modViz variant and will be added to the code soon.