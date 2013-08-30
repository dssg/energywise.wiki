The report produced by the tool is to be read as follows.

##Page 1    
###Summary

The following report shows a detailed analysis of the energy consumption for a building. We identify the physical characteristics of the building (left), a histogram of energy usage by number of hours (top right), and the monthly energy usage (bottom right). 

##Page 2    
###Average Behaviour  

*Average Day* This plot shows the hourly energy usage, averaged over the year (blue). Typically, average hourly consumption during the week (green) is much higher than hourly consumption during the weekend (red). The vertical error bars represent the one standard deviation. 
![Daily average behaviour](img/two.png)

Average Week This plot shows the daily energy usage profile, averaged over the year. 
![Weekly average behaviour](img/two2.png)

##Page 3
###Types of Days

We use a machine learning algorithm known as  k-means (http://en.wikipedia.org/wiki/K-means) to identify and profile the most commonly occurring patterns in daily energy consumption. For example, in the figures to the right, we identify three types of days: 77 days out of the year have a profile similar to the blue line, showing little variation in energy consumption; 167 days have a profile similar to the green line, with a significantly higher energy consumption from 4am – 5pm; the remaining 122 days of the year (red) show a very similar peak. 

The figure on the bottom shows the days during the year on which these occur. It can be observed seen that there is a clear cyclical pattern between the blue, versus the green and red days. This may indicate scheduling effects (for instance, weekends versus weekdays may have different profiles). We also notice that the red lines with increasing energy consumption tend to only occur during the summer months, from May to September.
![Types of days](img/three.png)

##Page 4
###Effect of Schedule

Box Plots enable us to study the distributional characteristics of energy consumption, as they compare for times during normal hours of operation, and after hours. They are also useful for identifying outliers and for capturing the variation within each group. In the two box plots provided, we capture the variance in energy consumption due to scheduling, for weekdays and weekends. 

As seen in the figure on the right, the box plot consists of various components.

*Inter-quartile range* The middle “box” represents the middle 50% of kWh values. The range of scores from lower to upper quartile is referred to as the inter-quartile range. The middle 50% of values fall within the inter-quartile range.

*Whiskers* The “whiskers" above and below each box give additional information about the spread of the data, stretching over a wider range of kWh than the middle quartile groups. Whiskers are vertical lines that end in a horizontal stroke. The upper and lower whiskers represent the kWh outside the middle 50%. 

*Median* The median (middle quartile) marks the mid-point of the data and is shown by the line that divides the box into two parts. Half the kWh readings are greater than or equal to this value and half are less.

*Upper quartile* Seventy-five percent of the scores fall below the upper quartile.

*Lower quartile* Twenty-five percent of scores fall below the lower quartile.
[Schedule box plots](img/four.png)
