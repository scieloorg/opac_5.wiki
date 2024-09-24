_Translation: Lilian Calò, 04-Mar-2024_
Update: Development team, 24-Set-2024

Back to the [Table of Contents](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)

The Site and Upload applications are part of the [SciELO methodological platform renewal project 2023-2025](https://docs.google.com/document/d/1AxBrYairqbRh3_AO6NSaH1su1UapxExb6FQWX33_sco/edit#heading=h.caeye0gfi8qx).

<img width="600"  alt="Mind map of the applications and modules of the new platform" src="https://github.com/scieloorg/opac_5/assets/505143/5f10fdbf-135c-4e6c-b188-6d49213c26d6">

Figure 1. Applications and modules of the new platform

<img height="600" alt="Mind map or the technologies adopted by the new platform" src="https://github.com/scieloorg/opac_5/assets/505143/41e47758-a90c-4039-a5d9-9122c553ede2">

Figure 2. Technologies adopted by the new platform 


## SciELO website
The SciELO OPAC application uses the following technologies:

Code repository: https://github.com/scieloorg/opac_5


### Web Interface 
A web interface developed using Python, HTML, Javascript and CSS, we are using a framework in Python called Flask, more information about this framework is available at https://flask.palletsprojects.com/en/3.0.x/ 

### Database

The database used is a non-relational database called MongoDB (https://www.mongodb.com/). Its main characteristic is that it is documental, storing data in a JSON structure, so there are no relational restrictions as there are with relational databases.


## Upload application
System to support the workflow of migration, entry, publication of articles on the quality control website and the public website.

Code repository: https://github.com/scieloorg/scms-upload


Back to the [Table of Contents](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)
