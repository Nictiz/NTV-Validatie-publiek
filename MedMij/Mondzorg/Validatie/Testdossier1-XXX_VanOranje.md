# Testdossier1-XXX_VanOranje

Bron: [MedMij R4 DentalCare IG — versie 1.0.0-rc.2](https://simplifier.net/guide/medmij-r4-dentalcare-ig/Home/Test-Material/Test-material-scenario-1?version=1.0.0-rc.2)

[1. MedMij Core: ASA-score 1.0.0-rc3](#1-medmij-core-asa-score)<br>
[2. MedMij Core: Contact 1.0.0-rc3](#2-medmij-core-contact)<br>
[2.1 Encounter: 20-05-2026](#21-encounter-20-05-2026)<br>
[2.2 Encounter: 20-05-2025](#22-encounter-20-05-2025)<br>
[3. MedMij Core: Patiënt 1.0.0-rc.3](#3-medmij-core-patiënt)<br>
[3.1 Patiënt: Erik van Oranje](#31-patiënt-erik-van-oranje)<br>
[3.2 Contactpersoon: Leo Jansen](#32-contactpersoon-leo-jansen)<br>
[4. MedMij Core: Betaler 1.0.0-rc3](#4-medmij-core-betaler)<br>
[4.1 Payer: Erik van Oranje](#41-payer-erik-van-oranje)<br>
[4.2 Payer: Zorgkantoor Noorderlicht](#42-payer-zorgkantoor-noorderlicht)<br>
[5. MedMij Core: Behandeldoel 1.0.0-rc3](#5-medmij-core-behandeldoel)<br>
[5.1 Treatment Objective: Gingivitis/tandvleesontsteking behandelen](#51-treatment-objective-gingivitistandvleesontsteking-behandelen)<br>
[5.2 Treatment Objective: Cariës rechterbovenkies restaureren](#52-treatment-objective-cariës-rechterbovenkies-restaureren)<br>
[6. MedMij Core: Health Professional 1.0.0-rc.3 (referentiedata)](#6-medmij-core-health-professional-referentiedata)<br>
[6.1 Health Professional: A.B.D.O. de Koning](#61-health-professional-abdo-de-koning)<br>
[6.2 Health Professional: S. Vermeer](#62-health-professional-s-vermeer)<br>
[7. MedMij Core: Healthcare Provider 1.0.0-rc.3 (referentiedata)](#7-medmij-core-healthcare-provider-referentiedata)<br>
[7.1 Healthcare Provider: Mondzorgcentrum Lindenhof](#71-healthcare-provider-mondzorgcentrum-lindenhof)<br>
[7.2 Healthcare Provider: Praktijklocatie Lindenhof](#72-healthcare-provider-praktijklocatie-lindenhof)<br>
[8. Verzamelen Mondzorg: Cariësrisico 1.0.0-rc2](#8-verzamelen-mondzorg-cariësrisico)<br>
[9. Verzamelen Mondzorg: Dental Fitness 1.0.0-rc2](#9-verzamelen-mondzorg-dental-fitness)<br>
[10. Verzamelen Mondzorg: Mondhygiëne 1.0.0-rc2](#10-verzamelen-mondzorg-mondhygiëne)<br>
[11. Verzamelen Mondzorg: Parafunctionele activiteit 1.0.0-rc2](#11-verzamelen-mondzorg-parafunctionele-activiteit)<br>
[12. Verzamelen Mondzorg: Periodieke Parodontale Screening-score 1.0.0-rc2](#12-verzamelen-mondzorg-periodieke-parodontale-screening-score)<br>
[13. Verzamelen Mondzorg: Verrichting 1.0.0-rc2](#13-verzamelen-mondzorg-verrichting)

## 1. MedMij Core: ASA-score

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|bdabb6dc-a6be-4124-85c5-49bd385a9868 (in identifier system '<https://mondzorgcentrum-lindenhof.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Mondzorgcentrum Lindenhof|M (OrganizationName, Health Provider)|M|
|EffectiveDateTime|03-06-2025 09:05|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ASAScoreValue|ASA-score 1 (code '413495001' from code system 'SNOMED CT')|M|M|
|Performer|A.B.D.O. de Koning, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Geen relevante gezondheidsveranderingen sinds vorige keuring; patiënt is inzetbaar, geen medicatie of allergieën.|M|M|

[Terug naar boven](#testdossier1-xxx_vanoranje)

## 2. MedMij Core: Contact

### 2.1 Encounter: 20-05-2026

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|3fd0d3e1-960d-4a05-8ab5-76adbc1ecdce (in identifier system '<https://mondzorgcentrum-lindenhof.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Mondzorgcentrum Lindenhof|M (OrganizationName, Health Provider)|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ContactType|Anders (code 'OTH' from code system 'NullFlavor'): Tandarts Periodiek Preventief Onderzoek|M|M|
|ContactWith|A.B.D.O. de Koning, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Location|Praktijklocatie Lindenhof|M (OrganizationName, Health Provider)|M|
|StartDateTime|20-05-2026 10:00|M|M|
|EndDateTime|20-05-2026 11:00|M|M|
|ContactReason - Problem||S|M|
|ContactReason - Procedure||S|M|
|ContactReason - DeviatingResult|Vorige orthopantomogram (röntgenfoto) was in 2025|S|M|
|ContactReason - CommentContactReason|Jaarlijkse periodiek preventief onderzoek|M|M|
|Origin||-|M|
|Destination||-|M|

### 2.2 Encounter: 20-05-2025

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|2ffbc4f2-95e8-4b98-a803-34386f4595e9 (in identifier system '<https://mondzorgcentrum-lindenhof.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Mondzorgcentrum Lindenhof|S (NameInformation & Speciality, Health Professional)|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ContactType|Anders (code 'OTH' from code system 'NullFlavor'): Tandarts Periodiek Preventief Onderzoek|M|M|
|ContactWith|A.B.D.O. de Koning, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Location|Praktijklocatie Lindenhof|M  (OrganizationName, Health Provider)|M|
|StartDateTime|20-05-2025 10:00|M|M|
|EndDateTime|20-05-2025 11:00|M|M|
|ContactReason - Problem|Cariës rechterbovenkies|S|M|
|ContactReason - Procedure||S|M|
|ContactReason - DeviatingResult||S|M|
|ContactReason - CommentContactReason|Periodiek preventief onderzoek: cariës rechterbovenkies vastgesteld; restauratie gepland. Tevens gingivitis bij slechte mondhygiëne.|M|M|
|Origin|Eigen woonomgeving (code '264362003' from code system 'SNOMED CT')|-|M|
|Destination||-|M|

[Terug naar boven](#testdossier1-xxx_vanoranje)

## 3. MedMij Core: Patiënt

### 3.1 Patiënt: Erik van Oranje

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|Name Information - FirstNames|Erik|M|M|
|Name Information - Initials||M|M|
|Name Information - GivenName|Erik|M|M|
|Name Information - NameUsage|Eigen geslachtsnaam (code 'NL1' from code system 'NaamGebruik')|M|M|
|Name Information - LastName - Prefix|van|M|M|
|Name Information - LastName - LastName|Oranje|M|M|
|Name Information - LastNamePartner - PartnerPrefix||M|M|
|Name Information - LastNamePartner - PartnerLastName||M|M|
|Name Information - Titles||M|M|
|Address Information - Street|De Doerak|-|M|
|Address Information - HouseNumber|57|-|M|
|Address Information - HouseNumberLetter|A|-|M|
|Address Information - HouseNumberAddition||-|M|
|Address Information - HouseNumberIndication||-|M|
|Address Information - Postcode|6123 PP|-|M|
|Address Information - PlaceOfResidence|Montferland|-|M|
|Address Information - Municipality||-|M|
|Address Information - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|Address Information - AdditionalInformation||-|M|
|Address Information - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|-|M|
|Contact Information - TelephoneNumbers - TelephoneNumber|+31612345600|M|M|
|Contact Information - TelephoneNumbers - TelecomType|Mobiel telefoonnummer (code 'MC' from code system 'AddressUse')|M|M|
|Contact Information - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|M|M|
|Contact Information - TelephoneNumbers - Comment||M|M|
|Contact Information - EmailAddresses - EmailAddress|<erikvanoranje@test.com>|M|M|
|Contact Information - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|M|M|
|PatientIdentificationNumber|999998286 (in identifier system 'Burgerservicenummer')|M|M|
|DateOfBirth|02-08-1991|M|M|
|Gender|Man (code 'M' from code system 'AdministrativeGender')|-|M|
|MultipleBirthIndicator||-|M|
|DeathIndicator|Nee|-|M|
|DateOfDeath||-|M|

### 3.2 Contactpersoon: Leo Jansen

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|Name Information - FirstNames|Leo|M|M|
|Name Information - Initials||M|M|
|Name Information - GivenName||M|M|
|Name Information - NameUsage|Eigen geslachtsnaam gevolgd door geslachtsnaam partner (code 'NL4' from code system 'NaamGebruik')|M|M|
|Name Information - LastName - Prefix||M|M|
|Name Information - LastName - LastName|Jansen|M|M|
|Name Information - LastNamePartner - PartnerPrefix|van der|M|M|
|Name Information - LastNamePartner - PartnerLastName|Heide|M|M|
|Name Information - Titles|MSc|M|M|
|Address Information - Street|Kerkstraat|-|M|
|Address Information - HouseNumber|12|-|M|
|Address Information - HouseNumberLetter|B|-|M|
|Address Information - HouseNumberAddition||-|M|
|Address Information - HouseNumberIndication|Bij (code 'by' from code system 'AanduidingBijHuisnummer')|-|M|
|Address Information - Postcode|6942 AB|-|M|
|Address Information - PlaceOfResidence|Didam|-|M|
|Address Information - Municipality|Montferland|-|M|
|Address Information - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|Address Information - AdditionalInformation|boven de bakkerij|-|M|
|Address Information - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|-|M|
|Contact Information - TelephoneNumbers - TelephoneNumber|+31612345611|M|M|
|Contact Information - TelephoneNumbers - TelecomType|Mobiel telefoonnummer (code 'MC' from code system 'AddressUse')|M|M|
|Contact Information - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|M|M|
|Contact Information - TelephoneNumbers - Comment|Bereikbaar op werkdagen tussen 9.00 en 17.00 uur|M|M|
|Contact Information - EmailAddresses - EmailAddress|<leojansen@test.com>|M|M|
|Contact Information - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|M|M|
|Role|Eerste relatie/contactpersoon (code '01' from code system 'COD472-VEKT')-|-|M|
|Role|Mantelzorger (code '100001' from code system 'ExtraRolcodes')|-|M|
|Relationship||-|M|

[Terug naar boven](#testdossier1-xxx_vanoranje)

## 4. MedMij Core: Betaler

### 4.1 Payer: Erik van Oranje

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|95f5850e-1bfd-4aad-b6dc-45beee67f185 (in identifier system '<https://mondzorgcentrum-lindenhof.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|PayerPerson - PayerName|Erik van Oranje|M|M|
|PayerPerson - BankInformation - BankName|ING|M|M|
|PayerPerson - BankInformation - BankCode|INGBNL2A|M|M|
|PayerPerson - BankInformation - AccountNumber|NL85INGB0001234567|M|M|
|InsuranceCompany - Insurance - StartDateTime||*Zie 4.2*|M|
|InsuranceCompany - Insurance - EndDateTime||*Zie 4.2*|M|
|InsuranceCompany - Insurance - InsuranceType||*Zie 4.2*|M|
|InsuranceCompany - IdentificationNumber||*Zie 4.2*|M|
|InsuranceCompany - OrganizationName||*Zie 4.2*|M|
|InsuranceCompany - InsurantNumber||*Zie 4.2*|M|
|AddressInformation - Street|De Doerak|M|M|
|AddressInformation - HouseNumber|57|M|M|
|AddressInformation - HouseNumberLetter|A|M|M|
|AddressInformation - HouseNumberAddition||M|M|
|AddressInformation - HouseNumberIndication||M|M|
|AddressInformation - Postcode|6123 PP|M|M|
|AddressInformation - PlaceOfResidence|Montferland|M|M|
|AddressInformation - Municipality||M|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|M|M|
|AddressInformation - AdditionalInformation||M|M|
|AddressInformation - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31612345600|M|M|
|ContactInformation - TelephoneNumbers - TelecomType|Mobiel telefoonnummer (code 'MC' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - Comment||M|M|
|ContactInformation - EmailAddresses - EmailAddress|<erikvanoranje@test.com>|M|M|
|ContactInformation - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|M|M|

### 4.2 Payer: Zorgkantoor Noorderlicht

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|b60e42e2-e133-4528-873c-292f0bb29093 (in identifier system '<https://mondzorgcentrum-lindenhof.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|PayerPerson - PayerName||*Zie 4.1*|M|
|PayerPerson - BankInformation - BankName||*Zie 4.1*|M|
|PayerPerson - BankInformation - BankCode||*Zie 4.1*|M|
|PayerPerson - BankInformation - AccountNumber||*Zie 4.1*|M|
|InsuranceCompany - Insurance - StartDateTime|01-01-2025|M|M|
|InsuranceCompany - Insurance - EndDateTime|01-01-2026|M|M|
|InsuranceCompany - Insurance - InsuranceType|Basis (code 'B' from code system 'Verzekeringssoort')|M|M|
|InsuranceCompany - IdentificationNumber|9901 (in identifier system 'UZOVI')|M|M|
|InsuranceCompany - OrganizationName|Zorgkantoor Noorderlicht|M|M|
|InsuranceCompany - InsurantNumber|12345678|M|M|
|AddressInformation - Street|Kadeweg|M|M|
|AddressInformation - HouseNumber|22|M|M|
|AddressInformation - HouseNumberLetter||M|M|
|AddressInformation - HouseNumberAddition||M|M|
|AddressInformation - HouseNumberIndication||M|M|
|AddressInformation - Postcode|9994 XX|M|M|
|AddressInformation - PlaceOfResidence|Harlingen|M|M|
|AddressInformation - Municipality||M|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|M|M|
|AddressInformation - AdditionalInformation||M|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|0501234567|M|M|
|ContactInformation - TelephoneNumbers - TelecomType||M|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - Comment||M|M|
|ContactInformation - EmailAddresses - EmailAddress||M|M|
|ContactInformation - EmailAddresses - EmailAddressType||M|M|

[Terug naar boven](#testdossier1-xxx_vanoranje)

## 5. MedMij Core: Behandeldoel

### 5.1 Treatment Objective: Gingivitis/tandvleesontsteking behandelen

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|b9239217-7b5b-465b-a550-c3cabceb7983 (in identifier system '<https://mondzorgcentrum-lindenhof.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Mondzorgcentrum Lindenhof|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|20-05-2025|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen'), Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|-|M|
|DesiredHealthcareResult|Gingivitis/tandvleesontsteking behandelen|M|M|
|DesiredHealthCondition - StatusName||M|M|
|DesiredHealthCondition - StatusValue||M|M|
|DesiredHealthCondition - StatusDate||M|M|
|DesiredHealthCondition - Comment||M|M|
|DesiredHealthCondition - MedicalDevice||C|M|
|Problem||S|M|
|Priority|Hoge prioriteit (code 'high-priority' from code system 'GoalPriority')|C|M|

### 5.2 Treatment Objective: Cariës rechterbovenkies restaureren

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|ff0bf74b-fb91-4054-acdc-4359df96036f (in identifier system '<https://mondzorgcentrum-lindenhof.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Mondzorgcentrum Lindenhof|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|20-05-2025|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|DesiredHealthcareResult|Cariës rechterbovenkies restaureren|M|M|
|DesiredHealthCondition - StatusName||M|M|
|DesiredHealthCondition - StatusValue||M|M|
|DesiredHealthCondition - StatusDate||M|M|
|DesiredHealthCondition - Comment||M|M|
|DesiredHealthCondition - MedicalDevice||C|M|
|Problem||S|M|
|Priority|Hoge prioriteit (code 'high-priority' from code system 'GoalPriority')|C|M|

[Terug naar boven](#testdossier1-xxx_vanoranje)

## 6. MedMij Core: Health Professional (referentiedata)

### 6.1 Health Professional: A.B.D.O. de Koning

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|HealthProfessionalIdentificationNumber|12070100 (in identifier system 'BIG register inschrijvingsnummer')|-|M|
|NameInformation - FirstNames||S|M|
|NameInformation - Initials|A.B.D.O.|S|M|
|NameInformation - GivenName||S|M|
|NameInformation - NameUsage||S|M|
|NameInformation - LastName - Prefix|de|S|M|
|NameInformation - LastName - LastName|Koning|S|M|
|NameInformation - LastNamePartner - PartnerPrefix||S|M|
|NameInformation - LastNamePartner - PartnerLastName||S|M|
|NameInformation - Titles||S|M|
|Speciality|Tandartsen, algemeen practicus (code '1200' from code system 'Vektis AGB-medische specialismen')|S|M|
|Gender||-|M|
|AddressInformation - Street|Simon Smitweg|-|M|
|AddressInformation - HouseNumber|1|-|M|
|AddressInformation - HouseNumberLetter||-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|2353 GA|-|M|
|AddressInformation - PlaceOfResidence|Leiderdorp|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31612345601|-|M|
|ContactInformation - TelephoneNumbers - TelecomType||-|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - Comment||-|M|
|ContactInformation - EmailAddresses - EmailAddress|<dekoning@tandarts.nl>|-|M|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|-|M|
|HealthcareProvider|Mondzorgcentrum Lindenhof|-|M|
|HealthProfessionalRole||-|M|

### 6.2 Health Professional: S. Vermeer

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|HealthProfessionalIdentificationNumber|87001201 (in identifier system 'BIG register inschrijvingsnummer')|-|M|
|NameInformation - FirstNames||S|M|
|NameInformation - Initials|S.|S|M|
|NameInformation - GivenName||S|M|
|NameInformation - NameUsage||S|M|
|NameInformation - LastName - Prefix||S|M|
|NameInformation - LastName - LastName|Vermeer|S|M|
|NameInformation - LastNamePartner - PartnerPrefix||S|M|
|NameInformation - LastNamePartner - PartnerLastName||S|M|
|NameInformation - Titles||S|M|
|Speciality|Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|S|M|
|Gender|Vrouw (code 'F' from code system 'AdministrativeGender')|-|M|
|AddressInformation - Street|Simon Smitweg|-|M|
|AddressInformation - HouseNumber|1|-|M|
|AddressInformation - HouseNumberLetter||-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|2353 GA|-|M|
|AddressInformation - PlaceOfResidence|Leiderdorp|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31612345603|-|M|
|ContactInformation - TelephoneNumbers - TelecomType||-|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - Comment||-|M|
|ContactInformation - EmailAddresses - EmailAddress|<vermeer@mondhygienist.nl>|-|M|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|-|M|
|HealthcareProvider|Mondzorgcentrum Lindenhof|-|M|
|HealthProfessionalRole||-|M|

[Terug naar boven](#testdossier1-xxx_vanoranje)

## 7. MedMij Core: Healthcare Provider (referentiedata)

### 7.1 Healthcare Provider: Mondzorgcentrum Lindenhof

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|HealthcareProviderIdentificationNumber|12999001 (in identifier system 'Vektis AGB-zorgverlener tabel')|-|M|
|OrganizationName|Mondzorgcentrum Lindenhof|M|M|
|DepartmentSpeciality|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31612345602|-|M|
|ContactInformation - TelephoneNumbers - TelecomType||-|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - Comment||-|M|
|ContactInformation - EmailAddresses - EmailAddress|<info@lindenhof-mondzorg.nl>|-|M|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|-|M|
|AddressInformation - Street|Meidoornlaan|-|M|
|AddressInformation - HouseNumber|15|-|M|
|AddressInformation - HouseNumberLetter||-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|9991 XX|-|M|
|AddressInformation - PlaceOfResidence|Leiderdorp|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|-|M|
|OrganizationType||-|M|
|OrganizationLocation - LocationName||-|M|
|OrganizationLocation - LocationNumber||-|M|

### 7.2 Healthcare Provider: Praktijklocatie Lindenhof

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|HealthcareProviderIdentificationNumber||-|M|
|OrganizationName|Praktijklocatie Lindenhof|M|M|
|DepartmentSpeciality||-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|0881234567|-|M|
|ContactInformation - TelephoneNumbers - TelecomType||-|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - Comment||-|M|
|ContactInformation - EmailAddresses - EmailAddress||-|M|
|ContactInformation - EmailAddresses - EmailAddressType||-|M|
|AddressInformation - Street|Heideweg|-|M|
|AddressInformation - HouseNumber|3|-|M|
|AddressInformation - HouseNumberLetter||-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|9992 XX|-|M|
|AddressInformation - PlaceOfResidence|Leiderdorp|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|-|M|
|OrganizationType||-|M|
|OrganizationLocation - LocationName||-|M|
|OrganizationLocation - LocationNumber||-|M|

[Terug naar boven](#testdossier1-xxx_vanoranje)

## 8. Verzamelen Mondzorg: Cariësrisico

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|96a93ed3-7a65-4bf8-a656-ec975732f73e (in identifier system '<https://mondzorgcentrum-lindenhof.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Mondzorgcentrum Lindenhof|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|20-05-2025 10:30|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|CariesRiskValue|verhoogd (code '35105006' from code system 'SNOMED CT')|M|M|
|Performer|A.B.D.O. de Koning, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Advies: frequentie van suikerhoudende tussendoortjes beperken.|M|M|

[Terug naar boven](#testdossier1-xxx_vanoranje)

## 9. Verzamelen Mondzorg: Dental Fitness

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|3fd0d3e1-960d-4a05-8ab5-76adbc1ecdce (in identifier system '<https://mondzorgcentrum-lindenhof.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Mondzorgcentrum Lindenhof|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|20-05-2025 10:15|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|DentalFitnessValue|klasse 2 (code '258393007' from code system 'SNOMED CT')|M|M|
|Performer|A.B.D.O. de Koning, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Actieve cariës en gingivitis; restauratieve behandeling gepland.|M|M|

[Terug naar boven](#testdossier1-xxx_vanoranje)

## 10. Verzamelen Mondzorg: Mondhygiëne

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|cc98117d-988c-4d3a-990a-a831fe580d8a (in identifier system '<https://mondzorgcentrum-lindenhof.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Mondzorgcentrum Lindenhof|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|20-05-2025 10:45|M|M|
|CareType|Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|-|M|
|OralHygieneValue|slecht (code '556001' from code system 'SNOMED CT')|M|M|
|Performer|S. Vermeer, Mondhygiënist|S (NameInformation & Speciality, Health Professional)|M|
|Comment||M|M|

[Terug naar boven](#testdossier1-xxx_vanoranje)

## 11. Verzamelen Mondzorg: Parafunctionele activiteit

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|525c56a1-d0b7-4ee2-8825-32db8f8148e4 (in identifier system '<https://mondzorgcentrum-lindenhof.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Mondzorgcentrum Lindenhof|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|20-05-2025 10:10|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ParafunctionalActivityValue|Overmatig knarsen bij stress|M|M|
|Performer|A.B.D.O. de Koning, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment||M|M|

[Terug naar boven](#testdossier1-xxx_vanoranje)

## 12. Verzamelen Mondzorg: Periodieke Parodontale Screening-score

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|8fed8eb5-5353-4ae6-88dc-ab283ad0afb3 (in identifier system '<https://mondzorgcentrum-lindenhof.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Mondzorgcentrum Lindenhof|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|20-05-2025 10:05|M|M|
|CareType|Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|-|M|
|PeriodicPeriodontalScreeningScoreValue|Pockets 0-3 millimeter = in orde (code 'ppsscore1' from code system 'PeriodicPeriodontalScreeningScore')|M|M|
|Performer|S. Vermeer, Mondhygiënist|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Geen parodontale vervolgbehandeling; wel gingivitis bij slechte mondhygiëne|M|M|

[Terug naar boven](#testdossier1-xxx_vanoranje)

## 13. Verzamelen Mondzorg: Verrichting

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|1c2c7df9-8a1f-4ef9-9bfd-3640f8e39ec1 (in identifier system '<https://mondzorgcentrum-lindenhof.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Mondzorgcentrum Lindenhof|M (OrganizationName, Health Provider)|M|
|StartDateTime|03-06-2025 09:00|M|M|
|EndDateTime|03-06-2025 09:45|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ProcedureType|Eénvlaksvulling composiet (code 'V91' from code system 'Vektis Prestatiecodelijst Mondzorg')|M|M|
|ProcedureMethod|inbrengen (code '257867005' from code system 'SNOMED CT')|S|M|
|ProcedureAnatomicalLocation - Location|tand en/of kies (code '38199008' from code system 'SNOMED CT')|C|M|
|ProcedureAnatomicalLocation - Laterality|Rechts (code '24028007' from code system 'SNOMED CT')|-|M|
|Indication - ProblemType|Diagnose (code '282291009' from code system 'SNOMED CT')|-|M|
|Indication - ProblemName|gaatje in je tand of kies (code '80967001' from code system 'SNOMED CT')|S|M|
|Indication - FurtherSpecificationProblemName|Cariës rechterbovenkies|-|M|
|Indication - ProblemAnatomicalLocation - Location|tand en/of kies (code '38199008' from code system 'SNOMED CT')|-|M|
|Indication - ProblemAnatomicalLocation - Laterality|Rechts (code '24028007' from code system 'SNOMED CT')|-|M|
|Indication - ProblemStartDate|20-05-2025 10:00|-|M|
|Indication - ProblemEndDate||-|M|
|Indication - ProblemStatus|Actueel (code '55561003' from code system 'SNOMED CT')|-|M|
|Indication - VerificationStatus|Bevestigd (code '410605003' from code system 'SNOMED CT')|-|M|
|Indication - Comment|Actieve cariës vastgesteld tijdens periodiek preventief onderzoek. Restauratieve behandeling (éénvlaksvulling) en preventief advies besproken.|-|M|
|Location|Praktijklocatie Lindenhof|M (OrganizationName, Health Provider)|M|
|Performer|A.B.D.O. de Koning, Tandarts|S (NameInformation & Speciality, Health Professional)|M|

[Terug naar boven](#testdossier1-xxx_vanoranje)
