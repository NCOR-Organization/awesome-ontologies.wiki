## KNOWN SOURCES 
#### Ontology banks
"http://www.obofoundry.org/",  
"https://bioportal.bioontology.org/",   
"https://lov.linkeddata.es/dataset/lov/",

"https://datahub.io/",

"https://www.w3.org/TR/owl-guide/"

"https://www.ebi.ac.uk/ols4/downloads" (@KeilaiA find 6/23/25)
#### Outer reach
"https://github.com"

the wild wild web


## TOOLS

Python 3 with libraries like: BeautifulSoup, Scrapy, Selenium

LLMs for drafting the script and other suggestions

Use GitHub Releases for uploading >100MB files (Git Large File Storage is not free)

target ontology file extensions: .owl, .ttl, .rfd, .mowl , ...etc



## GENERAL STRATEGY

1. Discover and list all websites in which ontologies files are publicly stored, i.e. ontology banks, besides the generic www. (LLMs can help);
2. Declare to theteam you are scraping the selected ontology bank(s);
3. Pick an ontology bank and check its database metadata: how many ontology files, their types, if logic is required, etc;
4. *Inspect* in some webpages the ontology bank's HTML+CSS+JavaScript source code to understand where the files are located. (LLMs can help);
5. Generate a script that collect all ontologies in the selected ontology bank. (LLMs can help);
6. Test the script to a portion of the ontology bank and see all *requirements* are met;
7. Run the script with your favorite IDE (using a virtual machine is recommended);
8. Zip the folder of the ontology files;
9. Upload the two web scraping outputs (folder and report) as a Github release in the NCOR Awesome Ontologies repo, adding the the script you used in the comment, plus other considerations.
10. Declare to the team you completed the task and be ready for reviews or to redo something;
11. Rinse and repeat for all ontology banks;
12. Find a strategy for dealing with the ontology files in the outer reach (github, or other www).

