The diagram below (generated out of RubyMine) gives an overview of the model classes used in the application. Browse the RSpec tests to get a more detailed understanding of their behaviour.

Key concepts are:
* **Projects** can have multiple **Experiments** and **Samples**.
* **Experiments** can have multiple **Samples**.
* **Samples** can have multiple **Datasets** and can be a child of either a **Project** or **Experiment**
* **Datasets** contain metadata and **Attachments**, and are related to a single **Instrument** 
* **Instruments** are records of the various Analytical Centre instruments that specify what files are required for parsing the metadata for their associated datasets

[View the full size diagram here](https://github.com/IntersectAustralia/acdata/raw/master/doc/developer/domain-model.png)
![Domain Model](https://github.com/IntersectAustralia/acdata/raw/master/doc/developer/domain-model.png)