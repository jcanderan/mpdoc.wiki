## Requirements

* Linux-like system (software has been tested on Ubuntu 20.04 but should work on any Linux distribution and could probably be ported to any other system supported by Django)

* MySQL/MariaDB (SQLite3 and PostgreSQL and others will work, but will require changing metaprod/settings.py to support it. See [Django documentation](https://docs.djangoproject.com/en/4.1/ref/databases/) on how to change SQL servers.

* Python3 (tested with 3.8.10)

* Python3 packages (see requirements.txt for the full list or `pip3 -r install requirements.txt` to install the packages)

* R (tested with version 4.2.0) (this is only required for isobaric experiments to identify differentially expressed proteins)

* SearchGUI (tested with 4.1.16. Note that as of writing this, 4.1.17 will not work).

* PeptideShaker (tested with 2.2.9)

* Reporter (0.9.8)

* .NET (5.0) - this is required for some search engines (MetaMorpheus) is not a specific requirement to run MetaProD unless using those search engines

## Installation Instructions

### .NET (5.0) Instructions

.NET (5.0) is only required for MetaMorpheus

[Download Link](https://download.visualstudio.microsoft.com/download/pr/904da7d0-ff02-49db-bd6b-5ea615cbdfc5/966690e36643662dcc65e3ca2423041e/dotnet-sdk-5.0.408-linux-x64.tar.gz)

.NET was installed using the following commands as the user who will run MetaProD after downloading the file from the link above:

![image](https://user-images.githubusercontent.com/23535425/190453186-4ccabc0d-914a-4244-af0f-9edaf655a5e8.png)

