**Monolithic Architecture**

A monolithic architecture is designed to self contained where by components of the infrastructure are interconnected and interdependent. This means each component and whatever its associated with must be present in order for architecture to be cohesive. The idea is that an application isn't responsible for one particular task but can rather perform every step needed to complete a specific functionality. Modularity is nonexistent in a monolithic architecture which creates a private entity that isn't part of a larger system and completes tasks end-to-end.

For this project, we provisioned monolithic environments for certain applications here at Revature. Using CloudFormation, we configured templates for each piece of the infrastructure. By having a template for each component the functionality is flexible but the entire architecture is still monolithic.  Each AWS service that is leveraged has a template that specifies the parameters, metadata, outputs, mappings, and resources.

[![SierraMonolith](https://user-images.githubusercontent.com/47306319/55961701-752aa400-5c3d-11e9-8871-0a32199b9e04.png)](https://user-images.githubusercontent.com/47306319/55961701-752aa400-5c3d-11e9-8871-0a32199b9e04.png)
