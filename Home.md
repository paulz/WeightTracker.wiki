## Architecture
* Dependency Injection
    * SwinjectStoryboard to inject controllers
    * Autoregister using initializers
    * scope to the container singletons
* Core Data
    * NSPersistentContainer simplifies the creation and management of the Core Data stack
    * No errors are thrown to the user, optimistic completion
    * faster data load before the view loads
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
    * Same frameworks for unit and integration tests
* UI Tests
    * recordable XCUIApplication based
    * cover 100% of the code
    * ordered spec contexts to reuse state
    * spec configuration for setup
    * Clean state application data using `.xcappdata`
    * use launch environment to control app state
    * verify persistence between app launches
* Stable random using seed
* AppSpecs to write unit tests using Application Tests and Specs

## Code 
* Generics
    * Init pattern to configure values
    * Register generic initializers, while resolving specific
* Computed properties for reuse
* No waste
    * empty delegate
    * simple build settings per target, reusing project settings
    * separate protocol implementations into extensions
    * force unwrapped Optionals guaranteed by tests

