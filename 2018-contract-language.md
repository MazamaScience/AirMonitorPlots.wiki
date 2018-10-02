### Task 1:  Add new AQI and Nowcast Combined Plot as separate “report” using existing scripts
Due by 5/15/18 -- **FINISHED**

This is based on work done and piloted by Lee Tarney in USFS Region 5.  The goal is to add a button the Monitoring Website that will show a plot with multiple monitors that shows a combined aqi and Nowcast barplot.  This plot, an example of which is given in Figure 1, semi-transparent, color-coded barplot bars that extend over the full day showing the monitors AQI value (color coded by this value), along with narrower hourly Nowcast bars (color coded by the Nowcast value).  A key that has both AQI and Nowcast colors and explanations is included.  R code has been developed to create this that will be supplied. 

This subtask is to add a button/link to the Monitoring v4 website near the Generate Report, etc… links currently there.  Clicking the button/link would bring up a new tab that would contain the requested plot based on the last 10 days of data.  The plot that is brought up should have a URL that is independently (not through the Monitoring v4 website) refreshable that would create the same plot but using the most recent data. 

### Task 2:	 Create example of using PWFSL R Package for combined ground observation – satellite – modeling analysis
Due 6/30/18 -- **FINISHED**

This work is to expand previous training and example scripts to include a combined ground observation (ground monitors) – satellite (MODIS MIYAC Aerosol Optical Depth) – modeling (BlueSky daily output) analysis.  

This work is in support of expanding usage of the Monitoring website and PWFSL R packages through the NASA HAQAST community that is meeting in July 2018.  

The analysis example should be as follows:
Compare near-surface BlueSky smoke model results with surface PM2.5 monitor observations and MAIAC data


***

### Task 3:  Modify current plotting webservices to create an initial archival plotting webservice

The Monitoring website uses a recent data plotting webservice to create plots based on recent data.  This task creates an additional capability that follows logically from the recent data plotting webservice but that would have the following differences:

* The webservice would be for any period where there is data (not just recent data)
* The webservice would not be expected to be as fast to respond as the recent data plotting service
* The webservice would be separate from the recent data plotting webservice to separate load issues
* The webservice would not be expected to produce the exact same plots as the recent data version, and would be expected to have additional plotting functions as described below
* The webservice is envisioned as receiving a time period to create the plot for, this period would then be checked for data, and if there is data the data would be combined into a timeseries as needed and the plot created. 
* The basic underlying functionality of the webservice – including the joining of separate files into a coherent timeseries – should either utilize previously built functionality of the PWFSL Smoke Package or be added to the PWFSL Smoke Package.

Note: The recent data webservice should also be modified so that any hits that have the parameter LOOKBACK set greater than some threshold are redirected to the archival webservice.

As an initial instantiation of this archival plotting webservice, the plot identified in Task 1 of this modification is to be modified and implemented to work over a user specified set of dates.

### Task 4:  Modify existing plots and add additional plots to Monitoring website

This task is to add additional plots as standard available plots from the Monitoring website.

If not already there, code for these modified plots and additional plots is to be integrated into the PWFSL R Smoke Package for stability and maintenance purposes. 

Specific modifications are:

* Develop a simple and small trend arrow that can be added when showing Nowcast results.  The trend arrow is to have 4 possible states:  “trending up”, “trending down”, “stable”, and “n/a”.   The trend arrow state is to be determined by performing an additional “Nowcast” formula calculation.  In this calculation the system computes what the Nowcast value will be in an hour under the assumption that the last hours data persists into this hour as well.  Then the “future Nowcast” calculation is compared with the current Nowcast to determine trend. 
* Modify the map on the Monitoring site to allow for the overlay of fire locations and the latest HMS smoke plume polygons.  Code for this modification is available from USFS AirFire through the mobile website prototype design.

Specific plots to add are:

1. A single monitor version of the AQI/Nowcast plot in Task 1 of this modification
1. An air quality / wind direction & speed “air quality rose” plot that will show up as available for those monitors with meteorological data (typically temporary monitors) and be listed as “N/A” (or have an image for the plot that lists the unavailability) for other monitors (without meteorological data)
1. 2 plots based on Aerosol Optical Depth described below
1. A new clock plot showing air quality on a clock (circular design)

Aerosol Optical Depth plots description:
* Timeseries plot:  Plot a timeseries of monitor observed air quality against GOES-16/17 observed Aerosol Optical Depth (AOD).  USFS AirFire will provide a gridded database of AOD.  Vendor to create parsing scripts to create a timeseries of AOD at each monitor location by using averages over an area near the monitor.  
* Map plot:  Create a map of AOD over the recent (hours up to 1 day) period for a subregion (example 21x21 grid cells) surrounding the monitor location.  

New clock plot example:
* Create a new image design that can show Nowcast average conditions for a few periods throughout the day (e.g. morning, midday, afternoon, evening, night) graphically in an understandable way.  A crude example is give in Figure 2.  The graphic should incorporate various information used in existing plots (Nowcast timeseries, Nowcast projection and/or Statistical projection, etc…).  Ideal is for graphic to be understandable at small size (not currently true of Figure 2)

![Figure 2. Crude clock plot graphic](http://smoke.mazamascience.com/Sim_Larkin/crude_clock_plot.png)

Figure 2. Crude clock plot graphic

### Task 5:  New monitoring data ingestion webservice

Not all monitors are available through the currently accessible data feeds. This task is to create a webservice that will allow partner agencies to feed data to us.  The ingestion will be through a simple, dictated format.  An example interaction in pseudo-code is given below.  The webservice is to be open only to authorized users, and be able to take in a typical and easy to generate standard web format (e.g. JSON or CSV).   When data is fed in this way, it is to be added as a new source and run through the rest of the monitoring data processing.

Pseudo-code examples of interaction:

    Example interaction:
        New request: 
            Register new monitor  (authorization, agency, lat, lon, type of monitor)

        Returns:
            New monitorID 

        New request:
            Add data to this monitor (monitorID, datestamp, data, datestamp, data, datestamp, data, …)

### Task 6:  Continue monitoring and maintenance of Monitoring site

This task extends the monitoring, maintenance, and simple user requested modifications of the Monitoring website and associated underlying technologies through Sept 30, 2019. 