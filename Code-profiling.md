# Profiling

## CPU profiling

### Performance Analysis
Profiling (data from Hot Spots and Call Tree) shows that execution time is mainly spent on:
- `ParkingService.getFilteredParkings()`
- Multiple SQL queries - radius expansion loop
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

As a result, a single request can trigger multiple SQL queries in a row, which increases database load and overall request latency. This is intentional as to ensure users always receive results without manually adjusting the search radius.

### Optimization
- reducing SQL query count by optimizing the radius expansion strategy
     - applying exponential radius growth instead of linear increments
- skip JWT processing for public endpoints earlier in the filter
- avoid repeated JWT parsing (reuse parsed claims)

### Hot Spots:
#### Before optimization:
<img width="1648" height="336" alt="image" src="https://github.com/user-attachments/assets/d4581749-499c-48d4-b653-02b347321a8a" />

#### After optimization:
<img width="1515" height="463" alt="image" src="https://github.com/user-attachments/assets/309a22cf-bcf0-4a95-bf8d-c1493b681916" />

### Call Tree:
#### Before optimization:
<img width="655" height="282" alt="Screenshot 2026-05-30 222232" src="https://github.com/user-attachments/assets/9947c70a-dc8f-4fd4-b1b1-de20e60f1373" />

#### After optimization:
<img width="1019" height="315" alt="image" src="https://github.com/user-attachments/assets/80289824-e408-4a88-bff6-248490a4f178" />

- After optimization, execution time was reduced by ~50% (from 127 ms to 63 ms) due to fewer database queries and improved JWT processing efficiency.


## Memory profiling

### The largest memory consumers:
- `byte[]`
- `String`
- `Object[]`
- DTOs and collections created during filtering and mapping

#### Multiple List Copies
`getFilteredParkings()` creates multiple collections:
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

### Optimization
- using stream filtering instead of manually building new lists

### Live memory - all objects
#### Before optimization:
<img width="1378" height="861" alt="image" src="https://github.com/user-attachments/assets/59852461-4bd5-4752-930c-2a216bbe8334" />

#### After optimization:
<img width="1373" height="666" alt="Screenshot 2026-05-30 235339" src="https://github.com/user-attachments/assets/46a64b9b-077e-4633-ac79-58440e2b3d65" />

- The optimization reduced the overall number of object allocations and collections by minimizing the creation of objects such as byte[], String and Object[].
