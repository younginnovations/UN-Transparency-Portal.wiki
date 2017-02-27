All the data from [UNDG Transparency Portal](http://open.undg.org) are made available in [XML dump](http://open.undg.org/data.tar.gz). CSV format will be available soon. XML data are directly sourced from [IATI Registry](iatiregistry.org) for each of the listed UN agencies. 

The data from the following UN agencies and observers are available in the dump file.

* [The World Bank](https://iatiregistry.org/publisher/worldbank)
* [United Nations Children's Fund](https://iatiregistry.org/publisher/unicef)
* [United Nations World Food Programme](https://iatiregistry.org/publisher/wfp)
* [United Nations Development Programme] (https://iatiregistry.org/publisher/undp)
* [United Nations Central Emergency Response Fund](https://iatiregistry.org/publisher/cerf)
* [United Nations Population Fund](https://iatiregistry.org/publisher/unfpa)
* [United Nations Educational, Scientific and Cultural Organization](https://iatiregistry.org/publisher/unesco)
* [United Nations Office for Project Services](https://iatiregistry.org/publisher/unops)
* [UN Women](https://iatiregistry.org/publisher/unw)
* [United Nations Office for the Coordination of Humanitarian Affairs](https://iatiregistry.org/publisher/unocha)
* [UN-Habitat](https://iatiregistry.org/publisher/unhabitat)
* [International Fund for Agricultural Development](https://iatiregistry.org/publisher/ifad)
* [UNITAID](https://iatiregistry.org/publisher/utd)
* [United Nations Capital Development Fund](https://iatiregistry.org/publisher/uncdf)
* [International Labour Organization](https://iatiregistry.org/publisher/ilo)
* [Joint United Nations Programme on HIV/AIDS](https://iatiregistry.org/publisher/unaids)

It is recommended that you use XML file for your visualisations as XML contains all the elements, maintaining the structure of the standard. However you will need to be aware of the standard and its elements. There are two major versions of IATI Standard - versions [1.05](http://iatistandard.org/105/activity-standard/iati-activities/iati-activity/) and [V2.02](http://iatistandard.org/202/activity-standard/iati-activities/iati-activity/).

## Using API

API is available from [datastore](http://datastore.iatistandard.org/docs/api/). You need to make sure that you use the right organisation identifier to get the UN data. 

#### Finding the organisation identifier

You may find the organisation identifier from IATI Registry. 

* Go to [Publishers' list](https://iatiregistry.org/publisher) and search for the UN agency
* Go to publisher's page. For example, see [UNDP page](https://iatiregistry.org/publisher/undp)
* You will see that UNDP has identifier "XM-DAC-41114"
* Use this identifier to get the UNDP IATI data 

#### Examples

http://datastore.iatistandard.org/api/1/access/activity.xml?reporting-org=XM-DAC-41114 gives the 50 activities information of UNDP. Follow [API documentation](http://datastore.iatistandard.org/docs/api/#results-options) to get further results.

If you want to get the UNDP activities for a country say Nepal, then you need to know the code for Nepal. You may see the country codes [here](http://iatistandard.org/202/codelists/Country/). 

http://datastore.iatistandard.org/api/1/access/activity.xml?reporting-org=XM-DAC-41114&recipient-country=NP gives 50 activities for which recipient-country is Nepal. 

## Using XML data

* Download [XML dump](http://open.undg.org/data.tar.gz) in gz format
* Use gunzip (in linux, mac) or [7-zip](http://www.7-zip.org/) (in windows) to unzip the dump
* You need to parse the XML by yourself to get the data. Note there are 2 major version - V1.05 and V2.02 and you will need to write two different parsers for different versions as they are different significantly. 

## Using CSV data

There will be 3 different dumps of CSV - activities, transactions and budgets. **CSV Dump will be made available soon.** You may also get the CSV data by yourself.

* Go to [Datastore CSV Query Builder](http://datastore.iatistandard.org/query/)
* Select the appropriate options (activities/transactions/budgets) and UN agency/agencies you are interested in
* Click download to get the data in CSV format. 

![image](https://cloud.githubusercontent.com/assets/120488/23254296/a8c13d64-f9df-11e6-97f9-1f176de68376.png)

## Queries

If you have any query regarding the data, please create an [issue](https://github.com/younginnovations/UN-Transparency-Portal/issues/new) in the github. One of us will get back to you in the github itself. 
