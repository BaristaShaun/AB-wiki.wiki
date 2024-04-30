When starting in a new project the first thing to import is the 'default data'.

# 🔄 1. Default Data Import
This data consists of the biosphere3 database which contains a number of standardized biosphere flows and a large amount of pre-made Impact Categories (Viewable in the 'Impact Categories' tab on the left). 
- When starting in a new project the first thing to import is the 'default data'.
- This data consists of the `biosphere3` database which contains a number of standardized biosphere flows and a large amount of pre-made `Impact Categories` (Viewable in the 'Impact Categories' tab on the left).

> **What is Biospher flow and why is it needed?**
> These are the physical exchanges of materials and energy between the technosphere (everything human-made) and the biosphere (natural environment). 
> They include emissions to air, water, and soil, as well as resource extractions from the environment. 
> 보통 impact category는 technosphere와 연결된 biosphere를 통해 계산을 하기 때문에 꼭 필요하다..


The button Add default data (biosphere flows and impact categories) will add these to the project.
![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9ae32807-ef00-47ef-8f9b-136d597061b4/fc585220-d36f-4ace-85b2-d926fa4071fa/Untitled.png)



***

After this is done it becomes possible to create and import databases through the New and Import buttons next to the 'Databases:' header.

With 'New' you can create a completely empty database with any given name and enter your own data as desired.

Clicking 'Import' will open a new window that will allow you to select how you want to import data into brightway (and by extension, the Activity Browser). There are three main options: 'Ecoinvent', 'Forwast' and 'Local', see below for an in-depth explanation of these options.

[Ecoinvent](https://www.ecoinvent.org/), a well-known and expansive life cycle inventory database.
Download by login: This option will ask for a username and password and will use these to attempt to login to the ecoinvent website. If this succeeds you will be able to download the versions and kinds that are available to the licence the username and password has.
Local 7z-archive: This option expects that you have downloaded a version of ecoinvent from their website before and will attempt to extract the selected archive and import the data from there.
Local directory: This option will directly read ecospold2 [format](https://www.ecoinvent.org/data-provider/data-provider-toolkit/ecospold2/ecospold2.html) type files from the given directory and will attempt to import the data.
Do note that this option will actually work with any other kind of dataset, as long as it is using the ecospold2 format.
[Forwast](https://lca-net.com/projects/show/forwast/), a publicly available dataset focussing on material stocks and waste amounts for the EU. Selecting this option will download the FORWAST dataset and import it into the project.
Local brightway file ([BW2Package](https://2.docs.brightway.dev/technical/bw2io.html#bw2package)). This option allows for the import of databases previously exported from brightway, allowing for a straightforward way of sharing datasets between users.
There are some validation steps when attempting to import data this way and in the future these will be extended in an attempt to make this method of database importing a lot more flexible to use.