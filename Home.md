# Ideas and decisions

## Testability
Testability can greatly affect the design of the code both good and bad. 
### How to deal with dependencies?
* **Manual injection:**\
Interfaces, forces virtualization, lifetime management and prevents value semantics.
* **DI Frameworks:**\
[Boost.DI](https://github.com/boost-experimental/di) Lightweight, but same problems as with manual injection.
* **Templatization:**\
Library would have to be compiled for test or for production, code bloat, possible compilation cost.
* **Other compile time switches:**\
Classes can be substituted at compile time based on test flags. Less impact on code but still would require recompilation of all code to test.
* **Avoid dependencies:**\
Trying hard to avoid dependencies and settle with being able to test most classes. Keep to SRP.

### Testing setup
* Using catch2
* Use ctest? Seems to generate a lot of files in all directories. Hard to keep clean. Maybe use separate target and cmake `add_custom_command` to run the tests.

## Entity component system
Currently the goal is not to create the ultimate ECS. Although very flexible and generic, that abstraction comes with a cost of complexity. The main goal now is to get the separation of concerns right while allowing a more concrete and rigid design hopefully gaining simplicity. 