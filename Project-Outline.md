# Welcome to the Florilegium wiki!

## Internal Team
Project Owner: Gita Yadav Responsible for: Project Vision and Criteria
Project Advisor: Peter Murray-Rust Responsible for: Strategy
Program Manager: Manny Faria Arruda Responsibilities: Planning, Coordination, and Tracking
[Role]: Intern B Responsibilities: [To Be Assigned] 1. Timely, complete and accurate logging of activities, methods, trial and error results, etc. 2. MORE 3. MORE
[Role]: Intern B Responsibilities: [To Be Assigned] 1. Timely, complete and accurate logging of activities, methods, trial and error results, etc. 2. MORE 3. MORE
## Goal: Mine the Corpus to end up with dictionaries and a related table connecting:
### Plant names
	Mentioned in the corpus?
 		In how many papers?
			How many times per paper?
	Which are mentioned alone (with no other plants) in papers
	Which are commonly mentioned together?
	Which plants are least mentioned?
### Chemical Constituents
	Mentioned in the corpus?
		In how many papers?
			How many times per paper?
	What plants do they co-occur with?
### Activities
	Biological
### Uses
	Agriculture, Medicine, Industrial, etc
### Article IDs
	DOIs and/or others
### wikidata IDs
	wherever possible
## Project Milestones
### Review the data provided
	What do we have ready to go?
	What do we have that needs reformatting
	What don't we have that we need
### Form a Strategy
	Related Table, and then...?
	Knowledge Graphs
	What can we confidently deduce from the data?
		eg. If 1 plant mentioned in 1 paper with many chemicals, we can assume that plant contains those chemicals
### In what form are the outputs?
## Resources
### Our Corpora
	https://archive.org/details/florilegium
	https://archive.org/download/florilegium
		chem_supplemental/
		chemical_reports/
		chemical_tsv_files/
		history/
		nipgr_reports/
		nipgr_tsv_files/
		plant_reports/
		plant_tsv_files/
		chemical_names_nigpr.txt
		florilegium.jpg
		florilegium_archive.torrent
		florilegium_files.xml
		florilegium_meta.sqlite
		florilegium_meta.xml
		florilegium_thumb.jpg
		nipgr_reports.zip (View Contents)
		nipgr_tsv_files.zip (View Contents)
		plant_names_nigpr.txt
		plant_names_tdu.txt
### Background Information
	Video: https://archive. org/details/multicasting?query=%22TDM+Today%22&sin=&sort=titleSorter
	The Original Corpus
		Index of 116 millions of science journals
		containing 83 billion document unigrams/tokens (exact words or phrases)
			1.8 billion unique unigrams
				May be lemmatized to make even more (ran, running, runs, etc) (Example: https://cst.dk/online/lemmatiser/uk/)
		We know how many times each word occurs in each document
## Challenges
### Chemicals Names
	They must be machine-detected: A) against a list we supply, or B) via Natural Language Processing (like spaCy, YAKE, and others)
### Plants are named weirdly
	There is a genus named "laser". That could be confused if not searched for in context with other terms related to plants
	Some plant names are also names for people. For example Manny's last name (Arruda) is the name of a plant.
	Plant names can include "L." (Linnaeus), " ssp." (sub-species), "var" (variety), and the names of the person that discovered them
### There are LOTS of them!
### Index Only
	We don't have the body text or tables of any of the articles
