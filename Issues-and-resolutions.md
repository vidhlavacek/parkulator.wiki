# Problems in code


### Getting initial data

The initial idea for obtaining data about parking in Rijeka was to fetch it from the internet using web scrapers or APIs where available. However, it turned out that scraping data from private parking providers’ websites is not legally permitted. For public parking (Rijeka Plus), a REST API is available. For now, we have addressed the lack of web scraping by creating a manually written JSON document that contains all the relevant data we need. The image below illustrates the data acquisition process.

<img width="703" height="216" alt="image" src="https://github.com/user-attachments/assets/b8f77a66-9bea-4be3-969a-c12a4ffb8f69" />

The next problem we encountered is that the Rijeka Plus REST API returns a JSON document in a format that does not suit our needs. In addition, the JSON sometimes contains contradictory data; for example, the price and working-hours arrays occasionally exclude each other or do not align logically.

# Problems in other (non-coding) activities

### Early team coordination issues

During the first two weeks of the project we had noticeable difficulties in aligning as a team.  
This was especially visible in the way we used GitHub: issues were created late or without clear descriptions, branches were not consistently linked to issues, and milestones were not used in a structured way.  

Because of this, some tasks were started without a shared understanding of priorities or responsibilities, and we occasionally lost track of who was doing what and by when.  
In retrospect, we started coding too quickly, before we had agreed on a simple workflow for issues, branches, and deadlines.  

These problems led us to explicitly define our GitHub processes (issue workflow, milestones, branching rules)  
As a result, our non-coding activities (planning, communication, tracking work) have become more organized, and we expect fewer misunderstandings in the next iterations of the project.