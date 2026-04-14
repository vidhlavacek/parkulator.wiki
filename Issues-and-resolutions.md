# Problems in code


### Getting initial data

The initial idea for obtaining data about parking in Rijeka was to fetch it from the internet using web scrapers or APIs where available. However, it turned out that scraping data from private parking providers’ websites is not legally permitted. For public parking (Rijeka Plus), a REST API is available. For now, we have addressed the lack of web scraping by creating a manually written JSON document that contains all the relevant data we need. The image below illustrates the data acquisition process.

<img width="703" height="216" alt="image" src="https://github.com/user-attachments/assets/b8f77a66-9bea-4be3-969a-c12a4ffb8f69" />

The next problem we encountered is that the Rijeka Plus REST API returns a JSON document in a format that does not suit our needs. In addition, the JSON sometimes contains contradictory data; for example, the price and working-hours arrays occasionally exclude each other or do not align logically.

# Problems in other (non-coding) activities

### Early team coordination issues
