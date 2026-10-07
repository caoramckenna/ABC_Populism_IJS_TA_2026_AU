# ABC_Populism_IJS_TA_2026_AU
Repository of code for scrapers used to do a volume count of news coverage for Australia's main four political parties 
Code was made combining structures from Lede 2025 and Claude code. 

Each jupyter notebook accessed the section page for its respective political party on ABC news's website. 
Using playwright to navigate to the load more button and clicking. 
Once there were no more articles to load, TK 
I then used beautiful soup to parse the page. 
since I was just looking to do a volume count over time, I wasn't too woried about how exactly things were pulled
In future, I could use the subheadings to analyze the types of articles. 
Data was assessed in this google sheet here: https://docs.google.com/spreadsheets/d/1jwnkZ9uwaAf54lMS_q3_W4r0ncyniBflXhSEg7EtrGM/edit?gid=2113606107#gid=2113606107 

