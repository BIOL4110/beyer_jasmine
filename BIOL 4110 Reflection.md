**End-of-Course Self-Reflection** (word count \= 1223\)

**1\. Where you started and where you are now**

At the beginning of the course, I was somewhat comfortable working with data and writing code in R. In previous courses such as STAT\*2230 and BIOL\*3010 I had been introduced to coding basics and given the opportunity to apply that knowledge to my assignments throughout the semester. Prior to this course I knew how to install packages, load datasets, store values in variables, create vectors, summarize data and make simple tables and plots, as well as a few other simple functions. One specific task I could not do yet was data wrangling with dplyr. However, through the in-class lectures and worksheets, I was able to learn how to use the five core dplyr verbs: select(), filter(), arrange(), mutate(), summarise(), in conjunction with group\_by() and across(). I can now keep only the columns I need, filter rows by specific conditions, sort data into a chosen order, and create new variables. From this I also learned how to calculate summaries for different groups across several columns at once. 

\`\`\`r

df2 \<- tibble(ID \= 2:4,

              Age \= c("20", "50", "31"))

combined\_df \<- left\_join(df1, df2, by \= c("id" \= "ID"))

combined\_df\_right \<- right\_join(df1, df2, by \= c("id" \= "ID"))

inner\_join \<- inner\_join(df1, df2, by \= c("id" \= "ID"))

full\_join \<- full\_join(df1, df2, by \= c("id" \= "ID"))

semi\_join \<- semi\_join(df1, df2, by \= c("id" \= "ID"))

anti\_join \<- anti\_join(df1, df2, by \= c("id" \= "ID"))

long\_data \<- bind\_rows(df1, df2)

wide\_data \<- bind\_cols(df1, df2)

\`\`\`

**2\. Building confidence**

When I first started my journey using RStudio, seeing red error text or not having my code run properly was extremely frustrating, especially as the issue often contained a simple fix. I repeatedly ran into spelling typos, unloaded packages, unexpected symbols or incorrect file paths. However, as my confidence in my ability to navigate the software grew, I learned how to troubleshoot them. One moment when my confidence took a hit was when I had to connect my GitHub repository to RStudio and figure out how to make commits properly, as this process required specific steps that were tricky to navigate at times. I didn't initially realize that editing the repository directly on GitHub, without pulling the changes through RStudio, would cause problems of which I struggled to fix. However, Joey’s live sessions and guidance, as well as help from the TAs allowed me to develop my skills and knowledge. Once I understood the process, I found it quite simple and straightforward. I was even able to help classmates set up their repositories and upload their worksheets properly, which boosted my confidence. I still have plenty of room to grow my coding abilities and know I have much more to learn, but this course has helped me realize that coding isn't as daunting as it first feels. What still intimidates me is knowing what to do for studies or assignments without the prior guidance of an instructor or step-by-step instructions in a worksheet. It is one thing to follow a process, but another to decide for myself where to start and exactly which steps to take. 

**3\. A time you got stuck**

A specific moment when I got stuck was working on worksheet three, where we had to find and fix what was wrong with a piece of code. I found this difficult because I did not yet have the instincts to spot the problem, especially with ggplot, as it can be quite complex and specific. I had only made simple ones in the past that had followed a strict formula, so in the moment it felt foreign and a bit discouraging as I did not know where to begin. Often, my first step would be to talk with my classmates to see if they could help or were running into the same issue, and if we were still stuck, then we would then go ask a TA together for assistance. In this situation, the TA was able to guide us through the question and assist in making it more approachable. The cheat sheets provided by Joey were also very useful for quickly seeing under which function to use in which context. My second step in problem solving would be to do a quick google search and check whether others had posted about similar problems on forums such as reddit, Stack Overflow, or the R project website. Finally, if none of the previous examples were helpful, I would use artificial intelligence tools such as Chat GPT or Claude for to help work through problems or confusion. Next time that I get stuck, I will follow the same steps I highlighted above. I will start by directly asking others, if that does not solve it, I will search within online resources, and if all else fails, I will use AI as a last resort. 

**4\. Thinking like an ecological data scientist**

One idea from the course that changed how I think about ecological data is that combining tables in R should be done with joins using a reproducible code, rather than by copying and pasting data by hand. Joey demonstrated how this was done in one of our in-class live coding sessions, and it made me realize how taking an hour to learn something can make your coding significantly more efficient and consistent. She taught us how to use the join functions (left\_join, right\_join, inner\_join, full\_join, semi\_join, anti\_join) to match rows, check bound columns and fill in missing data with “NA” when applicable. Prior to this course, I typically would have brushed over blank cells or NA values, however, I now see them as information about how the data was collected or combined. I also realized that they are important to account for in analysis, and are common in an ecological research context as real datasets are almost never complete. During data collection mistakes can occur, traps can be moved or damaged, measurements lost or incorrect and information from several sources may be combined into one. We faced this issue head on while working on our group data analysis, as we discovered that a significant number of our juvenile specimens lacked measurements on AVONET, reducing our usable population size. One example of where this could go wrong is using bind\_cols to combine two tibbles by position rather than value in a table, resulting in mismatched rows. In an ecological context this could mean that a temperature value is incorrectly assigned to a species count, therefore, using one of the join functions could make this issue apparent. 

**5\. Looking ahead**

I expect the skills that I have learned throughout this course to become extremely useful in my future work. They have already helped me better understand one of my other R-based courses this semester, BIOL\*4150, so I am confident that I can apply this knowledge even further. I hope to pursue a masters degree in ecological or animal sciences, possibly focusing on population dynamics, disease or medicine. Under this scenario, I would collect field data myself, through tracking animals across sites or seasons. From there I could ask how an animal's habitat and range changes throughout its lifespan as well as over generations within a population. I can answer my question as I now know how to import and clean data, handle missing values, wrangle it with dplyr, combine tables and make plots. Knowing that I now have the skills to succeed in this field of work is comforting and gives me a new level of confidence. My goal by the end of Summer 2027 is to be able to estimate animal home ranges and analyze habitat selection using spatial packages in R, using my own data collected in the field. In order to continue building my confidence after this course, I will practice coding in R regularly and volunteer to assist professors, coworkers, or classmates with their research analyses. I hope to keep challenging myself and continue learning from my mistakes. 

AI Declaration Statement: no generative AI was used to create this reflection.

