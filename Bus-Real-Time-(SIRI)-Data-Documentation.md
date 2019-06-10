**Work-in-progress, part of issue [#184](https://github.com/hasadna/open-bus/issues/184)**

This doc will include information about the SIRI data, more details and relevant discussions can be found in the linked issue.

============
# Introduction

Real-time bus data is being routinely downloaded from the Israel Ministry of Transport (MoT) through SIRI-SM protocol. MoT exposes real-time bus data through a web-service. Our [siri_retriever](https://github.com/hasadna/open-bus/tree/siri-doc/siri) service queries MoT's web-service on real-time for every vehicle and logs the responses. This documentation includes information about the SIRI-SM protocol, our retriever service, and the retrieved data.

# Data Source
## SIRI-SM protocol

SIRI stands for [Service Interface for Real Time Information](https://en.wikipedia.org/wiki/Service_Interface_for_Real_Time_Information). This protocol allows to exchange real-time public transportation information. SIRI-SM is a Stop-Monitoring service, which means that data can be retrieved in stops-level: We query in real-time a specific bus-stop, and get a response with information about the public transportation vehicles that are on their way to this stop.

## Israel MoT SIRI-SM web-service

In Israel, the Ministry of Transport maintains a web-service to publish real-time bus data using SIRI-SM protocol. Data are collected by MoT from the bus agencies, and only available for public queries in real-time. To date (June 2019), MoT does not provide an option for retrospective queries.
Full documentation (in Hebrew) of MoT's web-service can be found in their website: [https://www.gov.il/he/Departments/General/real_time_information_siri](https://www.gov.il/he/Departments/General/real_time_information_siri), ([Archived version](https://web.archive.org/web/20190421212334/https://www.gov.il/he/Departments/General/real_time_information_siri)  Apr. 2019).


# SIRI retriever
Our SIRI data reteriever is an open soure Java process that queries MOT service around the clock, and logs the SIRI data results after a minimal processing. Our current querying policy results with a GPS location for every bus in Israel approximately every minute. For more information about this operation, refer to the [README of the SIRI retriever code README](https://github.com/hasadna/open-bus/tree/siri-doc/siri). 


# Raw Data
**Missing info: **
**1. What are the format of the raw results that siri retriever gets? What are the fields in the raw response?**
**2. What are the stages between the raw answers and the Splunk table?**



# Data fields
| Field Name | Expected Type | Description |
| - | - | - |
| agency_id | ? | ? |
| bus_id | ? | ? |
| date | ? | ? |
| date_hour | ? | ? |
| date_mday | ? | ? |
| date_minute | ? | ? |
| date_month | ? | ? |
| date_second | ? | ? |
| date_wday | ? | ? |
| date_year | ? | ? |
| date_zone | ? | ? |
| eventtype | ? | ? |
| host | ? | ? |
| index | ? | ? |
| lat | ? | ? |
| linecount | ? | ? |
| lon | ? | ? |
| planned_start_time | ? | ? |
| predicted_end_time | ? | ? |
| punct | ? | ? |
| route_id | ? | ? |
| route_short_name | ? | ? |
| service_id | ? | ? |
| source | ? | ? |
| sourcetype | ? | ? |
| splunk_server | ? | ? |
| splunk_server_group | ? | ? |
| time_recorded | ? | ? |
| timeendpos | ? | ? |
| timestamp | ? | ? |
| timestartpos | ? | ? |



# Complementary data: GTFS
GTFS is the format MOT uses to publish planned bus schedules in Israel. It contains the list of route ids, agencies, trip times, stops and route geographical shapes. These data is being downloaded by us daily and used for two main purposes:
1. Direct SIRI-retriever to up-to-date stops to query.
2. Being point for comparison between planned and actual bus trips.




