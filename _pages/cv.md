---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

## Academic Appointments

**Lecturer**, School of Information Engineering  
Beijing Institute of Graphic Communication (BIGC), Beijing, China  
September 2025 – Present

**Deputy Head**, Department of Information Security  
School of Information Engineering, BIGC  
January 2026 – Present


## Education

**Ph.D.**, Beijing University of Technology (BJUT), China  
2025  
Supervisor: Prof. Zhen Yang

**Visiting Ph.D. Student**, Singapore Management University (SMU), Singapore  
One-year doctoral research visit supported by the China Scholarship Council (CSC)  
Supervisor: Prof. Yuan Fang

**M.Eng.**, Beijing University of Technology (BJUT), China

**B.Eng.**, North University of China (NUC), China


## Research Interests

- Recommender Systems and Personalized Information Services
- Data Mining and User Preference Modeling
- Natural Language Processing and Large Language Models
- Graph Neural Networks and Hypergraph Learning
- Intelligent Publishing and Knowledge Recommendation


## Publications

A complete and updated list of my publications is available on my
[Publications page]({{ "/publications/" | relative_url }})
and [Google Scholar profile]({{ site.author.googlescholar }}).

{% if site.publication_category %}

  {% for category in site.publication_category %}

    {% assign category_key = category[0] %}

    {% assign category_publications = site.publications
        | where: "category", category_key
        | reverse %}

    {% assign category_count = category_publications | size %}

    {% if category_count > 0 %}

<h3>{{ category[1].title }}</h3>

      {% assign publications_by_year = category_publications
          | group_by: "pub_year"
          | sort: "name"
          | reverse %}

      {% for year in publications_by_year %}

        {% for post in year.items %}

          {% include publication-compact.html %}

        {% endfor %}

      {% endfor %}

    {% endif %}

  {% endfor %}

{% else %}

  {% assign publications_by_year = site.publications
      | group_by: "pub_year"
      | sort: "name"
      | reverse %}

  {% for year in publications_by_year %}

    {% for post in year.items %}

      {% include publication-compact.html %}

    {% endfor %}

  {% endfor %}

{% endif %}


## Research Grants and Projects

### Principal Investigator

**The Role of Artificial Intelligence in Future Book
Distribution and Dissemination**

- Host institution: Beijing Institute of Graphic Communication
- Role: Principal Investigator
- Project period: January 2027 – December 2027 (scheduled)
- Total funding: CNY 100,000

**Large Language Model-Enhanced Review-Based Recommendation**

- Funding program: New Faculty Research Support Program
- Host institution: Beijing Institute of Graphic Communication
- Role: Principal Investigator
- Grant No.: Ee202514
- Project period: November 2025 – December 2027
- Total funding: CNY 50,000

**Research on the Approaches and Pathways of Intelligent
Publishing in Supporting the Development of the National
Cultural Center**

- Host institution: Beijing Institute of Graphic Communication
- Role: Principal Investigator
- Grant No.: Ew202605
- Project period: June 2026 – July 2026
- Total funding: CNY 10,000


### Research Project Participation

- National Key Research and Development Program of China
- Beijing Municipal Key Research and Development Program
- Research project supported by the Ministry of Industry
  and Information Technology of China


## Teaching Experience

### Undergraduate Courses

**Computer Organization and Architecture**

- Beijing Institute of Graphic Communication
- 2025

**Database Principles and Applications**

- Beijing Institute of Graphic Communication
- 2026

### Graduate Courses

**Digital Image Processing**

- Beijing Institute of Graphic Communication


## Student Supervision

I supervise undergraduate and graduate students in research
areas including recommender systems, data mining, intelligent
publishing, and information security.

For further information about my current students, please visit
the [Students page]({{ "/students/" | relative_url }}).


## Academic Service

### Journal Reviewer

- Information Processing & Management
- Data & Knowledge Engineering
- Computers & Electrical Engineering


## Honors and Awards

- SIGCHI Gary Marsden Travel Award
- China Scholarship Council (CSC) Scholarship for
  Overseas Doctoral Research


## Technical Skills

**Programming Languages**

- Python
- C/C++
- SQL

**Research and Development**

- Machine Learning and Deep Learning
- Recommender System Development
- Graph Neural Networks
- Natural Language Processing
- Data Analysis and Experimental Evaluation


## Academic Profiles

- [Google Scholar]({{ site.author.googlescholar }})
- [ORCID](https://orcid.org/0000-0003-1632-1354)
- [GitHub](https://github.com/dianziliu)

---

*Last updated: {{ site.time | date: "%B %Y" }}*