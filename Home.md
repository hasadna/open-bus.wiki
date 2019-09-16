
# חברי צוות

עכשיו אפשר לגשת [ללוח המשימות](https://github.com/hasadna/open-bus/projects/3#column-5088217) המדהים שלנו.

והנה [המלצות](https://github.com/hasadna/open-bus/wiki/עבודה-לפי-משימות) איך כדאי לעבוד כדי שיהיה לכולנו כיף

.

****OpenBus contributors**** - please look at our new [Status Board](https://github.com/hasadna/open-bus/projects/3#column-5088217) and our Knowledge Sharing Site (TBD).

How to work by your assignments - [read this](https://github.com/hasadna/open-bus/wiki/עבודה-לפי-משימות) first.




***

# אורחים

`(most of the content here was written by Aviv on November 2018)`


Hi you! 

Welcome to Open-Bus Project. in this page we include some recommendation for newcomers to understand better our project and your opportunities to contribute to it. 

## About Open-Bus project
Open Bus is a open source project of The Public Knowledge Workshop [(about)](http://www.hasadna.org.il/about-us/). The project aims is to develop tools to **retrieve** data from Israeli Ministry of Transport (IMOT), **analyze** it and **provide insights** on:
1. Quality-of-Service of public transport - We wish to compare the planned trips to the actual trips.
1. Based on real time information, show how accessible are different locations and resources by public transport.    

## Get basic knowledge on project's domain  
As described before the project domain is **planned info** (GTFS) and **real time info** (SIRI) of israeli public transportation:
1. Get familiar with GTFS format. You should know the differences between _route_ and _trip_  and how connected trips file to stop_times, calendar, shapes files. please find the information about it at [Google Transit APIs ](https://developers.google.com/transit/gtfs/reference/) and at [Israeli Ministry of Transport](https://www.gov.il/he/Departments/General/gtfs_general_transit_feed_specifications)
2. Get familiar with SIRI SM format. You should understand the difference between SIRI-SM and SIRI-VM [(Wikipedia)](https://en.wikipedia.org/wiki/Service_Interface_for_Real_Time_Information). Understand the information we get from Israeli Ministry of Transport [(ICD SM 2.7)](https://www.gov.il/BlobFolder/generalpage/real_time_information_siri/he/ICD-SM.pdf)
3. [This post](http://www.geoint.co.il/%D7%A9%D7%99%D7%9E%D7%95%D7%A9-%D7%91%D7%A0%D7%AA%D7%95%D7%A0%D7%99-%D7%AA%D7%97%D7%91%D7%95%D7%A8%D7%94-%D7%A6%D7%99%D7%91%D7%95%D7%A8%D7%99%D7%AA-gtfs) (in Hebrew) by Yehuda Horn may help learning a little about both GTFS and SIRI.

## High level of processing the information 
![](http://yuml.me/d64377f7.png)
[https://yuml.me/edit/d64377f7](https://yuml.me/edit/d64377f7)
