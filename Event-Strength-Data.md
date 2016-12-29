# Overview
This section is focused around data analysis done to assess the overall strength of individual events. Methods here examine factors such as strength of individual teams, past performance of event winners, and depth of teams. 

# Methods
The following are the methods used to calculate event strength prior to the start of a season. This list is still in progress and is currently unorganized within the project.

## By team metric
These method score events by using pre-determined measures for the strengths of the teams attending. 

### Decaying Average
This method takes a decaying average of the top teams attending an event. The team with the highest metric is assigned a weight 1, the second highest metric assigned weight r, the third highest assigned weight r^2, ... the nth highest assigned weight r^(n-1). This continues for a pre-determined set of teams. This method ensures that the strength of an event is gauged more heavily by the stronger teams who have a higher chance of winning the event. The current parameters used are =0.8 and n=8. These parameters are untested.

![Regional and District Event Comparison Based on Event Strength Method 1](http://i.imgur.com/6fwYy7p.png)