New tools added to the OpenDR GitHub repo should provide the following files:
* source code to apply the tool for training and inference
* unit tests
* documentation of the tools including:
  * a short description of the method itself.
    It is not necessary to give all the details, but it is good to link to the related paper or reference if any.
  * details description of the API needed by the user to apply the tool to her scenario
  * step-by-step description about how to run the example
* example (preferably using Webots) of how to apply the tool to a scenario

## Code

TODO

## Documentation
All the documentation needed by the user should be added in the `/docs/reference` folder, i.e. in the Reference Manual of the OpenDR toolkit.
A single file named after the method should be added and should contain these information:
1. Description of the method
2. Specifications of the API
3. Instructions to run the example

Adding documentation directly in the code is recommended to make the code more readable and understandable.
But this is not considered part of the OpenDR API documentation needed to use the toolkit.

### Description of the method
This include a description of the method: what is the purpose of the method, which are the techniques used, overview of the performance etc.
This is not intended to be a detailed description of how the method is implemented or all the research behind it, but it should give enough information to the user to understand if this method could be applied to his scenario.
It it good to link to the related paper or similar, so that interested users can look into the details.

### Specifications of the API
All the public method of the tool have to be listed and described.
This includes the description of the function arguments, returned values, and functionality.

### Instructions to run the examples
The last section of the documentation page should include the step-by-step instructions to run the provided example.
A short description of the example and the expected result should able be included.


## Example
The example files have to be added in a dedicated folder in the `/projects` folder.
The example should be as simple as possible but still providing a meaningful application where the tool potentialities are demonstrated.

Keeping in mind that OpenDR is a set of many different tools it is important to carefully choose the dependencies and try when possible and meaningful to reuse dependencies already included instead of adding new ones.
