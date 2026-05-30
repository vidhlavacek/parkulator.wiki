# Profiling

## CPU profiling

Hot Spots:
<img width="1648" height="336" alt="image" src="https://github.com/user-attachments/assets/d4581749-499c-48d4-b653-02b347321a8a" />


Call Tree:


<img width="655" height="724" alt="image" src="https://github.com/user-attachments/assets/15c3dba5-4663-4648-9fbb-4e6162586469" />

### Performance Analysis
Profiling (data from Hot Spots and Call Tree) shows that execution time is mainly spent on:
- `ParkingService.getFilteredParkings()`
- Multiple SQL queries - radius expansion loop
- Entity to DTO mapping - repeated per iteration
- Distance and availability calculations per entity
- `ParkingScoreService.score()` 
- JWT filter and logging overhead

### Main time consumers
- **JWT Filter (~87 ms)**  
  Runs on every request and includes token parsing, validation and Spring Security context setup.

- **getFilteredParkings (~52 ms)**  
  Main business logic including radius expansion, filtering and DTO mapping.

- **Database queries (~11 ms total, 16 executions)**  
  Caused by radius expansion logic which triggers multiple `executeQuery` calls.

- Business logic (scoring) has minimal impact on total CPU time.

#### Radius Expansion Loop

The current implementation:
- executes a query with an initial radius
- if no results are returned, the radius is increased
- the database query is repeated until parking is found or a maximum radius is reached

As a result, a single request can trigger multiple sequential SQL queries, which increases database load and overall request latency. This behavior is intentional as to ensure users always receive results without manually adjusting the search radius.

#### Entity to DTO Mapping Constraint
The current implementation maps `Parking` entities to `ParkingDTO` objects before applying all filters.

This is required because:
- the `price` field does not exist in the `Parking` entity
- price is dynamically calculated in `ParkingMapperService`
- the calculation depends on:
  - current time
  - day of the week
  - `ParkingPrice` rules stored in a separate table

As a result, price is a runtime-derived value and cannot be evaluated at the entity or database level.

### Optimization
- reducing SQL query count by optimizing the radius expansion strategy
     - increasing the step size between iterations or applying exponential radius growth instead of linear increments
- skip JWT processing for public endpoints earlier in the filter
- avoid repeated JWT parsing (reuse parsed claims)

## Memory profiling

Live Memory:
<img width="1378" height="861" alt="image" src="https://github.com/user-attachments/assets/59852461-4bd5-4752-930c-2a216bbe8334" />


### The largest memory consumers:
- `byte[]`
- `String`
- `Object[]`
- DTOs and collections created during filtering and mapping

#### Multiple List Copies
`getFilteredParkings()` creates multiple intermediate collections:

- Entities to DTOs
- DTOs to filtered DTOs
- DTOs to scored DTOs

Each step allocates new lists and array structures.

#### Radius Expansion Loop
The radius-expansion logic repeatedly increases search radius and executes multiple SQL queries.
This can result in dozens queries per request, each producing:
- new entity graphs
- new DTO objects
- additional collections

### Optimizations
- using stream filtering instead of manually building new lists
- using JPA Projections instead of DTO Mapping