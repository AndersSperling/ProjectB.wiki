# Projekt B
## Explaining Video


## Dataset
### Network
For the construction of the network we used the 'A Wiki of Ice and Fire'.

URL: [http://awoiaf.westeros.org/](http://awoiaf.westeros.org/)

This wiki reflects the book series of the TV-show 'Game of Thrones'.

In particular, we've collected a set of characters, and for each character, we collected a set of neighbours. Also, we collected sets of characters for the great houses of Westeros - 'Martell', 'Stark', 'Frey', 'Lannister', 'Tyrell', 'Targaryen', 'Baratheon', 'Greyjoy' and 'Bolton'.

We have visited a total of 2046 character-pages multiple times, extracting the data using the wiki-api applied to the Westeros, cutting it using regEx, and saved a small sum of 130 KB.

### Text
For extracting the the transcripts for all episodes of the TV-show, we've collected a compilation of different open-source transcripts from 'opensubtitles.org'.

URL: [https://www.opensubtitles.org/](https://www.opensubtitles.org/)

The data for the text analysis sums up to 3.24 MB of data. 

## Network Analysis
![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown.png)

## Text Analysis
We did this with the text.

## Download DataSet
The code and data is available for cloning [here](https://github.com/AndersSperling/ProjectB).

The github data files contains GIT LFS references, to get the actual resources, run a 'git lfs pull' on the cloned repository to convert the the original files.

## Explainer Notebook
The explainer notebook is available [here](https://github.com/AndersSperling/ProjectB/blob/master/asoiaf.ipynb).

