# Problems in code

### Getting initial data
The initial idea for obtaining data about parking in Rijeka was to fetch it from the internet using web scrapers or public APIs where available. However, scraping data from private parking providers’ websites is either not allowed by their terms of use or legally unclear, so the project focuses only on officially published data sources. For public parking managed by Rijeka Plus, a REST API is available and is used as the primary dynamic data source. To compensate for missing or unsuitable information in external sources, we maintain a manually curated JSON document that contains the static parking metadata required by the application. The image below illustrates the overall data acquisition process.

<img width="703" height="216" alt="image" src="https://github.com/user-attachments/assets/b8f77a66-9bea-4be3-969a-c12a4ffb8f69" />

The next challenge was parsing the Rijeka Plus JSON response, which exhibits several issues:

- The `vrijeme_naplate` (working hours) and `cijena` (price) fields are sometimes contradictory or logically inconsistent for certain parking facilities.
- Street parking facilities are grouped into larger parking zones, while the application needs a separate record for each individual street or parking lot within a zone.
- The `live_status` field cannot be fully trusted and must be validated against the `last_update_date` and other fields.
- Some fields contain long natural-language descriptions that are difficult to interpret programmatically, for example:  
  _"U garaži KBC Sušak - radnim danom od 00 do 07 te od 19 do 24 sata, subotom od 00 do 07 sati te od 16 do 24 sata, nedjeljom, blagdanom i neradnim danom 00 do 24 sata."_

To solve these problems, the application separates the data acquisition into two services: a **Live Data Service** and a **Static Data Service**. The Live Data Service parses the Rijeka Plus JSON response and dynamically extracts all information that can be reliably normalized to the application’s data model. The Static Data Service reads a manually maintained JSON document that contains parking facilities not covered by Rijeka Plus, as well as entries that cannot be normalized automatically from the API response.

Both services are used during the initial data import and during periodic refresh operations. During a refresh, the Live Data Service updates real-time attributes (such as current availability) for parkings that support live data, while the Static Data Service provides the corresponding static metadata. Parking facilities for which the Live Data Service cannot produce a consistent representation are handled exclusively through the static JSON documents.

More about the implementation of **Live Data Service** : [Technical documentation](Technical%20documentation#live-parking-data-service)

### Parking estimation

One of the main design challenges in this project was deciding how parking occupancy should actually be estimated in practice. Since most parking lots do not provide live occupancy counters, the system had to rely on indirect signals instead of explicit ground-truth data. The question was not only how to detect whether a user was near a parking lot, but how to do it in a way that is technically realistic, reasonably accurate, and lightweight enough for a mobile application.

A purely real-time model was considered too noisy and too expensive for this use case. Constantly streaming location updates would produce a large amount of low-value data, introduce unnecessary battery usage on the client side, and still not guarantee that the backend could reliably distinguish actual parking behavior from ordinary traffic movement. A single GPS point is usually not enough to infer intent, so the system needed a model based on short movement patterns rather than isolated positions. 

The final solution was to split the problem into two simple layers. The frontend periodically collects a small movement sample made of two location readings, together with timestamps and accuracy, and sends that compact sample to the backend instead of streaming continuous telemetry. The backend then validates the sample, links it to the most likely parking, and stores only the processed result as a movement log. 

Occupancy estimation itself is handled separately through a scheduled backend process. Instead of reacting immediately to every incoming sample, the scheduler periodically reads recent logs from a defined time window and updates parking occupancy scores step by step. This makes the model easier to control, easier to explain, and much more suitable for gradual improvement, because ingestion and estimation are treated as two distinct responsibilities rather than one overloaded real-time pipeline. 

This approach gave the project a practical balance between simplicity and usefulness. The frontend remains lightweight, the backend receives only condensed movement data, and the occupancy model can evolve over time without changing the whole communication flow. In other words, the chosen architecture does not try to simulate perfect live tracking, but builds a stable estimation layer from periodic user movement signals. [cite:13][cite:16][cite:41]
# Problems in other (non-coding) activities

### Organization

At the beginning of the project, a significant part of the effort went into organization rather than pure coding. The team needed time to agree on how to use Git and GitHub in practice: which branching model to follow, how to name branches, when to open pull requests, and how to handle code reviews and merge conflicts. These things were not fully clear on day one, especially while everyone was still getting used to the tech stack and the project domain.

Because of that, progress was not always visible in the repository: some features stayed on local branches for too long, different solutions to the same problem appeared in parallel, and documentation often lagged behind the code. As the project moved forward, the team gradually established a shared workflow for issues, branches, and pull requests, and started treating the repository as the single source of truth. Once that discipline was in place, collaboration between backend, frontend, and documentation became more predictable, and coordination problems started to decrease.
