## Project A - Explaining Video
[YOUTUBE](https://www.youtube.com/watch?v=ypzEA1nOmO4&feature=youtu.be)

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

For this analysis, we want to do the following
1. Construct a graph over the character relations using networkX and webdata (construct the plot)
2. Perform centrality analysis using multiple methods and finding the character(s) with the highest centrality.
3. Evaluate the Great Houses of Westeros as communities in the full graph and on a subgraph containing the only the characters found in the great houses.

The network consisting of all characters in the books.:

![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown.png)

The network consisting of the 'core' from previous picture. All the central characters:

![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-2.png)

The same network as previous picture. This is showing all the different communities, with a different colour:

![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-3.png)

The centrality table, showing closeness, navigation, eigenvector, googles pagerank, betweenes centrality and degree:

![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-31.png)

The confusion matrix of the network from the second picture.:

![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-32.png)

The confusion matrix of a sub-network consisting only of nodes, which is related (family) to a Great House:

![](https://github.com/AndersSperling/ProjectB/blob/master/graphs/Unknown-33.png)


The first network shows every character in the network. It is noted that most of the characters are connected in the middle of the graph. Since most of the outer persons are just a single node, or 2 with a single edge, they
are removed for the community analysis. Otherwise they would each be a different community and it would pollute the analysis. The second graph shows all the nodes that were connected in the middle, and are also those, used for community analysis. The third network, shows all the different communities in the network, with each community having a different colour.
The tables shows the centrality and the different communities. Important to note here is that Jon Snow is only the 9th most important person according to centrality. And Jaime is the main character of the book.
For the communities it should be noted that Starks and Lannisters are more divided between communities than other families. The reason for that could be that they interact with more different families than for example Martells who interact mostly within their own family.

A more in-depth description of the analysis is found in the notebook. (link further down)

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