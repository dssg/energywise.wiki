The development of a data-driven tool like the one we are proposing needs to be tested on actual building information. The utility companies have the interval data for the buildings to which they supply the information. If you are a direct client, you can access this information with your account number. The other possibility is to purchase anonymized data from the utilities. 

This project worked in conjunction with Agentis energy on anonymized interval data purchased from a utility company.

### Agentis data

[Agentis energy](http://agentisenergy.com/) is a company that provides utilities with a software platform for their business customers. They use analytics and software to improve costumer satisfaction and efficiency in commercial buildings.

![Agentis](img/agentis.png)

With their kind support, we received hourly meter data (electricity usage in kWh) for roughly 7,000 buildings. In addition, Agentis gave us the [NAICS](http://en.wikipedia.org/wiki/NAICS) code and business type for each building. We used this data to develop our tool. Because the data was anonymized, Agentis provided us with the associated temperatures for the same time series.

The NAICS code proved to be a very important feature in our analysis because, in using it, we were able to create measures of comparability across buildings based on the raw data relying on supervised methods.

Outside temperature information is very important because it affects dramatically energy consumption when people use the building: it either needs to be heated or cooled. 

The raw interval data for one year is shown in the following figure. In blue we see the data points we actually have: we receive the usage of in kWhs for every hour. Sometimes there is no information for a particular hour which we depict in red. Every point in red was linearly interpolated (although, the statistics calculated do not use inputted values).

![raw data](img/rawdata.png)

Depending on the utility that provides the information, the data usually comes in a csv, excel or xml format. The way we worked with the data is simple: we created a python script that transforms this data into a dictionary. The advantage of working in this way (over a traditional database) is its flexibility to accept new information if available. Thus, each *building record* is a dictionary that for now contains keys for building type (single value), NAICS code (single value), temperatures, kWhs and times. The times is a numpy array with datetime objects. The temperatures and the kWhs are masked numpy arrays with the value corresponding to each of the times (we mask them to know when we had the value and when we inputted it). If a developer has further information relevant to the study of a buildings' energy consumption, the building record can easily be expanded to include it.

### State of Illinois Department of Corrections data
Once our tool was built, we used it in a case study with additional building energy use data. The State of Illinois is looking for ways to improve their efficiency in energy usage and promoted us working with the Department of Corrections who provided us with interval data for several of Illinois' prisons We used Energywise to investigate their energy savings potential.

These facilities proved to be ideal for a case study for two main reasons. First, each facility is very similar in footprint and purpose, making it easy to compare apples to apples. Second, as correctional facilities, engineers have nearly total control over the electrical systems (as opposed to office buildings, where individual employees may set individual schedules and temperature preferences). 

The report performed on this case study is to be presented to Illinois Correctional Facilities. We would like to thank them for their data and for their interest in becoming more energy efficient. 

![DOC](img/doc.png)