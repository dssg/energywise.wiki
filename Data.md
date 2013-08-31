### Agentis data

[Agentis energy](http://agentisenergy.com/) is a company that provides utilities with a software platform for their business customers. They use analytics and software to improve costumer satisfaction and efficiency in commercial buildings.

![Agentis](img/agentis.png)

With their kind support, we received hourly meter data (electricity usage in kWh) for roughly 7,000 buildings. In addition, Agentis gave us the [NAICS](http://en.wikipedia.org/wiki/NAICS) code and business type for each building. We used this data to develop our tool.

The raw interval data for one year is shown in the following figure. In blue we see the data points we actually have: we receive the usage of in kWhs for every hour. Sometimes there is no information for a particular hour which we depict in red.

![raw data](img/rawdata.png)

### State of Illinois Department of Corrections data
Once our tool was built, we used it in a case study with additional building energy use data. The State of Illinois Department of Corrections provided us with interval data for several of Illinois' prisons, and we used Energywise to investigate their energy savings potential.

These facilities proved to be ideal for a case study for two main reasons. First, each facility is very similar in footprint and purpose, making it easy to compare apples to apples. Second, as correctional facilities, engineers have nearly total control over the electrical systems (as opposed to office buildings, where individual employees may set individual schedules and temperature preferences). 

![DOC](img/doc.png)