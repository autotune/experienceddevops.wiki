# What is DevOps? 

DevOps, to put simply, is the collaboration between dev and ops to prevent knowledge hoarding and silos. In The Phoenix Project, one part of the story talks about Brent, a lead engineer who knows everything about the company and internal processes. On the one hand, we have ourselves a hero, someone who can jump in and fix any issues that arise. On the other hand, we have a bottle neck, someone who becomes irreplaceable and reduces high availability in a knowledge sharing sense. One of the goals of DevOps is to share and spread knowledge via company wiki or other documentation, make it so developers and other SREs alike can think for themselves. 

# What is SRE? 

Site Reliability Engineering is the practice of treating operations as a software problem. SREs should be able to do a good majority of what is outlined in [this post](https://old.reddit.com/r/ExperiencedDevOps/comments/veashu/devops_engineer_skills_matrix_what_do_you_think/). https://roadmap.sh/devops also has a very good overview of what tools you need to know in order to be successful as a SRE. 

## SLIs, SLOs, and SLAs: what are they? 

https://www.datadoghq.com/blog/establishing-service-level-objectives/#who-do-service-level-objectives-matter-to
https://sre.google/sre-book/service-level-objectives/

Service Level Indicators: what you plan to measure. Things like 404 error messages, 200 OK messages, 503 messages, etc. 

Service Level Objectives: "The webpage should be responsive, the webpage should be responsive according to edge geo location of the user (i.e. availability zones), the correct data should be returned when a user searches for it." 

Service Level Agreements: "what do we give our users should we fail to meet our SLOs? 
 