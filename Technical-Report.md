# Appendix: P2: Technical Report
## Relationship Between Alcohol Consumption and Happiness
### Project: HappyHour

Team Members:
Lionel Cheng, Austin Wu, Sarah Khan, Xiao Qi (Alan)

Info-201: Technical Foundations of Informatics
The Information School
University of Washington
Autumn 2019

## 1.0 Introduction
**What is the Problem?:** Alcohol has been a significant part of every culture and society since the beginning written history. The production of alcohol has evolved into the diverse selection of spirits, liquors, wines, and beers we have today. In modern society, people consume alcohol for almost any reason under the sun.  The problem we are studying is how alcohol ties into people's state of happiness, and if there is a causal relationship between the two.  Alcohol is used by many as a solution to depression, stress, or other mental illnesses, giving themselves a short term upper to help them cope.  This leads to unhealthy, addictive relationships with alcohol that more often than not result in a lower state of happiness and wellbeing.  As such, our group aims to understand the relationship between happiness and alcohol consumption by studying the “happiness” data collected throughout various countries as well as the access they have to alcohol.

**Problem Situation:** The primary stakeholders for our project would most likely be mental health advocates and social scientists, as they are the people who would best utilize our data to help those who need (by enacting policies, or directing funding to rehabilitation centers). Alcoholics and pre-alcoholics would also benefit greatly from this data, as hopefully they will be able to use what we find to find a better path for themselves. We can also consider local and federal governments as stakeholders of this project, as they are the entities that are responsible for deciding how to regulate alcohol sales within their respective countries. A final possible stakeholder may be alcohol companies, so they can see where their businesses would perform the most effectively.

**Why does it matter?:** Leading back to the problem statement, this matters because alcoholism is becoming more and more rampant among many demographics of our world populations **EDIT EDIT EDIT**

our group wishes to find out if alcohol actually is the cause of an improvement in mood. Our research will provide basic evidence for alcohol companies and governments in their decisions on how to regulate alcohol sales for the benefit of the public or even whether or not it would be successful in various countries.

**How will it be addressed?:** Our research will be conducted by analyzing the data found between multiple data sets, a minimum of two as of now. We will be using this data to present our findings and observations in an aesthetically clear and concise manner. One manner of doing so would be using R Studio’s ggplot2 package in order to create the appropriate data visualizations.

**Research Questions:**
1) How does alcohol consumption correlate with happiness levels in different countries?
2) How does GDP affect alcohol consumption in different countries?

**Possible Data Sets:**
1) [Data Set 1- Happiness and Alcohol Consumption ](https://www.kaggle.com/marcospessotto/happiness-and-alcohol-consumption?fbclid=IwAR1m6_iknYXQGdBuRtb7G045el3rqqG3vXUjtRrya1EH_D-WxDiHxU0yBy0): This data set explores the relationship between alcohol consumption and happiness level (done on a scale from 1 to 10). It holds 100 observations (different countries) and 9 attributes.
2) [Data Set 2- Alcohol Consumption Dataset](https://www.kaggle.com/fivethirtyeight/fivethirtyeight-alcohol-consumption-dataset): This data set could perhaps supplement the first one as it goes in depth into the consumption of alcohol in various countries. 

**Info Visualizations:**

Info Visualization 1 (Choropleth Map):
![Choropleth Example](https://gisgeography.com/wp-content/uploads/2016/08/Featured-Choropleth-Map-678x322.png "Choropleth Map Example")
Considering our data set works with various countries around the world, a Choropleth map might serve as an appropriate form of visualization. A Choropleth is a map in which different areas hold different levels of patterns or shadings in correspondence to the measured variable, as an example, a country with higher alcohol consumption may be shaded darker than one with less alcohol consumption.

Info Visualization 2 (Bar Graph):
![Bar Graph Example](https://upload.wikimedia.org/wikipedia/commons/9/98/Truncated_Bar_Graph.svg "Bar Graph Example")
While simple, a bar graph works well to contrast the scales at which different countries consume alcohol, thus serving as an appropriate form of data visualization. A bar graph utilizes bars along an axis to represent individual categories in a variable, the length of the bar determines the size of the scale in the measured statistic.

**Technical Description of Shiny Application**

The layout and construction of our Shiny application is fairly simple. It involves a single page with a navigation bar on the top containing four tabs, each tab, when clicked, displays a different set of content to the users. The four tabs listed are a general summary tab, two data visualization tabs, and a conclusion tab. The summary and conclusion tabs are pretty self-explanatory, they contain text explaining the general premise of the project and our findings respectively. The data visualizations contain an interactive scatter plot and choropleth, a change up from the original plan in our P1 document. The reason why we decided to go with a scatter plot instead of the original bar plot was due to how much better we felt it displayed the contrasts between countries.

The shiny application utilizes the data frames listed above from Kaggle. The code itself is organized by the Shiny server and UI, the scripts for the interactive data visualizations, and finally the data frames all in separate folders. As for the questions we will be answering I believe our data visualizations aim to answer the research questions stated above effectively and clearly.

**Conclusion**

The strengths and weaknesses of the project :  Strength : Alcohol has been a popular drink in the world. People tend to drink it during anytime for any reasons. This fact provides us with a chance to collect more information about alcohol consumption and the scale of alcohol markets such as wine or beer markets. After collecting information it will be easier for us to find the connection between happiness and alcohol consumption and the effects of GDP. In addition, because the reasons why people tend to drink are plenty, we may find more common points in order to make a conclusion. 
Weaknesses: As we all know, there are different branches about this term, philosophy for example. Those beaches use different kinds of academical term to explain this happiness, so we have to set a clearly definition about happiness to forward our project. Moreover, the level of happiness is a tricky part for us in that we have to figure out the effects from alcohol to this level for making an integrated project. For result parts, this project may  perform the correlation between Alcohol and happiness and the GDP’s effects in different countries’ alcohol consumption, but there will be some interference factors such as miscounted data sets influence our result…

Main lessons :  Data collection is one of the most important part for a project for the reason that this part almost control all the project. At first, we must collect enough information to form a dataset or list. After finishing first step, we then can continue our work such as analyze data set, find correlations, and make conclusions about this project. Back to our project, we find the amount of consumption and GDP in diverse countries. Then, we use this data to find the effects of alcohol in happiness and the impacts from GDP in order to figure out our research questions.

Future Work : Now we got three basements about this project. These are happiness, alcohol, and GDP. It is possible for us to consider that is there somethings will also have impact on the level of happiness or what may also have some influences in alcohol consumption.

**Appendix 1: Data Dictionary**

| **Variable Name**     | **Description**                                          | **Data Type** | **Measurement Type** |
|-------------------|------------------------------------------------------|-----------|------------------|
| Country           | Name of Country                                      | String    | Nominal          |
| Region            | Region of Country                                    | String    | Nominal          |
| Hemisphere        | Hemisphere of Country                                | String    | Nominal          |
| Happiness Score   |  A score scaled on 1 to 10,   with 10 being happiest | Float     | Ordinal          |
| HDI               | Human Development Index                              | Integer   | Ratio            |
| GDP Per Capita    | Gross Domestic Product index of country              | Float     | Ratio            |
| Beer Per Capita   | Liters of beer consumption per capita                | Integer   | Interval         |
| Spirit Per Capita | Liters of spirit consumption per capita              | Integer   | Interval         |
| Wine Per Capita   | Liters of wine consumption per capita                | Integer   | Interval         |


**Appendix 2: Reflections**

Lionel Cheng's Reflection: Throughout this project I learned the importance of learning the basics when it comes to coding. Whilst I did have a background in Java Programming before coming to this class, learning the syntax for R came with its own set of quirks and challenges, forcing me to spend time learning from various sources to achieve the output I wanted. This was most likely the most challenging part of the project as it was much akin to learning a new language, requiring time and effort before being able to utilize it effectively.

Austin Wu's Reflection:

Sarah Khan's Reflection:

Alan Qi's Reflection:

**Appendix 3: Use of Envisioning Cards**

Our main usage of the envisioning cards came from formulating our answers to P1, especially the research questions. An example of this was our usage of the direct and indirect stakeholders cards to come up with consumers, alcohol companies, and mental health practitioners. Another example of this would be the use of The Long Now card to consider why our research would be important to these stakeholders.

**References:**

Link to Choropleth map image: https://gisgeography.com/choropleth-maps-data-classification/

Link to Bar Graph image: https://en.wikipedia.org/wiki/File:Truncated_Bar_Graph.svg

Data Set 1 Link: https://www.kaggle.com/marcospessotto/happiness-and-alcohol-consumption?fbclid=IwAR1m6_iknYXQGdBuRtb7G045el3rqqG3vXUjtRrya1EH_D-WxDiHxU0yBy0

Data Set 2 Link: https://www.kaggle.com/fivethirtyeight/fivethirtyeight-alcohol-consumption-dataset
