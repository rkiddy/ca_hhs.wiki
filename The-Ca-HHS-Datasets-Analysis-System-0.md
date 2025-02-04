Welcome to the ca_hhs wiki!

* [[Installation]]
* [[sources data]]
* Anything else?

This system is fetching data from datasets published on the web by [CalHHS](https://data.chhs.ca.gov/dataset), a department of the California state government. The data in the datasets is filed by many different entities. There are common elements in much of the data, but there are not very many firm rules. If someone wanted to use the data, they might spend a long time figuring out how to get the data and put it somewhere. I am trying to get all the data, no matter how it was filed, into a mysql database so that it can be somewhat easily re-used.

The parts of the system I am setting up are as follows. I have a "ca_hhs/" directory in which I have a directory for each dataset, using the dataset_id for the directory name. In each directory, I have a deets.sh file. This file contains a few random bits of data that enable me to download the data for most of the datasets. These bits let me figure out the url for the "Download All" button which is present on all the datasets and which is enabled and functional on most of them. TODO The information in the deets.sh file may be put up into the meta database at some point.

The directory contains a "sources" directory, where the data files for the dataset are put after the files are processed. The directory may contain a python script, if the dataset requires unique processing. Most of the datasets do not require unique processing and, as I figure things out, less and less of them will need a custom script. The directory also contains scripts that are picked up by the [[update_one]] script.

I put all of the tables I create into a local database and a few of them up into a remote database as well. At this point, I am only putting data up into the remote server if I have an app interface for the data. The list of datasets for which I have an interface will grow, especially as I get automatic interfaces. I will need to figure out how to get the space I will need at that point. The local database is too big to live on my remote server.





