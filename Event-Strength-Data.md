# Overview
This section is focused around data analysis done to assess the overall strength of individual events. Methods here examine factors such as strength of individual teams, past performance of event winners, and depth of teams. 

# Methods
The following are the methods used to calculate event strength prior to the start of a season. This list is still in progress and is currently unorganized within the project.

## By team metric
These method score events by using pre-determined measures for the strengths of the teams attending. 

### Decaying Average
This method takes a decaying average of the top teams attending an event. The team with the highest metric is assigned a weight 1, the second highest metric assigned weight r, the third highest assigned weight r^2, ... the nth highest assigned weight r^(n-1). This continues for a pre-determined set of teams. This method ensures that the strength of an event is gauged more heavily by the stronger teams who have a higher chance of winning the event. The default parameters are r=0.8 and n=8. These parameters are untested.

The following scores were generated for 2017 events by using Caleb Sykes' end-of-season Elo scores for 2016 teams. Rookie teams were not assigned an Elo as all events had at least 8 veteran teams.

| Event                                                        | Strength |
|--------------------------------------------------------------|----------|
| Las Vegas Regional                                           | 394.43   |
| Northern Lights Regional                                     | 333.92   |
| Silicon Valley Regional                                      | 333.09   |
| ONT District - University of Waterloo Event                  | 325.25   |
| Hub City Regional                                            | 322      |
| Midwest Regional                                             | 317.25   |
| Utah Regional                                                | 312.57   |
| Dallas Regional                                              | 304.7    |
| Central Illinois Regional                                    | 303.2    |
| Los Angeles Regional                                         | 299.56   |
| San Francisco Regional                                       | 295.99   |
| Central Valley Regional                                      | 293.78   |
| Sacramento Regional                                          | 288.58   |
| ONT District - McMaster University Event                     | 287.56   |
| ONT District - Ryerson University Event                      | 285.8    |
| NE District - Pine Tree Event                                | 275.56   |
| Greater Kansas City Regional                                 | 267.77   |
| NE District - Waterbury Event                                | 264.73   |
| Arkansas Rock City Regional                                  | 264.32   |
| Seven Rivers Regional                                        | 264.16   |
| NE District - Hartford Event                                 | 263.96   |
| FIM District - Southfield Event                              | 263.83   |
| FIM District - Waterford Event                               | 261.57   |
| San Diego Regional presented by Qualcomm                     | 260.34   |
| Iowa Regional                                                | 256.97   |
| Minnesota North Star Regional                                | 256.06   |
| Bayou Regional                                               | 255.43   |
| Palmetto Regional                                            | 252.61   |
| ISR District Event #1                                        | 243.81   |
| ONT District - Windsor Essex Great Lakes Event               | 243.81   |
| FIM District - St. Joseph Event                              | 240.05   |
| IN District - Tippecanoe Event                               | 237.74   |
| Idaho Regional                                               | 236.72   |
| MAR District - Montgomery Event                              | 233.15   |
| PNW District - Wilsonville Event                             | 230.51   |
| MAR District - Springside Chestnut Hill Academy Event        | 230.41   |
| FIM District - West Michigan Event                           | 229.33   |
| Rocket City Regional                                         | 226.65   |
| Lone Star Central Regional                                   | 225.4    |
| ONT District - Georgian College Event                        | 222.2    |
| Minnesota 10000 Lakes Regional                               | 221.86   |
| Miami Valley Regional                                        | 220.44   |
| PNW District - Clackamas Academy of Industrial Science Event | 218.79   |
| Greater Pittsburgh Regional                                  | 218.79   |
| Colorado Regional                                            | 218.69   |
| PNW District - Glacier Peak Event                            | 218.4    |
| NE District - Worcester Polytechnic Institute Event          | 217.64   |
| Hawaii Regional                                              | 216.58   |
| IN District - Perry Meridian Event                           | 216.41   |
| PNW District - Central Washington University Event           | 215.58   |
| Buckeye Regional                                             | 215.4    |
| NE District - North Shore Event                              | 215.03   |
| Arizona West Regional                                        | 214.76   |
| Arizona North Regional                                       | 214.01   |
| Brazos Valley Regional                                       | 213.9    |
| New York Tech Valley Regional                                | 211.99   |
| South Florida Regional                                       | 211.45   |
| ONT District - Durham College Event                          | 210.78   |
| Orlando Regional                                             | 210.41   |
| Finger Lakes Regional                                        | 205.25   |
| ISR District Event #4                                        | 205      |
| IN District - St. Joseph Event                               | 204.05   |
| PNW District - Auburn Mountainview Event                     | 203.7    |
| St. Louis Regional                                           | 200.21   |
| Smoky Mountains Regional                                     | 197.51   |
| FIM District - East Kentwood Event                           | 196.06   |
| SBPLI Long Island Regional                                   | 192.16   |
| MAR District - Mount Olive Event                             | 188.93   |
| NE District - Greater Boston Event                           | 188.68   |
| FIM District - Howell Event                                  | 188.07   |
| MAR District - Hatboro-Horsham Event                         | 187.8    |
| NE District - Rhode Island Event                             | 185.94   |
| Oklahoma Regional                                            | 184.91   |
| PNW District - Mount Vernon Event                            | 181.76   |
| FIM District - Woodhaven Event                               | 181.74   |
| FIM District - Ann Arbor Pioneer Event                       | 181.1    |
| MAR District - Seneca Event                                  | 180.28   |
| FIM District - Lansing Event                                 | 180.12   |
| Hudson Valley Regional                                       | 176.2    |
| PNW District - Auburn Event                                  | 172.02   |
| Wisconsin Regional                                           | 170.01   |
| Alamo Regional                                               | 169.55   |
| MAR District - Bridgewater-Raritan Event                     | 169.44   |
| FIM District - Troy Event                                    | 169.12   |
| Festival de Robotique - Montreal Regional                    | 168.55   |
| Lake Superior Regional                                       | 168.39   |
| PNW District - West Valley Event                             | 164.13   |
| Lone Star North Regional                                     | 163.42   |
| ONT District - North Bay Event                               | 161.78   |
| NE District - Granite State Event                            | 161.32   |
| MAR District - Westtown Event                                | 159.51   |
| CHS District - Northern Virginia Event                       | 155.53   |
| FIM District - Kettering University Event #2                 | 155.25   |
| PCH District - Gainesville Event                             | 153.45   |
| New York City Regional                                       | 152.81   |
| FIM District - Livonia Event                                 | 152.58   |
| ISR District Event #3                                        | 152.54   |
| PCH District - Columbus Event                                | 152.02   |
| CHS District - Southwest Virginia Event                      | 142.46   |
| ONT District - Western University, Engineering Event         | 140.73   |
| CHS District - Central Virginia Event                        | 138.54   |
| ISR District Event #2                                        | 134.47   |
| CHS District - Northern Maryland Event                       | 133.77   |
| FIM District - Kettering University Event #1                 | 131.54   |
| Western Canada Regional                                      | 127.37   |
| NC District - UNC Asheville Event                            | 125.62   |
| Ventura Regional                                             | 124.99   |
| FIM District - Gull Lake Event                               | 123.8    |
| NE District - SE Mass Event                                  | 123.26   |
| FIM District - Marysville Event                              | 122.43   |
| PCH District - Dalton Event                                  | 120.47   |
| NE District - Southern NH Event                              | 114.52   |
| PCH District - Albany Event                                  | 114.22   |
| FIM District - Traverse City Event                           | 111.85   |
| FIM District - Gaylord Event                                 | 108.26   |
| NC District - Pitt County Event                              | 104.97   |
| FIM District - Lakeview Event                                | 96.96    |
| CHS District - Greater DC Event                              | 92.96    |
| CHS District - Hampton Roads Event                           | 92.9     |
| PNW District - Lake Oswego Event                             | 90.78    |
| Orange County Regional                                       | 88.48    |
| NC District - Raleigh Event                                  | 83.96    |
| FIM District - Center Line Event                             | 81.57    |
| NC District - Greensboro Event                               | 79.49    |
| FIM District - Escanaba Event                                | 77.92    |
| Laguna Regional                                              | 72.09    |
| CHS District - Central Maryland Event                        | 66.91    |
| FIM District - Lake Superior State University Event          | 60.87    |
| Toluca Regional                                              | 53.81    |
| South Pacific Regional                                       | 50.96    |
| Southern Cross Regional                                      | 50.65    |
| FIM District - Shepherd Event                                | 44.72    |
| FIM District - Midland Event                                 | 44.03    |
| Shenzhen Regional                                            | 35.76    |
| ONT District - Victoria Park Collegiate Event                | 12.93    |

The value function of event strengths scored by the decaying average method.
![Event Strengths](http://i.imgur.com/J2VZJyX.png)

The distribution of event strengths scores by the decaying average method.
![Event Strengths Distribution](http://i.imgur.com/5UsEom8.png)

A comparison of district events, regional events, individual districts, and California regional events based on scores obtained by this method.
![Regional and District Event Comparison Based on Event Strength Method 1](http://i.imgur.com/6fwYy7p.png)