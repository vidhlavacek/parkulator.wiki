To evaluate code quality through object-oriented metrics and code smell detection in this project we used DesigniteJava. The tool provides measurable indicators such as complexity, coupling, cohesion, inheritance-related metrics, and also reports different categories of code smells that can point to maintainability and design issues in the codebase. This analysis serves as the basis for the following section, where the obtained results are interpreted and discussed in the context of the project.

# Initial Results

DesigniteJava metrics include 4 main categories: class metrics, method metrics, implementation code smells and design code smells. 

## Class Metrics

There are 11 available class metics in DesigniteJava: 
<img width="1426" height="423" alt="image" src="https://github.com/user-attachments/assets/9de73847-ebc4-4618-9950-91927ab6790c" />

In this projcet the only class metrics problem was LCOM - lack of cohesion in methods:

Type Name | NOF | NOPF | NOM | NOPM | LOC | WMC | NC | DIT | LCOM | FANIN | FANOUT
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
User | 6 | 0 | 3 | 3 | 19 | 3 | 0 | 0 | 0.66 | 5 | 1
FavoriteService | 3 | 0 | 4 | 3 | 24 | 5 | 0 | 0 | 0.5 | 1 | 7
GeoService | 5 | 0 | 4 | 4 | 41 | 6 | 0 | 0 | 0.5 | 1 | 0

- The User entity shows a high LCOM value according to DesigniteJava, this is a known limitation of cohesion metrics on small JPA entities. In this case, the class still has a single, clear responsibility (representing a user and managing its favorites), and the reported LCOM value is interpreted as a false positive rather than an actual design problem


- FavoriteService receives a high LCOM value, its methods focus on a single responsibility: managing the user’s favorite parkings (add, remove, and list favorites). The high LCOM value is a side effect of how cohesion is computed for small service classes rather than a real design issue, so no refactoring is required here.

- The GeoService class receives a high LCOM value because it contains several static-like computational methods that do not share instance fields. However, all methods belong to the same geospatial/telemetry domain (scope check, distance, heading, and speed calculations), so the reported LCOM is interpreted as a metric limitation rather than a design issue.

The rest of the class metrics are within `OK range` or `Borderline` range for more complex classes.

## Method Metrics

There are 3 method metrics measured in DesigniteJava:

<img width="1069" height="107" alt="image" src="https://github.com/user-attachments/assets/97965d9a-4ca2-44dc-83fc-96af3d769d22" />

Parkulator has a few problems in this area:

### LOC - lines of code:

Type Name | MethodName | LOC
-- | -- | --
LiveParkingDataService | mapParkingPrice | 85
ParkingService | getFilteredParkings | 47
LiveParkingDataService | getInitialRijekaPlusData | 43
LiveParkingDataService | refreshRijekaPlusData | 40
ParkingDataService | saveParkingLocationData | 37
ParkingLocationDataService | getParkingLocation | 32
ParkingScoreService | score | 32
JwtFilter | doFilterInternal | 31
ParkingDataService | saveLocationToJson | 31

### CC - Cyclomatic Complexity

Type Name | MethodName | CC
-- | -- | --
LiveParkingDataService | mapParkingPrice | 19
ParkingMapperService | getCurrentPrice | 10

In this case, reducing cyclomatic complexity is not practical or desirable, because the affected methods are tightly coupled to the main RijekaPlus API workflow and must handle many different response scenarios and edge cases. The logic naturally requires multiple conditional branches to validate inputs, interpret API responses, and map them to the expected application behavior. Simplifying these conditions further would either hide important business rules or make the code less explicit and harder to understand, so the higher cyclomatic complexity is accepted as a trade-off for correctness and clarity in this context.

### PC - Parameter count

Type Name | MethodName | PC
-- | -- | --
LiveParkingDataService | createParkingDataDTO | 11
GeoService | calculateSpeedKmh | 6

In this case, the code will be refactored to reduce the parameter count. The `createParkingDataDTO` method is redundant and will be removed, and the creation of `ParkingDataDTO` will be delegated to the builder library, which is already used in other parts of the project.

`calculateSpeedKmh` will be refactored to reduce the parameter count. The method currently requires six parameters to determine the user’s speed, but all of these values are already included in `ParkingLogDTO`, so the implementation will be changed to accept a single `ParkingLogDTO` parameter instead.


## Design Code Smells

This projcet has many code smells to deal with:

### Broken modularization

Type Name | Code Smell
-- | --
LocationLogDTO | Broken   Modularization
ParkingDataDTO | Broken Modularization
ParkingDTO | Broken   Modularization
ParkingPriceDTO | Broken Modularization
ParkingRefreshDTO | Broken   Modularization
LocationLog | Broken Modularization
ParkingPrice | Broken   Modularization

Broken Modularization is a design smell that occurs when data and behavior that logically belong together are spread across multiple classes or modules instead of being grouped into a single cohesive unit. This makes it harder to understand and maintain the system, because related responsibilities are fragmented rather than localized.

In this project, this smell will not be addressed, because the current structure is a deliberate design choice: the parking-related workflow is split into several distinct steps (e.g., collecting raw parking data, transforming it, exposing it through different APIs), and each step requires its own specialized DTOs and entities. The domain is therefore intentionally modeled with multiple types that represent different views of the same parking information, so the reported Broken Modularization is accepted as a consequence of the chosen workflow design rather than a defect that needs refactoring.


### Cyclic - dependent Modularization


Type Name | Code Smell
-- | --
Favorite | Cyclic-Dependent   Modularization
Parking | Cyclic-Dependent   Modularization
ParkingPrice | Cyclic-Dependent Modularization
User | Cyclic-Dependent   Modularization

Cyclic Dependent Modularization is a design smell that appears when two or more modules depend on each other in a cycle, instead of following a clear, acyclic dependency direction. Such cycles make the system harder to understand, test, and change, because modifying one module often requires changes in the other modules in the cycle, and it becomes difficult to reuse or reason about them independently.

In this case, the code will not be refactored, because the mentioned classes are entity classes that are mirrored and connected in the database, so it is expected that they are cyclically related.

### Unnecessary Abstraction

Type Name | Code Smell
-- | --
AuthResponseDTO | Unnecessary   Abstraction
LoginRequestDTO | Unnecessary   Abstraction
RegistrationRequestDTO | Unnecessary Abstraction
FavoriteDTO | Unnecessary   Abstraction
ParkingPriceDTO | Unnecessary Abstraction
ParkingRefreshDTO | Unnecessary   Abstraction
ParkingSearchResponseDTO | Unnecessary Abstraction
UpdateEmailDTO | Unnecessary   Abstraction
UpdatePasswordDTO | Unnecessary Abstraction
UpdateUsernameDTO | Unnecessary   Abstraction
UserResponseDTO | Unnecessary Abstraction
Favorite | Unnecessary   Abstraction



Unnecessary Abstraction is reported when a class or interface introduces an extra level of abstraction that does not provide real value and could have been avoided.

In our case, several DTO classes are intentionally used to separate API contracts from persistence entities and to control which fields are exposed to the client. Because these DTOs serve a clear purpose in validation, security, and API evolution, the Unnecessary Abstraction smells reported by the tool are considered acceptable and will not be refactored away.



### Unutilized Abstraction

SecurityConfig | Unutilized   Abstraction
-- | --
AuthController | Unutilized   Abstraction
FavoriteController | Unutilized Abstraction
LocationController | Unutilized   Abstraction
ParkingController | Unutilized Abstraction
UserController | Unutilized   Abstraction
FavoriteDTO | Unutilized Abstraction
ErrorResponse | Unutilized   Abstraction
GlobalExceptionHandler | Unutilized Abstraction
NoParkingsFoundException | Unutilized   Abstraction
ParkingDataInitializer | Unutilized Abstraction
ParkingCapacityEstimationService | Unutilized   Abstraction

Unutilized Abstraction is a design smell that occurs when a class or interface is defined but never actually used (or is not reachable) anywhere in the codebase. Such unused abstractions are similar to “dead code” and usually stem from speculative design or leftovers from previous refactorings.

For this set of classes, the Unutilized Abstraction smell is a false positive caused by the way the tool analyzes dependencies. According to the framework conventions, these classes are used indirectly by Spring (controllers, configuration, global exception handler), by the scheduler, or by the web layer through JSON serialization, so they do not appear as “regular” callers in the static analysis graph. As a result, classes such as SecurityConfig, the various *Controller classes, GlobalExceptionHandler, NoParkingsFoundException, ParkingDataInitializer, ParkingCapacityEstimationService, and DTOs like FavoriteDTO and ErrorResponse are marked as Unutilized Abstraction even though they are actively used at runtime as part of the application infrastructure and API surface.

Because these classes are essential entry points, configuration components, and data transfer objects in a Spring Boot application, the reported Unutilized Abstraction smells will not be refactored away and are instead interpreted as limitations of the static analysis approach rather than actual design issues.

## Implementation Code Smells

### Complex Conditional

getParkingLocation | Complex Conditional
-- | --
getCurrentPrice | Complex Conditional
calculateDistance | Complex   Conditional
categorize | Complex Conditional
categorize | Complex   Conditional
categorize | Complex Conditional
estimateParkingCapacity | Complex   Conditional

Complex Conditional is an implementation smell that occurs when a conditional statement becomes overly complicated, for example due to deeply nested if/else blocks, long boolean expressions with many logical operators, or large switch statements. Such conditionals are hard to read, reason about, and test, and they are prone to errors when new cases are added or existing ones are modified. Typical refactorings include extracting parts of the condition into well-named methods, introducing guard clauses, or replacing complex branching with polymorphism or strategy objects where appropriate.



I