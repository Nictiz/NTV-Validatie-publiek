# Testdossier2-XXX_deVries

Bron: [MedMij R4 DentalCare IG — versie 1.0.0-rc.2](https://simplifier.net/guide/medmij-r4-dentalcare-ig/Home/Test-Material/Test-material-scenario-2?version=1.0.0-rc.2)

[1. MedMij Core: ASA-score 1.0.0-rc3](#1-medmij-core-asa-score)<br>
[1.1 ASA-score: 31-01-2023](#11-asa-score-31-01-2023)<br>
[1.2 ASA-score: 19-04-2022](#12-asa-score-19-04-2022)<br>
[1.3 ASA-score: 01-03-2021](#13-asa-score-01-03-2021)<br>
[2. MedMij Core: Contact 1.0.0-rc3](#2-medmij-core-contact)<br>
[2.1 Encounter: 31-01-2023](#21-encounter-31-01-2023)<br>
[2.2 Encounter: 19-04-2022](#22-encounter-19-04-2022)<br>
[2.3 Encounter:  no date](#23-encounter-no-date)<br>
[3. MedMij Core: Patiënt 1.0.0-rc.3](#3-medmij-core-patiënt)<br>
[3.1 Patiënt: Daan de Vries](#31-patiënt-daan-de-vries)<br>
[3.2 Contactpersson: S. Bakker](#32-contactpersson-s-bakker)<br>
[4. MedMij Core: Betaler 1.0.0-rc3](#4-medmij-core-betaler)<br>
[4.1 Payer: Daan de Vries](#41-payer-daan-de-vries)<br>
[4.2. Payer: Verzekeraar Geld 1-2-3](#42-payer-verzekeraar-geld-1-2-3)<br>
[5. MedMij Core: Behandeldoel 1.0.0-rc3](#5-medmij-core-behandeldoel)<br>
[5.1 Treatment Objective: Gewenste gezondheidstoestand: gaatje in je tand of kies, specifiek doel: normaal](#51-treatment-objective-gewenste-gezondheidstoestand-gaatje-in-je-tand-of-kies-specifiek-doel-normaal)<br>
[5.1.1 Problem - Cariës rechterkies (referentiedata)](#511-problem---cariës-rechterkies-referentiedata)<br>
[5.2 Treatment Objective: Verbeteren mondhygiëne en tandsteenreductie](#52-treatment-objective-verbeteren-mondhygiëne-en-tandsteenreductie)<br>
[5.3 Treatment Objective: Gewenste gezondheidstoestand: kan kauwen, specifiek doel: geen probleem met kauwen](#53-treatment-objective-gewenste-gezondheidstoestand-kan-kauwen-specifiek-doel-geen-probleem-met-kauwen)<br>
[6. MedMij Core: Health Professional 1.0.0-rc.3 (referentiedata)](#6-medmij-core-health-professional-referentiedata)<br>
[6.1 Health Professional: L. del Águila-de Vries](#61-health-professional-l-del-águila-de-vries)<br>
[6.2 Health Professional: Z. Olifant](#62-health-professional-z-olifant)<br>
[7. MedMij Core: Healthcare Provider 1.0.0-rc.3 (referentiedata)](#7-medmij-core-healthcare-provider-referentiedata)<br>
[7.1 Healthcare Provider: Kies en Keurig B.V.](#71-healthcare-provider-kies-en-keurig-bv)<br>
[7.2 Healthcare Provider: Locatie Kies](#72-healthcare-provider-locatie-kies)<br>
[8. Verzamelen Mondzorg: Cariësrisico 1.0.0-rc2](#8-verzamelen-mondzorg-cariësrisico)<br>
[8.1 Caries Risk: 31-01-2023](#81-caries-risk-31-01-2023)<br>
[8.2 Caries Risk: 19-04-2022](#82-caries-risk-19-04-2022)<br>
[8.3 Caries Risk: 01-03-2021](#83-caries-risk-01-03-2021)<br>
[9. Verzamelen Mondzorg: Dental Fitness 1.0.0-rc2](#9-verzamelen-mondzorg-dental-fitness)<br>
[9.1 Dental Fitness: 31-01-2023](#91-dental-fitness-31-01-2023)<br>
[9.2 Dental Fitness: 19-04-2022](#92-dental-fitness-19-04-2022)<br>
[9.3 Dental Fitness: 01-03-2021](#93-dental-fitness-01-03-2021)<br>
[10. Verzamelen Mondzorg: Mondhygiëne 1.0.0-rc2](#10-verzamelen-mondzorg-mondhygiëne)<br>
[10.1 Oral Hygiene: 31-01-2023](#101-oral-hygiene-31-01-2023)<br>
[10.2 Oral Hygiene: 19-04-2022](#102-oral-hygiene-19-04-2022)<br>
[10.3 Oral Hygiene: 01-03-2021](#103-oral-hygiene-01-03-2021)<br>
[11. Verzamelen Mondzorg: Parafunctionele activiteit 1.0.0-rc2](#11-verzamelen-mondzorg-parafunctionele-activiteit)<br>
[11.1 Parafunctional Activity: 31-01-2023](#111-parafunctional-activity-31-01-2023)<br>
[11.2 Parafunctional Activity: 19-04-2022](#112-parafunctional-activity-19-04-2022)<br>
[11.3 Parafunctional Activity: 01-03-2021](#113-parafunctional-activity-01-03-2021)<br>
[12. Verzamelen Mondzorg: Periodieke Parodontale Screening-score 1.0.0-rc2](#12-verzamelen-mondzorg-periodieke-parodontale-screening-score)<br>
[12.1 Periodic Periodontal Screening Score: 31-01-2023](#121-periodic-periodontal-screening-score-31-01-2023)<br>
[12.2 Periodic Periodontal Screening Score: 19-04-2022](#122-periodic-periodontal-screening-score-19-04-2022)<br>
[12.3 Periodic Periodontal Screening Score: 01-03-2021](#123-periodic-periodontal-screening-score-01-03-2021)<br>
[13. Verzamelen Mondzorg: Verrichting 1.0.0-rc2](#13-verzamelen-mondzorg-verrichting)<br>
[13.1 Procedure: Eénvlaksvulling composiet](#131-procedure-eénvlaksvulling-composiet)<br>
[13.2 Procedure: Maken en beoordelen kaakoverzichtsfoto (OPG)](#132-procedure-maken-en-beoordelen-kaakoverzichtsfoto-opg)<br>
[13.3 Procedure: Gebitsreiniging](#133-procedure-gebitsreiniging)<br>

## 1. MedMij Core: ASA-score

### 1.1 ASA-score: 31-01-2023

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|14f9432e-1452-447e-9b2f-4504443cab82 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|M (OrganizationName, Health Provider)|M|
|EffectiveDateTime|31-01-2023 10:43|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ASAScoreValue|ASA-score 2 (code '413496000' from code system 'SNOMED CT')|M|M|
|Performer|L. del Águila-de Vries, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Allergisch voor hooikoorts, gestopt met roken, gebruikt medicatie antihistaminica|M|M|

### 1.2 ASA-score: 19-04-2022

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|5caaa5c3-c199-4b43-b3b2-86892d79adfb (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|M (OrganizationName, Health Provider)|M|
|EffectiveDateTime|19-04-2022 09:15|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ASAScoreValue|ASA-score 3 (code '413497009' from code system 'SNOMED CT')|M|M|
|Performer|L. del Águila-de Vries, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Acute langdurige luchtwegklachten, oorzaak onbekend; rookt 10 sigaren per dag; net antihistaminica gestart, nog onvoldoende werkzaam. Extra voorzichtigheid bij lokale anesthesie.|M|M|

### 1.3 ASA-score: 01-03-2021

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|29dd743a-95e1-4d3f-aa95-eb3bb03458bf (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider||M (OrganizationName, Health Provider)|M|
|EffectiveDateTime|01-03-2021|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ASAScoreValue|ASA-score 1 (code '413495001' from code system 'SNOMED CT')|M|M|
|Performer||S (NameInformation & Speciality, Health Professional)|M|
|Comment||M|M|

[Terug naar boven](#testdossier2-xxx_devries)

## 2. MedMij Core: Contact

### 2.1 Encounter: 31-01-2023

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|2fde916a-b3cb-421c-874f-7334fea28bc4 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|M (OrganizationName, Health Provider)|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ContactType|Anders (code 'OTH' from code system 'NullFlavor'): Periodiek preventief onderzoek|M|M|
|ContactWith|L. del Águila-de Vries, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Location|Locatie Kies|M  (OrganizationName, Health Provider)|M|
|StartDateTime|31-01-2023 10:00|M|M|
|EndDateTime|31-01-2023 11:00|M|M|
|ContactReason - Problem|Cariës rechterkies|S|M|
|ContactReason - Procedure||S|M|
|ContactReason - DeviatingResult||S|M|
|ContactReason - CommentContactReason|Second opinion vanwege aanhoudende klachten en afwijkende parodontale screening|M|M|
|Origin||-|M|
|Destination||-|M|

### 2.2 Encounter: 19-04-2022

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|3ea6b879-f3da-4c99-9a65-819e8a2e09a2 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|M (OrganizationName, Health Provider)|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ContactType|Anders (code 'OTH' from code system 'NullFlavor'): Second opinion|M|M|
|ContactWith|L. del Águila-de Vries, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Location|Locatie Kies|M  (OrganizationName, Health Provider)|M|
|StartDateTime|21-08-2023 09:00|M|M|
|EndDateTime|21-08-2023 09:30|M|M|
|ContactReason - Problem||S|M|
|ContactReason - Procedure|Maken en beoordelen kaakoverzichtsfoto (OPG)|S|M|
|ContactReason - DeviatingResult||S|M|
|ContactReason - CommentContactReason|Periodiek preventief onderzoek; kaakverzichtsfoto gemaakt en beoordeeld, mogelijke cariës rechterkies vastgesteld|M|M|
|Origin||-|M|
|Destination|Eigen woonomgeving (code '264362003' from code system 'SNOMED CT')|-|M|

### 2.3 Encounter: no date

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|9cacce99-b2a4-4cf7-a23c-cdeda2fbbd22 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider||M (OrganizationName, Health Provider)|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ContactType|Anders (code 'OTH' from code system 'NullFlavor'): Restauratieve behandeling|M|M|
|ContactWith||S (NameInformation & Speciality, Health Professional)|M|
|Location|Locatie Kies|M  (OrganizationName, Health Provider)|M|
|StartDateTime||M|M|
|EndDateTime||M|M|
|ContactReason - Problem||S|M|
|ContactReason - Procedure||S|M|
|ContactReason - DeviatingResult||S|M|
|ContactReason - CommentContactReason||M|M|
|Origin||-|M|
|Destination||-|M|

[Terug naar boven](#testdossier2-xxx_devries)

## 3. MedMij Core: Patiënt

### 3.1 Patiënt: Daan de Vries

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|NameInformation - FirstNames|Daniël Anthonius Adam Nicolas|M|M|
|NameInformation - Initials|D.A.A.N.|M|M|
|NameInformation - GivenName|Daan|M|M|
|NameInformation - NameUsage|Eigen geslachtsnaam(code 'NL1' from code system 'NaamGebruik')|M|M|
|NameInformation - LastName - Prefix|de|M|M|
|NameInformation - LastName - LastName|Vries|M|M|
|NameInformation - LastNamePartner - PartnerPrefix||M|M|
|NameInformation - LastNamePartner - PartnerLastName||M|M|
|NameInformation - Titles|drs.|M|M|
|AddressInformation - Street|Singelpark|-|M|
|AddressInformation - HouseNumber|1|-|M|
|AddressInformation - HouseNumberLetter|a|-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication|Tegenover (code 'to' from code system 'AanduidingBijHuisnummer')|-|M|
|AddressInformation - Postcode|3984 NC|-|M|
|AddressInformation - PlaceOfResidence|Odijk|-|M|
|AddressInformation - Municipality|Bunnik|-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation|2 hoog achter|-|M|
|AddressInformation - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31668426897|M|M|
|ContactInformation - TelephoneNumbers - TelecomType|Mobiel telefoonnummer (code 'MC' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - Comment|Bereikbaar voor 10.00 uur|M|M|
|ContactInformation - EmailAddresses - EmailAddress|<daandevries@gmail.com>|M|M|
|ContactInformation - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|M|M|
|PatientIdentificationNumber|999990094 (in identifier system 'Burgerservicenummer')|M|M|
|DateOfBirth|29-02-2000|M|M|
|Gender|Man (code 'M' from code system 'AdministrativeGender')|-|M|
|MultipleBirthIndicator|Nee|-|M|
|DeathIndicator|Nee|-|M|
|DateOfDeath||-|M|

### 3.2 Contactpersson: S. Bakker

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|NameInformation - FirstNames||M|M|
|NameInformation - Initials|S.|M|M|
|NameInformation - GivenName||M|M|
|NameInformation - NameUsage||M|M|
|NameInformation - LastName - Prefix||M|M|
|NameInformation - LastName - LastName|Bakker|M|M|
|NameInformation - LastNamePartner - PartnerPrefix||M|M|
|NameInformation - LastNamePartner - PartnerLastName||M|M|
|NameInformation - Titles|mr.|M|M|
|AddressInformation - Street|Vrouwe Justitiaplein|-|M|
|AddressInformation - HouseNumber|12|-|M|
|AddressInformation - HouseNumberLetter||-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|3511 EX|-|M|
|AddressInformation - PlaceOfResidence|Utrecht|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType||-|M|
|ContactInformation - - TelephoneNumbers - TelephoneNumber|+31881230000|M|M|
|ContactInformation - TelephoneNumbers - TelecomType|Automatische antwoord machine (code 'AS' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - NumberType||M|M|
|ContactInformation - TelephoneNumbers - Comment||M|M|
|ContactInformation - EmailAddresses - EmailAddress|<info@financieelinstituut.nl>|M|M|
|ContactInformation - EmailAddresses - EmailAddressType|Werk adres (code 'WP' from code system 'AddressUse')|M|M|
|Role|Financieel (gemachtigd) (code '04' from code system 'COD472-VEKT')|-|M|
|Relationship||-|M|

[Terug naar boven](#testdossier2-xxx_devries)

## 4. MedMij Core: Betaler

### 4.1 Payer: Daan de Vries

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|ebf2aef1-5a41-4978-88b0-e7dfb8a6de4f (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|PayerPerson - PayerName|Daan de Vries|M|M|
|PayerPerson - BankInformation - BankName|Triodos Bank|M|M|
|PayerPerson - BankInformation - BankCode|TRIONL2U|M|M|
|PayerPerson - BankInformation - AccountNumber|NL31TRIO0696752808|M|M|
|InsuranceCompany - Insurance - StartDateTime||*Zie 4.2*|M|
|InsuranceCompany - Insurance - EndDateTime||*Zie 4.2*|M|
|InsuranceCompany - Insurance - InsuranceType||*Zie 4.2*|M|
|InsuranceCompany - IdentificationNumber||*Zie 4.2*|M|
|InsuranceCompany - OrganizationName||*Zie 4.2*|M|
|InsuranceCompany - InsurantNumber||*Zie 4.2*|M|
|AddressInformation - Street|Singelpark|M|M|
|AddressInformation - HouseNumber|1|M|M|
|AddressInformation - HouseNumberLetter|a|M|M|
|AddressInformation - HouseNumberAddition||M|M|
|AddressInformation - HouseNumberIndication|Tegenover (code 'to' from code system 'AanduidingBijHuisnummer')|M|M|
|AddressInformation - Postcode|3984 NC|M|M|
|AddressInformation - PlaceOfResidence|Odijk|M|M|
|AddressInformation - Municipality|Bunnik|M|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|M|M|
|AddressInformation - AdditionalInformation|2 hoog achter|M|M|
|AddressInformation - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31668426897|M|M|
|ContactInformation - TelephoneNumbers - TelecomType|Mobiel telefoonnummer (code 'MC' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - Comment|Bereikbaar voor 10.00 uur|M|M|
|ContactInformation - EmailAddresses - EmailAddress|<daandevries@gmail.com>|M|M|
|ContactInformation - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|M|M|

### 4.2. Payer: Verzekeraar Geld 1-2-3

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|a16cb97c-da9c-4939-9312-f020f47f36e3 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|PayerPerson - PayerName||*Zie 4.1*|M|
|PayerPerson - BankInformation - BankName||*Zie 4.1*|M|
|PayerPerson - BankInformation - BankCode||*Zie 4.1*|M|
|PayerPerson - BankInformation - AccountNumber||*Zie 4.1*|M|
|InsuranceCompany - Insurance - StartDateTime|01-01-2022|M|M|
|InsuranceCompany - Insurance - EndDateTime|01-01-2027|M|M|
|InsuranceCompany - Insurance - InsuranceType|Aanvullend + tand (code 'AT' from code system 'Verzekeringssoort')|M|M|
|InsuranceCompany - IdentificationNumber|9913 (in identifier system 'UZOVI')|M|M|
|InsuranceCompany - OrganizationName|Verzekeraar Geld 1-2-3|M|M|
|InsuranceCompany - InsurantNumber|999123587945|M|M|
|AddressInformation - Street|Nieuwezijds Voorburgwal|M|M|
|AddressInformation - HouseNumber|147|M|M|
|AddressInformation - HouseNumberLetter||M|M|
|AddressInformation - HouseNumberAddition|Dam|M|M|
|AddressInformation - HouseNumberIndication||M|M|
|AddressInformation - Postcode|1012 RJ|M|M|
|AddressInformation - PlaceOfResidence|Amesterdam|M|M|
|AddressInformation - Municipality|Amsterdam|M|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|M|M|
|AddressInformation - AdditionalInformation||M|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber||M|M|
|ContactInformation - TelephoneNumbers - TelecomType||M|M|
|ContactInformation - TelephoneNumbers - NumberType||M|M|
|ContactInformation - TelephoneNumbers - Comment||M|M|
|ContactInformation - EmailAddresses - EmailAddress||M|M|
|ContactInformation - EmailAddresses - EmailAddressType||M|M|

[Terug naar boven](#testdossier2-xxx_devries)

## 5. MedMij Core: Behandeldoel

### 5.1 Treatment Objective: Gewenste gezondheidstoestand: gaatje in je tand of kies, specifiek doel: normaal

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|7e1ea19e-f80b-4db0-9e0d-011355ab97e1 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider||M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime||M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|DesiredHealthcareResult||M|M|
|DesiredHealthCondition - StatusName|gaatje in je tand of kies (code '80967001' from code system 'SNOMED CT')|M|M|
|DesiredHealthCondition - StatusValue|normaal (code '17621005' from code system 'SNOMED CT')|M|M|
|DesiredHealthCondition - StatusDate|31-01-2023|M|M|
|DesiredHealthCondition - Comment|Caviteiten in de rechterkies restaureren met composiet.|M|M|
|DesiredHealthCondition - MedicalDevice||C|M|
|Problem|Cariës rechterkies|S|M|
|Priority|Hoge prioriteit (code 'high-priority' from code system 'GoalPriority')|C|M|

#### 5.1.1 Problem - Cariës rechterkies (referentiedata)

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|ProblemType|Diagnose (code '282291009' from code system 'SNOMED CT')|-|M|
|ProblemName|gaatje in je tand of kies (code '80967001' from code system 'SNOMED CT')|S|M|
|FurtherSpecificationProblemName|Cariës rechterkies|-|M|
|ProblemAnatomicalLocation - Location|tand en/of kies (code '38199008' from code system 'SNOMED CT')|-|M|
|ProblemAnatomicalLocation - Laterality|Rechts (code '24028007' from code system 'SNOMED CT')|-|M|
|ProblemStartDate|19-04-2022|-|M|
|ProblemEndDate||-|M|
|ProblemStatus|Actueel (code '55561003' from code system 'SNOMED CT')|-|M|
|VerificationStatus|Bevestigd (code '410605003' from code system 'SNOMED CT')|-|M|
|Comment|Caviteiten in de rechterkies op röntgenfoto; restauratieve behandeling gepland.|-|M|

### 5.2 Treatment Objective: Verbeteren mondhygiëne en tandsteenreductie

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|6c6309be-5b22-4cc9-939a-84bba70115fd (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider||M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime||M|M|
|CareType|Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|-|M|
|DesiredHealthcareResult|Verbeteren mondhygiëne en tandsteenreductie|M|M|
|DesiredHealthCondition - StatusName||M|M|
|DesiredHealthCondition - StatusValue||M|M|
|DesiredHealthCondition - StatusDate||M|M|
|DesiredHealthCondition - Comment||M|M|
|DesiredHealthCondition - MedicalDevice||C|M|
|Problem||S|M|
|Priority|Lage prioriteit (code 'low-priority' from code system 'GoalPriority')|C|M|

### 5.3 Treatment Objective: Gewenste gezondheidstoestand: kan kauwen, specifiek doel: geen probleem met kauwen

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|7a0cc6ac-85d3-46c0-8a38-a9221bbc90b0 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider||M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime||M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|DesiredHealthcareResult||M|M|
|DesiredHealthCondition - StatusName|kan kauwen (code '288919008' from code system 'SNOMED CT')|M|M|
|DesiredHealthCondition - StatusValue|geen probleem met kauwen (code '162019007' from code system 'SNOMED CT')|M|M|
|DesiredHealthCondition - StatusDate|19-04-2022|M|M|
|DesiredHealthCondition - Comment|In de gaten houden of cariës in de rechterkies klachten bij kauwen veroorzaakt.|M|M|
|DesiredHealthCondition - MedicalDevice||C|M|
|Problem|Cariës rechterkies|S|M|
|Priority||C|M|

[Terug naar boven](#testdossier2-xxx_devries)

## 6. MedMij Core: Health Professional (referentiedata)

### 6.1 Health Professional: L. del Águila-de Vries

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|HealthProfessionalIdentificationNumber|12301599 (in identifier system 'BIG register inschrijvingsnummer')|-|M|
|NameInformation - FirstNames||S|M|
|NameInformation - Initials|L.|S|M|
|NameInformation - GivenName||S|M|
|NameInformation - NameUsage|Geslachtsnaam partner gevolgd door eigen geslachtsnaam (code 'NL3' from code system 'NaamGebruik')|S|M|
|NameInformation - LastName - Prefix|de|S|M|
|NameInformation - LastName - LastName|Vries|S|M|
|NameInformation - LastNamePartner - PartnerPrefix|del|S|M|
|NameInformation - LastNamePartner - PartnerLastName|Águila|S|M|
|NameInformation - Titles||S|M|
|Speciality|Tandartsen, algemeen practicus (code '1200' from code system 'Vektis AGB-medische specialismen')|S|M|
|Gender||-|M|
|AddressInformation - Street|Zeisterweg|-|M|
|AddressInformation - HouseNumber|1|-|M|
|AddressInformation - HouseNumberLetter|a|-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|3984 NH|-|M|
|AddressInformation - PlaceOfResidence|Odijk|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31612345678|-|M|
|ContactInformation - TelephoneNumbers - TelecomType||-|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - Comment||-|M|
|ContactInformation - EmailAddresses - EmailAddress|<lieke.delaguila-devries@kiesenkeurig.nl>|-|M|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|-|M|
|HealthProfessionalRole||-|M|

### 6.2 Health Professional: Z. Olifant

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|HealthProfessionalIdentificationNumber|87003259 (in identifier system 'BIG register inschrijvingsnummer')|-|M|
|NameInformation - FirstNames||S|M|
|NameInformation - Initials|Z.|S|M|
|NameInformation - GivenName||S|M|
|NameInformation - NameUsage||S|M|
|NameInformation - LastName - Prefix||S|M|
|NameInformation - LastName - LastName|Olifant|S|M|
|NameInformation - LastNamePartner - PartnerPrefix||S|M|
|NameInformation - LastNamePartner - PartnerLastName||S|M|
|NameInformation - Titles||S|M|
|Speciality|Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|S|M|
|Gender|Man (code 'M' from code system 'AdministrativeGender')|-|M|
|AddressInformation - Street|Zeisterweg|-|M|
|AddressInformation - HouseNumber|1|-|M|
|AddressInformation - HouseNumberLetter|a|-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|3984 NH|-|M|
|AddressInformation - PlaceOfResidence|Odijk|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31612345443|-|M|
|ContactInformation - TelephoneNumbers - TelecomType||-|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - Comment||-|M|
|ContactInformation - EmailAddresses - EmailAddress|<zayd.olifant@kiesenkeurig.nl>|-|M|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|-|M|
|HealthProfessionalRole||-|M|

[Terug naar boven](#testdossier2-xxx_devries)

## 7. MedMij Core: Healthcare Provider (referentiedata)

### 7.1 Healthcare Provider: Kies en Keurig B.V.

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|HealthcareProviderIdentificationNumber|38380716 (in identifier system 'Vektis AGB-zorgverlener tabel')|-|M|
|OrganizationName|Kies en Keurig B.V.|M|M|
|DepartmentSpeciality|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31306562727|-|M|
|ContactInformation - TelephoneNumbers - TelecomType||-|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - Comment||-|M|
|ContactInformation - EmailAddresses - EmailAddress|<info@kies-en-keurig.nl>|-|M|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|-|M|
|AddressInformation - Street|Zeisterweg|-|M|
|AddressInformation - HouseNumber|1|-|M|
|AddressInformation - HouseNumberLetter|a|-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|3984 NH|-|M|
|AddressInformation - PlaceOfResidence|Odijk|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|-|M|
|OrganizationType||-|M|
|OrganizationLocation - LocationName||-|M|
|OrganizationLocation - LocationNumber||-|M|

### 7.2 Healthcare Provider: Locatie Kies

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|HealthcareProviderIdentificationNumber||-|M|
|OrganizationName|Locatie Kies|M|M|
|DepartmentSpeciality||-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31306562727|-|M|
|ContactInformation - TelephoneNumbers - TelecomType||-|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - Comment||-|M|
|ContactInformation - EmailAddresses - EmailAddress||-|M|
|ContactInformation - EmailAddresses - EmailAddressType||-|M|
|AddressInformation - Street|Zeisterweg|-|M|
|AddressInformation - HouseNumber|1|-|M|
|AddressInformation - HouseNumberLetter|a|-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|3984 NH|-|M|
|AddressInformation - PlaceOfResidence|Odijk|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|-|M|
|OrganizationType||-|M|
|OrganizationLocation - LocationName||-|M|
|OrganizationLocation - LocationNumber||-|M|

[Terug naar boven](#testdossier2-xxx_devries)

## 8. Verzamelen Mondzorg: Cariësrisico

### 8.1 Caries Risk: 31-01-2023

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|57ab56d4-d5a0-4238-bc67-86605766e4f7 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|31-01-2023 10:43|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|CariesRiskValue|verhoogd (code '35105006' from code system 'SNOMED CT')|M|M|
|Performer|L. del Águila-de Vries, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Advies: inname van vruchtensap beperken en niet direct na consumptie poetsen.|M|M|

### 8.2 Caries Risk: 19-04-2022

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|122f908d-8503-4192-a60c-c49be9e5ddc3 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|19-04-2022 09:20|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|CariesRiskValue|matig (code '6736007' from code system 'SNOMED CT')|M|M|
|Performer|L. del Águila-de Vries, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Actieve cariës rechterkies en aanhoudend hoog suikergebruik; restauratie vandaag uitgevoerd.|M|M|

### 8.3 Caries Risk: 01-03-2021

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|becf28ef-fedb-4f18-889c-3cb62e8cf0d3 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider||M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|01-03-2021|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|CariesRiskValue|laag (code '62482003' from code system 'SNOMED CT')|M|M|
|Performer||S (NameInformation & Speciality, Health Professional)|M|
|Comment||M|M|

[Terug naar boven](#testdossier2-xxx_devries)

## 9. Verzamelen Mondzorg: Dental Fitness

### 9.1 Dental Fitness: 31-01-2023

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|090df8b9-5ed6-41d7-a850-82eef343bb60 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|31-01-2023 10:43|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|DentalFitnessValue|klasse 3 (code '258394001' from code system 'SNOMED CT')|M|M|
|Performer|L. del Águila-de Vries, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Actieve cariës en slechte mondhygiëne met aanhoudende klachten; onbehandeld waarschijnlijk noodgeval binnen 12 maanden.|M|M|

### 9.2 Dental Fitness: 19-04-2022

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|f044d7be-ce3a-449a-a3a3-70de185536c7 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|19-04-2022 09:25|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|DentalFitnessValue|klasse 2 (code '258393007' from code system 'SNOMED CT')|M|M|
|Performer|L. del Águila-de Vries, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Cariës rechterkies gerestaureerd; mondhygiëne nog matig, geen acute dreiging meer.|M|M|

### 9.3 Dental Fitness: 01-03-2021

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|6217c640-3abc-4ac2-a1bd-1187356ef321 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider||M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|01-03-2021|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|DentalFitnessValue|klasse 1 (code '258392002' from code system 'SNOMED CT')|M|M|
|Performer||S (NameInformation & Speciality, Health Professional)|M|
|Comment||M|M|

[Terug naar boven](#testdossier2-xxx_devries)

## 10. Verzamelen Mondzorg: Mondhygiëne

### 10.1 Oral Hygiene: 31-01-2023

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|3ab05e2a-7a6b-4986-b812-79e0dc9e4f33 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|31-01-2023 10:43|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen'), Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|-|M|
|OralHygieneValue|zeer slecht (code '1336219002' from code system 'SNOMED CT')|M|M|
|Performer|Z. Olifant, Mondhygiënist|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Veel tandsteen aanwezig|M|M|

### 10.2 Oral Hygiene: 19-04-2022

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|b9579f87-9949-4c66-9e53-0a38a61c0fad (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|19-04-2022 09:30|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen'), Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|-|M|
|OralHygieneValue|slecht (code '556001' from code system 'SNOMED CT')|M|M|
|Performer|Z. Olifant, Mondhygiënist|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Tandsteen deels gereduceerd na instructie; plaque buccaal nog aanwezig.|M|M|

### 10.3 Oral Hygiene: 01-03-2021

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|94e74f10-9783-458c-9ad9-11ed4a95e615 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider||M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|01-03-2021|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen'), Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|-|M|
|OralHygieneValue|goed (code '20572008' from code system 'SNOMED CT')|M|M|
|Performer||S (NameInformation & Speciality, Health Professional)|M|
|Comment||M|M|

[Terug naar boven](#testdossier2-xxx_devries)

## 11. Verzamelen Mondzorg: Parafunctionele activiteit

### 11.1 Parafunctional Activity: 31-01-2023

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|35b5541a-f39c-4a0f-8c1b-11b6c5ecc7a4 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|31-01-2023 10:43|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ParafunctionalActivityValue|Knarsen 's nachts|M|M|
|Performer|L. del Águila-de Vries, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Patiënt meldt ochtendklachten in de kaakspieren, kaak klemmen verdwenen; mogelijk bijdragend aan klachten rechterkies, aandachtspunt na restauratie.|M|M|

### 11.2 Parafunctional Activity: 19-04-2022

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|78c0bbdd-6dc8-47e0-a315-d6e18319a701 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|19-04-2022 09:35|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ParafunctionalActivityValue|Kaken klemmen overdag|M|M|
|Performer|L. del Águila-de Vries, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Overdag klemmen bij spanning.|M|M|

### 11.3 Parafunctional Activity: 01-03-2021

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|da6ff6af-2f84-4483-b6f6-aa9994d183dd (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider||M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|01-03-2021|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ParafunctionalActivityValue|Nagels bijten|M|M|
|Performer||S (NameInformation & Speciality, Health Professional)|M|
|Comment||M|M|

[Terug naar boven](#testdossier2-xxx_devries)

## 12. Verzamelen Mondzorg: Periodieke Parodontale Screening-score

### 12.1 Periodic Periodontal Screening Score: 31-01-2023

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|af0aa4ae-abdb-4969-a15f-6dbcc8100271 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|31-01-2023 10:43|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|PeriodicPeriodontalScreeningScoreValue|Pockets 4-5 millimeter = mogelijk in orde (code 'ppsscore2' from code system 'PeriodicPeriodontalScreeningScore')|M|M|
|Performer|L. del Águila-de Vries, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Paro-preventietraject|M|M|

### 12.2 Periodic Periodontal Screening Score: 19-04-2022

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|e779fb86-a790-40b2-b5e1-40cbf7355942 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|19-04-2022 09:40|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|PeriodicPeriodontalScreeningScoreValue|Pockets groter dan of gelijk aan 6 millimeter = wellicht niet in orde (code 'ppsscore3' from code system 'PeriodicPeriodontalScreeningScore')|M|M|
|Performer|L. del Águila-de Vries, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Locale verdieping bij rechterkies; herbeoordeling na hygiëneverbetering.|M|M|

### 12.3 Periodic Periodontal Screening Score: 01-03-2021

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|41108dc9-af10-40b0-80a7-1fe2c6d46d32 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider||M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|01-03-2021|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|PeriodicPeriodontalScreeningScoreValue|Pockets 0-3 millimeter = in orde (code 'ppsscore1' from code system 'PeriodicPeriodontalScreeningScore')|M|M|
|Performer||S (NameInformation & Speciality, Health Professional)|M|
|Comment||M|M|

[Terug naar boven](#testdossier2-xxx_devries)

## 13. Verzamelen Mondzorg: Verrichting

### 13.1 Procedure: Eénvlaksvulling composiet

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|32267bc7-82ce-4263-90f1-2e1c6394b767 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|M (OrganizationName, Health Provider)|M|
|StartDateTime|31-01-2023 09:00|M|M|
|EndDateTime|31-01-2023 09:45|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ProcedureType|Eénvlaksvulling composiet (code 'V91' from code system 'Vektis Prestatiecodelijst Mondzorg')|M|M|
|ProcedureMethod|inbrengen (code '257867005' from code system 'SNOMED CT')|S|M|
|ProcedureAnatomicalLocation - Location|tand en/of kies (code '38199008' from code system 'SNOMED CT')|C|M|
|ProcedureAnatomicalLocation - Laterality|Rechts (code '24028007' from code system 'SNOMED CT')|-|M|
|Indication - ProblemType|Diagnose (code '282291009' from code system 'SNOMED CT')|-|M|
|Indication - ProblemName|gaatje in je tand of kies (code '80967001' from code system 'SNOMED CT')|S|M|
|Indication - FurtherSpecificationProblemName|Cariës rechterkies|-|M|
|Indication - ProblemAnatomicalLocation - Location|tand en/of kies (code '38199008' from code system 'SNOMED CT')|-|M|
|Indication - ProblemAnatomicalLocation - Laterality|Rechts (code '24028007' from code system 'SNOMED CT')|-|M|
|Indication - ProblemStartDate|31-01-2023|-|M|
|Indication - ProblemEndDate||-|M|
|Indication - ProblemStatus|Actueel (code '55561003' from code system 'SNOMED CT')|-|M|
|Indication - VerificationStatus|Bevestigd (code '410605003' from code system 'SNOMED CT')|-|M|
|Indication - Comment|Caviteiten in de rechterkies op röntgenfoto; restauratieve behandeling gepland.|-|M|
|Location|Locatie Kies|M (OrganizationName, Health Provider)|M|
|Performer|L. del Águila-de Vries, Tandarts|S (NameInformation & Speciality, Health Professional)|M|

### 13.2 Procedure: Maken en beoordelen kaakoverzichtsfoto (OPG)

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|d9f6e136-12e5-4ebe-b1c4-cc2cc06e371b (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|M (OrganizationName, Health Provider)|M|
|StartDateTime|19-04-2022|M|M|
|EndDateTime||M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ProcedureType|Maken en beoordelen kaakoverzichtsfoto (OPG) (code 'X21' from code system 'Vektis Prestatiecodelijst Mondzorg')|M|M|
|ProcedureMethod||S|M|
|ProcedureAnatomicalLocation - Location||C|M|
|ProcedureAnatomicalLocation - Laterality||-|M|
|Indication - ProblemType||-|M|
|Indication - ProblemName||S|M|
|Indication - FurtherSpecificationProblemName||-|M|
|Indication - ProblemAnatomicalLocation - Location||-|M|
|Indication - ProblemAnatomicalLocation - Laterality||-|M|
|Indication - ProblemStartDate||-|M|
|Indication - ProblemEndDate||-|M|
|Indication - ProblemStatus||-|M|
|Indication - VerificationStatus||-|M|
|Indication - Comment||-|M|
|Location|Locatie Kies|M (OrganizationName, Health Provider)|M|
|Performer|L. del Águila-de Vries, Tandarts|S (NameInformation & Speciality, Health Professional)|M|

### 13.3 Procedure: Gebitsreiniging

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|bf5f4a8b-a045-4b94-a059-f06bb6bc9a98 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Kies en Keurig B.V.|M (OrganizationName, Health Provider)|M|
|StartDateTime||M|M|
|EndDateTime||M|M|
|ProcedureType|Gebitsreiniging (code 'M03' from code system 'Vektis Prestatiecodelijst Mondzorg')|M|M|
|ProcedureMethod||S|M|
|ProcedureAnatomicalLocation - Location||C|M|
|ProcedureAnatomicalLocation - Laterality||-|M|
|Indication - ProblemType||-|M|
|Indication - ProblemName||S|M|
|Indication - FurtherSpecificationProblemName||-|M|
|Indication - ProblemAnatomicalLocation - Location||-|M|
|Indication - ProblemAnatomicalLocation - Laterality||-|M|
|Indication - ProblemStartDate||-|M|
|Indication - ProblemEndDate||-|M|
|Indication - ProblemStatus||-|M|
|Indication - VerificationStatus||-|M|
|Indication - Comment||-|M|
|Location||M (OrganizationName, Health Provider)|M|
|Performer|Z. Olifant, Mondhygiënist|S (NameInformation & Speciality, Health Professional)|M|

[Terug naar boven](#testdossier2-xxx_devries)
