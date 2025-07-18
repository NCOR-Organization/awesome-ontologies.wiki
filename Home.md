## KNOWN SOURCES

"http://www.obofoundry.org/",  
"https://bioportal.bioontology.org/",   

"https://lov.linkeddata.es/dataset/lov/",

"https://datahub.io/",

"https://www.w3.org/TR/owl-guide/"

"https://www.ebi.ac.uk/ols4/downloads" (@KeilaiA find 6/23/25)

the wild wild web

## TOOLS

Python 3 with the BeautifulSoup module

LLMs for drafting the script

Use GitHub Releases for uploading >100MB files (Git Large File Storage is not free)

...


## GENERAL STRATEGY

....
target file extensions: .owl, .ttl, .rfd, .mowl , ...etc

APIs for respecting the servers' request limit and avoiding parsing too much HTML

If the source webpage claims to have N ontology files, and you got M files, check if N-M=0

Make sure to count the files behind paywalls or logins, which can be dealt separately

...
