**Work-in-progress, part of issue [#184](https://github.com/hasadna/open-bus/issues/184)**

This doc will include information about the SIRI data, more details and relevant discussions can be found in the linked issue.

See also the SIRI retriever code [README](https://github.com/hasadna/open-bus/tree/siri-doc/siri), and link to this page from here.

============
# Introduction

Real-time bus data is being routinely downloaded from the Israel Ministry of Transport (MoT) through SIRI-SM protocol. MoT exposes real-time bus data through a web-service. Our [siri_retriever](https://github.com/hasadna/open-bus/tree/siri-doc/siri) service queries online MoT's web-service for every vehicle and logs the responses. This documentation includes information about the SIRI-SM protocol, our retriever service, and the retrieved data.

# Data Source
## SIRI-SM protocol

SIRI stands for [Service Interface for Real Time Information](https://en.wikipedia.org/wiki/Service_Interface_for_Real_Time_Information). This protocol allows to exchange real-time public transportation information. SIRI-SM is a Stop-Monitoring service, which means that data can be retrieved in stops-level: We query in real-time a specific stop, and the response contains information about the public transportation vehicles that are on their way to this stop.

## Israel MoT SIRI-SM web-service

In Israel, the Ministry of Transport maintains a web-service to publish real-time bus data using SIRI-SM protocol. Data are collected by MoT from the bus agencies, and available for public use in real-time only. To date (May 2019), MoT does not provide an option for retrospective queries.
Full documentation (in Hebrew) of MoT's web-service can be found in their website: [https://www.gov.il/he/Departments/General/real_time_information_siri](https://www.gov.il/he/Departments/General/real_time_information_siri), ([Archived version](https://web.archive.org/web/20190421212334/https://www.gov.il/he/Departments/General/real_time_information_siri)  Apr. 2019).





