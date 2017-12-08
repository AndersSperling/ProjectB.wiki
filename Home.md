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
![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-2.png)
![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-3.png)
![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-31.png)
![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-32.png)
![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-33.png)

## Text Analysis
For the data we’ve set ourselves a few goals: 
1. Use the nltk library to create a lexical dispersion plot over the great house names, in order to determine which of the houses is mentioned the most throughout each season.
2. Analyze transcripts from each of the seasons of the shows, in order to determine the sentiment in each of these
3. For each of the 9 great houses, analyze the sentiment by using the nltk library to find similar words, and determine which of the houses is held in the highest regard
4. Use the top ten characters from the prior network analysis, analyze these using the nltk library to find similar words, and run the sentiment analysis on these words, to determine which of the characters is the most liked.

Season 1:

![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-4.png)
![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-5.png)

Season 2:

![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-6.png)
![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-7.png)

Season 3:

![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-8.png)
![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-9.png)

Season 4:

![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-10.png)
![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-11.png)

Season 5:

![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-12.png)
![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-13.png)

Season 6:

![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-14.png)
![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-15.png)

Season 7:

![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-16.png)
![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-17.png)

Further analysis and explanation of the dispersion plots and their complementing sentiment graphs can be found in the natural language analysis part of the notebook.

## Download DataSet
The code and data is available for cloning [here](https://github.com/AndersSperling/ProjectB).

The github data files contains GIT LFS references, to get the actual resources, run a 'git lfs pull' on the cloned repository to convert the the original files. More info about GIT-LFS [https://git-lfs.github.com/](https://git-lfs.github.com/)

## Explainer Notebook
The explainer notebook is available [here](https://github.com/AndersSperling/ProjectB/blob/master/asoiaf.ipynb).