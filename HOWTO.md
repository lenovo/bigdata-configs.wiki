## Downloading
There are two options for downloading these configs, and one tempting option that is not recommended. ;-)
1. If you are comfortable with "git" (as in github), then you can use git to clone this repository to your desktop:

    `git clone https://github.com/lenovo/bigdata-configs.git`

   and simply refresh it before each use:

    `git pull`

2. If you are not comfortable with "git" (or maybe even have no idea [what this git thing is](https://en.wikipedia.org/wiki/Git)), then just download the latest version of all of the configs as a zip file from the [releases page](https://github.com/lenovo/bigdata-configs/releases). _(Just click on the "zip" or "tar.gz" icon for the latest version.  You always want the latest version.)_

3. Even though it is tempting, trying to download an .xml file directly may cause it to be modified by your browser (and corrupted from x-config's perspective).

## Using These Configs
The directory structure of this repository should be self-explanatory.  When you get to the right directory, you may find multiple versions (date stamped) of a config -- always use the latest.
For each config, you'll find at least two file types:
* A .xls file, which is a human readable version of the configuration.
* A .xml file, which is the canonical file readable by x-config and by pricing, ordering, and manufacturing systems.

You'll need to use [x-config](https://lesc.lenovo.com/products/hardware/configurator/worldwide/bhui/asit/install.html) to open these configuration files.  x-config is a Java application that you can launch right from your browser.
Once you have x-config up and running, just go to **"File" -> "Open"** and select the **".xml"** file of your choice.