# NROD CIF Timetable
This project provides a suite of tools to process and serve the UK Railway timetable provided by Network Rail via the NROD open data feeds.

## Requirements
* An account on the [NROD Portal](https://wiki.openraildata.com/index.php/About_the_Network_Rail_feeds#How_do_I_get_the_data.3F)
* PostgreSQL 10+
* Docker - although primarily provided as a docker container these utilities can be run without docker

## General Installation
1. First create your database as defined in [[Database]]
1. [[Retrieve the current CIF files|RetrieveCif]]
1. [[Import the CIF files|ImportCif]]
