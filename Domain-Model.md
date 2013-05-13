The diagram below (generated out of RubyMine) gives an overview of the model classes used in the application. Browse the RSpec tests to get a more detailed understanding of their behaviour.

Key concepts are:
* **Buildings** and **Functional Spaces** are a parsed version of BEEC data, which is provided by the government. The latest NABERS details are taken for a **Building** and the latest BEEC details are taken for each **Functional Space**
* **Buildings** can have multiple **Functional Spaces**. The **Functional Spaces** are unique by name for a given **Building**.
* **Tenancies** can have a reference to a **Building**.

[View the full size diagram here](https://github.com/IntersectAustralia/acdata/raw/master/doc/developer/domain-model.png)
![Domain Model](https://github.com/IntersectAustralia/acdata/raw/master/doc/developer/domain-model.png)