# 1. Background
National Collision Database (NCDB) – a database containing all police-reported motor vehicle collisions on public roads in Canada. Selected variables (data elements) relating to fatal and injury collisions for the collisions from 1999 to the most recent available data.
https://open.canada.ca/data/en/dataset/1eb9eba7-71d1-4b30-9fb1-30cbdab7e63a

# 2. Data set structure
The database provides the following information: 
**Collision level data elements:**
Year, Month, Day of week, Collision hour, Collision severity, Number of vehicles involved in collision, collision configuration, Roadway configuration, weather condition, Road surface, Road alignment, Traffic control
**Vehicle level data elements:**
Vehicle sequence number, vehicle type, vehicle model year
**Person level data elements:**
Person sequence number, Person sex, Person age, Person position, Medical treatment required, Safety device used, Road user class

The dataset consists of a total of 6,772,563 records and 23 attributes. 

# 3. Exploring the dataset
![](https://github.com/louislau66/Canada_National_Collision_Analysis_R-/blob/master/image/1.PNG)

# 4. Number of collisions(1999~ 2017)
The number of collisions has decreased between 1999 and 2017 about 27%. There are multiple factors could contribute to this change:
* More police patrol on road.
* Heavy penalty on impaired driving and distracted driving let drivers pay more attention to driving.
* More safety features on new vehicles increase driving safety (blind-spot monitor, back-up camera, lane departure warning, adaptive cruise control...etc.)
* Improving road condition
     …

![](https://github.com/louislau66/Canada_National_Collision_Analysis_R-/blob/master/image/Picture2.png)

# 5. Licensed Drivers by Gender & Age 2017
Let’s first check there are how many licensed drivers. And their age and gender distribution. Information was obtained from the Government of Canada website:  
https://www.tc.gc.ca/eng/motorvehiclesafety/canadian-motor-vehicle-traffic-collision-statistics-2017.html

![](https://github.com/louislau66/Canada_National_Collision_Analysis_R-/blob/master/image/Picture3.png)

# 6. Driver involved in collisions by age 2017
Young drivers (<34) are the group of drivers most likely to involved in accidents. There are several factors that contribute to the high risk experienced by these drivers: Driving skill, Careless driving (speeding, distracted driving...etc.), and other social factors like when and how often they drive.


Age group of 25~34 yrs old is the highest risk among all age groups.

![](https://github.com/louislau66/Canada_National_Collision_Analysis_R-/blob/master/image/Picture4.png)
![](https://github.com/louislau66/Canada_National_Collision_Analysis_R-/blob/master/image/Picture5.png)

# 7. Drivers involved in collisions by Gender 2017
![](https://github.com/louislau66/Canada_National_Collision_Analysis_R-/blob/master/image/Picture6.png)
![](https://github.com/louislau66/Canada_National_Collision_Analysis_R-/blob/master/image/Picture7.png)

# 8. Collision hour distribution
We observe more accidents in afternoon traffic hours (3 pm ~5 pm). Accidents that occurred in afternoon rush hours are much higher than the morning rush hours. Drivers may be tired after a long day work and consequently, less focus on driving and also their reaction time slows down. 

![](https://github.com/louislau66/Canada_National_Collision_Analysis_R-/blob/master/image/Picture8.png)

# 9. Age of car involved in collision
We can see the new cars are more likely to get involved in collisions than old cars. This is in contrast to what I expected. Further investigation is needed to find the root causes. 

![](https://github.com/louislau66/Canada_National_Collision_Analysis_R-/blob/master/image/Picture9.png)

# 10. Collision Severity

![](https://github.com/louislau66/Canada_National_Collision_Analysis_R-/blob/master/image/Picture10.png)

# 11. Top types of collisions
* Rear-end collision
* Right angle collision
* Left turn across collision
…

![](https://github.com/louislau66/Canada_National_Collision_Analysis_R-/blob/master/image/Picture11.png)


# 12. Summary

![](https://github.com/louislau66/Canada_National_Collision_Analysis_R-/blob/master/image/Picture12.png)



