# Appendix: P1: Report Outline
## Happy Hour: A Glimpse at the Relationship Between Alcohol Consumption and Happiness Worldwide
### Project: HappyHour
### App Link: [https://glencoco.shinyapps.io/happyhour/](https://glencoco.shinyapps.io/happyhour/)

Team Members:
Lionel Cheng, Austin Wu, Sarah Khan, Xiao Qi (Alan)

Info-201: Technical Foundations of Informatics
The Information School
University of Washington
Autumn 2019

## 1.0 Introduction
**What is the Problem?:** Alcohol can often be seen as the source of depression and other mental illnesses, yet, many rely on its effects to relieve stress and bring themselves joy. As such, our group aims to understand the unique relationship between happiness levels and alcohol consumption by studying the “happiness” data collected throughout various countries as well as the access they have to alcohol.

**Problem Situation:** The primary stakeholders for our project would most likely be current or potential consumers of alcohol as they can utilize our data to make decisions on whether or not frequent/excessive alcohol consumption will help their moods in the long run. A possible secondary stakeholder may be governments deciding how to regulate alcohol sales within their respective countries. A final possible secondary stakeholder may be alcohol companies seeing where their businesses would perform the most effectively.

**Why does it matter?:** Leading back to the problem statement, this matters because our group wishes to find out if alcohol actually is the cause of an improvement in mood. Our research will provide basic evidence for alcohol companies and governments in their decisions on how to regulate alcohol sales for the benefit of the public or even whether or not it would be successful in various countries.

**How will it be addressed?:** Our research will be conducted by analyzing the data found between multiple data sets, a minimum of two as of now. We will be using this data to present our findings and observations in an aesthetically clear and concise manner. One manner of doing so would be using R Studio’s ggplot2 package in order to create the appropriate data visualizations.

**Research Questions:**
1) How does alcohol consumption correlate with happiness levels in different countries?
2) How does GDP affect alcohol consumption in different countries?

**Possible Data Sets:**
1) [Data Set 1- Happiness and Alcohol Consumption ](https://www.kaggle.com/marcospessotto/happiness-and-alcohol-consumption?fbclid=IwAR1m6_iknYXQGdBuRtb7G045el3rqqG3vXUjtRrya1EH_D-WxDiHxU0yBy0): 
This data set explores the relationship between alcohol consumption and happiness level (done on a scale from 1 to 10). It holds 100 observations (different countries) and 9 attributes, detailing geographical information as well as GDP and alcohol consumption data. We accessed this dataset on Kaggle, and the dataset itself was compiled from publicly accessible information. This dataset has rather large granularity, as it only contains information at a country-level scale- individuals, communities and groups are not represented in this way.
2) [Data Set 2- Alcohol Consumption Dataset](https://www.kaggle.com/fivethirtyeight/fivethirtyeight-alcohol-consumption-dataset): This data set supplements the first one as it goes into more depth on the consumption habits of alcohol in various countries. It was created by FiveThirtyEight, a media/news group. This dataset contains information on 100 countries, detailing the gathered number of __ types of drink consumed per capita, per day. Again, since this dataset contains observations made at a very large granularity, different social groups are not represented- as such, it is possible that a minority group may be over representing the data for the rest of the country.

**Info Visualizations:**

Info Visualization 1 (Choropleth Map):
![Choropleth Example](https://gisgeography.com/wp-content/uploads/2016/08/Featured-Choropleth-Map-678x322.png "Choropleth Map Example")
Considering our data set works with various countries around the world, a Choropleth map serve as an appropriate form of visualization. A Choropleth is a map in which different areas hold different levels of patterns or shadings in correspondence to the measured variable, as an example, a country with higher alcohol consumption may be shaded darker than one with less alcohol consumption.  This is a strongly useful visualization format as it gives us an idea of the geographic relationships, if any exist, for consumption patterns and domestic happiness.

Info Visualization 2 (Scatter Plot):

While simple, we felt a scatter plot was the best choice to demonstrate the trends and relationships between alcohol consumption and happiness. By allowing the user to select only a certain region, we are able to specify on a geographic basis what countries to include on a small scale plot. This reduces variance in the observations considered, and we can consider instead more specific nuances that may influence what we see.  For instance, for african countries we can observe that the regression line for happiness and alcohol consumption is very steep- this tells us that, generally speaking, in those communities/countries alcohol is not as heavily relied on for people to feel happy. This would be in stark contradiction with certain other countries, which is why this visualization method is effective.

**Shiny Application Description:**
Our Shiny app is organized in a tab menu, so that the user can easily navigate between the different pages at once.  The main navigational options are to access information on our motivation (essentially the wiki page), two tabs to look at interactive graphs, then resources acknowledgements and conclusions.  To create our data visualizations we used the ggplot2, plotly, and leaflet libraries. We also used rgdal and dplyr to manipulate the data on the helper pages. The code was organized hierarchically, such that all data files (ex. .csv) were in a folder to be accessed, and server, ui, and app files were located in the parent file to that.  All the data used for this project were downloaded from Kaggle and accessed locally, both for convenience to us as well as security in having that information accessible.

**Shiny Application Description:**
This project has some strengths and weaknesses. We felt that the questions we chose to answer and the topic we focused on were very socially significant, and this was what drove th emotivation to carry through the this project. However, we do concede that the data used was not the most useful on a personal level- while the results of this project are very telling of societal trends and clusters, it tells virtually nothing about the individual, and gives no insight into how people of certain socioeconomic statuses or social groups may be particularly affected. If anything, it is possible that a minority group (ex. super wealthy) may be over represented in this data analysis, and disproportionately affect the results and conclusions. In short, we do not know and we are unable to find out. In the future we definitely intend to try this analysis again with more specific granularity and a narrower scope from which to look into.

**APPENDIX 1: Data Dictionary:**



Variable Name | Description | Data Type | Measurement Type
--- | --- | --- | ---
Country | the name of the country that the row represents | categorical/factor | none
Region | approximate geographical locator | categorical/factor | none
Happiness Score | The average "happiness" score of a country, ranked on a 1-10 scale | numeric | ordinal
HDI | Human Development Index by United Nations Development Programme | numeric | continuous
GDP per Capita | GDP for each country in 2016, adjusted for population | numeric | continuous
Beer Per Capita | beer consumption for each country in 2016, adjusted for population | numeric | continuous
Spirits Per Capita | spirit for each country in 2016, adjusted for population | numeric | continuous
Wine Per Capita | wine for each country in 2016, adjusted for population | numeric | continuous




**APPENDIX 2: REFLECTIONS:**

Sarah Khan: This data set was interesting to analyze because this topic is so controversial, and I did not know that there were so many other factors that need to be analyzed to understand this topic fully. I also think that designing this into a map will be interesting and appealing because it will be more user interactive. It was a little frustrating getting the appendix 1 chart onto GitHub, other than that everything was done well. This project has helped me develop my identity as a thinker because I now know more methods on analyzing data, and know more innovative ways to present data on a certain subject- especially using different charts and visualizations. Also in the future for my other projects or professional work, I will be using different data sets to research a problem because then it gives better accurate results. 

Austin Wu: I felt that this project was an interesting task for us to get into, and I am glad that our group decided on a topic like alcohol consumption. Like Lionel, I don’t think this was something that was ever on my mind prior to being assigned this project and group, and I did not expect the information available on the topic to be so robust.  Wrangling the data into a useable form for this project was confusing at times but I can definitely thank the material from the course textbook and the practice we received in the homework assignments for carrying us through this.  Navigating Shiny really challenged the way I thought, as I had never worked with website building before, only terminal accessible programs or scripts. Now I had to consider things like responses, as well as user inputs and calls- coming onto the github and seeing barebones code already written down did not help with my comfort on the topic. In the future I would definitely work to be more proactive in helping my team, as I felt that although my contributions were substantial, timing wise I lagged a lot and so I imagine there was a degree of frustration around getting stuff started. I can confidently say that I learned a great deal from working on this project and I intend to take what I learned forward with me into other info and cs classes I take.

Lionel Cheng: This project was definitely a new type of endeavor for me.  I found myself stepping forward and taking a stronger grip on the wheel for this project, something that I can't say I've done before.  I feel like working on this project tested my communication skills as well as team building and punctuality. I learned a lot about what it takes to work in a team of different minds, and how to navigate issues amicably to preserve the fabric of our group.  Not to mention the project itself- this topic was incredibly interesting and was not something I had ever considered to be quantifiable or observable, until someone mentioned it in brainstorming and we searched up relevant datasets that we could use.  In writing the Shiny application, I found that the time constraints we had really pushed my ability to troubleshoot, search up information, and figure things out for myself. I definitely have to say I have a newfound respect for people who contribute to StackOverflow and RStudio discussion pages, both for their willingness to share their knowledge but also for the sheer fact that they know R so well. I definitely intend to continue working on my skills as a programmer and data analyst, and hope to work on more projects with the Info department soon.


**APPENDIX 3: Envisioning Cards:**
We consulted the envisioning cards when trying to figure out what topic we should conduct our research analysis on. We considered things like social groups, social issues, and who our research would benefit if we carried through with it, or who it may even harm.  We ultimately settled on our topic after having a longer conversation about why we wanted to conduct a data analysis project anyway (beyond the fact that it was a class assignment).


***


**References:**

Link to Choropleth map image: https://gisgeography.com/choropleth-maps-data-classification/

Link to Bar Graph image: https://en.wikipedia.org/wiki/File:Truncated_Bar_Graph.svg

Data Set 1 Link: https://www.kaggle.com/marcospessotto/happiness-and-alcohol-consumption?fbclid=IwAR1m6_iknYXQGdBuRtb7G045el3rqqG3vXUjtRrya1EH_D-WxDiHxU0yBy0

Data Set 2 Link: https://www.kaggle.com/fivethirtyeight/fivethirtyeight-alcohol-consumption-dataset

***
````