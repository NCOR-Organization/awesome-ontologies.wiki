             `disclaimer: help improving this Wiki by modifying this .md file!`

## KNOWN SOURCES 
#### Ontology banks

| Website                              | Status           | Declared ont. files | Login for download | API | robots.txt | Note | Assignee |
| ------------------------------------ | ---------------- | ------------------- | ------------------ | --- | ---------- | ---- | -------- |
| http://www.obofoundry.org/           | reviewing (Fede) |                     |    no              |     |            |      | Greg     |
| https://bioportal.bioontology.org/   |                  |                     |                    |     |            |      |          |
| https://www.ebi.ac.uk/ols4/downloads |                  |                     |    no                |https://www.ebi.ac.uk/ols4/api/ontologies/{ontology_id}/downloads     |            |      | Fede     |
|                                      |                  |                     |                    |     |            |      |          |
|                                      |                  |                     |                    |     |            |      |          |
|                                      |                  |                     |                    |     |            |      |          |
|                                      |                  |                     |                    |     |            |      |          |


- [Rev] "http://www.obofoundry.org/"   (Greg)    
- [ ] "https://bioportal.bioontology.org/"
- [ ] "https://www.ebi.ac.uk/ols4/downloads" (@KeilaiA find 6/23/25) (API confirmed) (Fede)
- [ ] "https://lov.linkeddata.es/dataset/lov/" (API confirmed)    (Rob)
- [Rev] "https://www.w3.org/"  (check TR (Technical Reports) and ns (namespace) directories)    (Sam)
- [ ] "https://schema.org/docs/full.html"
- [ ] "https://datahub.io/",       
- [ ] "https://lod-cloud.net/"
- [ ] "http://www.oeg-upm.net/"
- [ ] "https://www.freebase.com/"  (legacy site from Google)
- [ ] https://agroportal.lirmm.fr/
- [ ] http://www.ecitations.net/    
...else?
 
#### Outer reach

- [ ] "https://github.com"
- [ ] "https://bitbucket.com/"
- [ ] "https://gitlab.com/"
- [ ] "https://www.researchgate.net/"  (often require logins and have complex, dynamic pages)
- [ ] "https://www.academia.edu/"  (ditto)
- [ ] the wild wild web



## TOOLS

Python 3 with libraries like: BeautifulSoup, Scrapy, Selenium, request , urllib3,  lxml, curl_cffi, NOdriver, Playwright,  crawl4ai   

LLMs for drafting the script and other suggestions (Claude is very good)

Use GitHub Releases for uploading >100MB files (Git Large File Storage is not free)



## GENERAL STRATEGY

1. Discover and list all websites in which ontologies files are publicly stored, i.e. ontology banks, besides the generic www. (LLMs can help);
2. Declare to the team you are scraping the selected ontology bank(s); 
3. Pick an ontology bank and check its database metadata: how many ontology files, their types, if logic is required, etc;
4. *Inspect* in some webpages the ontology bank's HTML+CSS+JavaScript source code to understand where the files are located. (suggestions: do a sitemap.xml, robots.txt and API Documentation check of the chosen source) . (LLMs can help);
5. Generate a script that collect all ontologies in the selected ontology bank. (LLMs can help);
6. Test the script to a portion of the ontology bank and see all *requirements* are met;
7. Run the script with your favorite IDE (using a virtual environment is recommended);
8. Zip the folder of the ontology files;
9. Upload the two web scraping outputs (folder and report) as a Github release in the NCOR Awesome Ontologies repo, with the Source you harvested as title, and adding the the script you used in the comment, plus other considerations.
10. Declare to the team you completed the task and be ready for reviews or to redo something;
11. Rinse and repeat for all ontology banks;
12. Find a strategy for dealing with the ontology files in the outer reach (github, or other www).


## *Requirements* for the script:
- Web crawling phase: model the script after the inspected webpage you want to scrape (use HTML tags as hints, declare the file extensions etc);
- Data extraction phase: Target the possible ontology file extensions: .owl, .ttl, .rdf, .n3 , .jsonld  ,  .rdf/xml , .obo , .schacl , .xsd (else?) ;
- Save the file with its original name, do not modify it;
- Mind if you can generalize the web scraping method to all webpages of the ontology bank;
- Avoid downloading duplicates from the same ontology bank, but do not worry about duplicates across different ontology banks;
- Limit the requests to the ontology bank in order not to overburden the server or being blocked. Check the website robots.txt for more info, maybe use the robotparser library);
- Use APIs, if available;
- Compare within the script the number N of files you are downloading, with the M declared by the ontology bank (ideally M-N=0);
- If an ontology file is present in the page, but could not be downloaded, bookmark the page for later manual investigation (maybe discover what was the problem; maybe add automatic message of of HTTP errors (404, 503, etc.), timeouts, and malformed HTML etc);
- If multiple versions of the same ontology are available in the same ontology bank, download the latest one.
- Not needed: constant feed of ontology files from the ontology bank when a new version is uploaded;
- The outputs of the scraping should be two: a folder of the retrieved ontology files, and a csv report about each ontology file;
- The report should make clear the provenance of the files with: filename, http provenance, PURL, time of download, missing,  file extension, URI or owl:versionIRI ;
- Not needed: processing the scraped files or creating a database with them.



 