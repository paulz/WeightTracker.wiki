## Architecture
* Dependency Injection
    * SwinjectStoryboard to inject controllers
    * Autoregister using initializers
    * scope to the container singletons
* Core Data
    * NSPersistentContainer simplifies the creation and management of the Core Data stack
    * No errors are thrown to the user, optimistic completion
* SwiftLint
    * autocorrect build phase
* Cocoapods
    * Everything outside of the project domain
* User Interface
    * Storyboard based
    * Launch screen transition

## Tests
* Continuous Integration
    * Time zone setup
    * Separate build and test scripts
    * Automated coverage report
* BDD specifications
* UI Tests cover 100%
* Stable random using seed
* Clean state application data using `.xcappdata`
* use launch environment to control app state
* AppSpecs to write unit tests using Application Tests and Specs
* verify persistence between app launches

## Code 
* Generics
    * Init pattern to configure values
    * Register generic initializers, while resolving specific
* No waste
    * empty delegate
    * separate protocol implementations into extensions
