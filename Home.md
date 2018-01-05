# VittaP wiki

Webový rezervačný systém pilatesového študia je naprogramovaný v jazyku Java využitím frameworku Spring a ZK framework. Systém kombinuje MVC a MVVM dizaj pattern. 

## Technológie

### Frontend vrstva

* ZK framework

### Backend vrstva

* Spring Data Jpa
* Spring Boot
* Hibernate

### Perszistentná vrstva

* Postgresql produkčné a stage prostredie
* H2 develop prostredie

## Continue integration
Využíva sa pipeline aplikačného cloudu Heroku.

## Hosting stage a produkcie
[Deployment](https://github.com/morientes26/vittap/wiki/Deployment) sa vykonáva na platformu Heroku Application cloudu, na ktorom je hosting aj databáza.
Aplikačný cloud ponúka široké spektrum škalovania aplikácie, ako aj zálohy databázy a monitoring.
 