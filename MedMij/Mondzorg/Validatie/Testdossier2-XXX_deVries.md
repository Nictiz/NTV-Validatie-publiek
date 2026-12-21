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

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|14f9432e-1452-447e-9b2f-4504443cab82 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Kies en Keurig B.V.|
|EffectiveDateTime|31-01-2023 10:43|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ASAScoreValue|ASA-score 2 (code '413496000' from code system 'SNOMED CT')|
|Performer|L. del Águila-de Vries, Tandarts|
|Comment|Allergisch voor hooikoorts, gestopt met roken, gebruikt medicatie antihistaminica|

### 1.2 ASA-score: 19-04-2022

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|5caaa5c3-c199-4b43-b3b2-86892d79adfb (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Kies en Keurig B.V.|
|EffectiveDateTime|19-04-2022 09:15|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ASAScoreValue|ASA-score 3 (code '413497009' from code system 'SNOMED CT')|
|Performer|L. del Águila-de Vries, Tandarts|
|Comment|Acute langdurige luchtwegklachten, oorzaak onbekend; rookt 10 sigaren per dag; net antihistaminica gestart, nog onvoldoende werkzaam. Extra voorzichtigheid bij lokale anesthesie.|

### 1.3 ASA-score: 01-03-2021

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|29dd743a-95e1-4d3f-aa95-eb3bb03458bf (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider||
|EffectiveDateTime|01-03-2021|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ASAScoreValue|ASA-score 1 (code '413495001' from code system 'SNOMED CT')|
|Performer||
|Comment||

[Terug naar boven](#testdossier2-xxx_devries)

## 2. MedMij Core: Contact

### 2.1 Encounter: 31-01-2023

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|2fde916a-b3cb-421c-874f-7334fea28bc4 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Kies en Keurig B.V.|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ContactType|Anders (code 'OTH' from code system 'NullFlavor'): Periodiek preventief onderzoek|
|ContactWith|L. del Águila-de Vries, Tandarts|
|Location|Locatie Kies|
|StartDateTime|31-01-2023 10:00|
|EndDateTime|31-01-2023 11:00|
|ContactReason - Problem|Cariës rechterkies|
|ContactReason - Procedure||
|ContactReason - DeviatingResult||
|ContactReason - CommentContactReason|Second opinion vanwege aanhoudende klachten en afwijkende parodontale screening|
|Origin||
|Destination||

### 2.2 Encounter: 19-04-2022

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|3ea6b879-f3da-4c99-9a65-819e8a2e09a2 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Kies en Keurig B.V.|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ContactType|Anders (code 'OTH' from code system 'NullFlavor'): Second opinion|
|ContactWith|L. del Águila-de Vries, Tandarts|
|Location|Locatie Kies|
|StartDateTime|21-08-2023 09:00|
|EndDateTime|21-08-2023 09:30|
|ContactReason - Problem||
|ContactReason - Procedure|Maken en beoordelen kaakoverzichtsfoto (OPG)|
|ContactReason - DeviatingResult||
|ContactReason - CommentContactReason|Periodiek preventief onderzoek; kaakverzichtsfoto gemaakt en beoordeeld, mogelijke cariës rechterkies vastgesteld|
|Origin||
|Destination|Eigen woonomgeving (code '264362003' from code system 'SNOMED CT')|

### 2.3 Encounter: no date

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|9cacce99-b2a4-4cf7-a23c-cdeda2fbbd22 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider||
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ContactType|Anders (code 'OTH' from code system 'NullFlavor'): Restauratieve behandeling|
|ContactWith||
|Location|Locatie Kies|
|StartDateTime||
|EndDateTime||
|ContactReason - Problem||
|ContactReason - Procedure||
|ContactReason - DeviatingResult||
|ContactReason - CommentContactReason||
|Origin||
|Destination||

[Terug naar boven](#testdossier2-xxx_devries)

## 3. MedMij Core: Patiënt

### 3.1 Patiënt: Daan de Vries

|Veld|Waarde|
|:--|:--|
|NameInformation - FirstNames|Daniël Anthonius Adam Nicolas|
|NameInformation - Initials|D.A.A.N.|
|NameInformation - GivenName|Daan|
|NameInformation - NameUsage|Eigen geslachtsnaam(code 'NL1' from code system 'NaamGebruik')|
|NameInformation - LastName - Prefix|de|
|NameInformation - LastName - LastName|Vries|
|NameInformation - LastNamePartner - PartnerPrefix||
|NameInformation - LastNamePartner - PartnerLastName||
|NameInformation - Titles|drs.|
|AddressInformation - Street|Singelpark|
|AddressInformation - HouseNumber|1|
|AddressInformation - HouseNumberLetter|a|
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication|Tegenover (code 'to' from code system 'AanduidingBijHuisnummer')|
|AddressInformation - Postcode|3984 NC|
|AddressInformation - PlaceOfResidence|Odijk|
|AddressInformation - Municipality|Bunnik|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation|2 hoog achter|
|AddressInformation - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31668426897|
|ContactInformation - TelephoneNumbers - TelecomType|Mobiel telefoonnummer (code 'MC' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - Comment|Bereikbaar voor 10.00 uur|
|ContactInformation - EmailAddresses - EmailAddress|<daandevries@gmail.com>|
|ContactInformation - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|
|PatientIdentificationNumber|999998328 (in identifier system 'Burgerservicenummer')|
|DateOfBirth|29-02-2000|
|Gender|Man (code 'M' from code system 'AdministrativeGender')|
|MultipleBirthIndicator|Nee|
|DeathIndicator|Nee|
|DateOfDeath||

### 3.2 Contactpersson: S. Bakker

|Veld|Waarde|
|:--|:--|
|NameInformation - FirstNames||
|NameInformation - Initials|S.|
|NameInformation - GivenName||
|NameInformation - NameUsage||
|NameInformation - LastName - Prefix||
|NameInformation - LastName - LastName|Bakker|
|NameInformation - LastNamePartner - PartnerPrefix||
|NameInformation - LastNamePartner - PartnerLastName||
|NameInformation - Titles|mr.|
|AddressInformation - Street|Vrouwe Justitiaplein|
|AddressInformation - HouseNumber|12|
|AddressInformation - HouseNumberLetter||
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication||
|AddressInformation - Postcode|3511 EX|
|AddressInformation - PlaceOfResidence|Utrecht|
|AddressInformation - Municipality||
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation||
|AddressInformation - AddressType||
|ContactInformation - - TelephoneNumbers - TelephoneNumber|+31881230000|
|ContactInformation - TelephoneNumbers - TelecomType|Automatische antwoord machine (code 'AS' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - NumberType||
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress|<info@financieelinstituut.nl>|
|ContactInformation - EmailAddresses - EmailAddressType|Werk adres (code 'WP' from code system 'AddressUse')|
|Role|Financieel (gemachtigd) (code '04' from code system 'COD472-VEKT')|
|Relationship||

[Terug naar boven](#testdossier2-xxx_devries)

## 4. MedMij Core: Betaler

### 4.1 Payer: Daan de Vries

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|ebf2aef1-5a41-4978-88b0-e7dfb8a6de4f (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|PayerPerson - PayerName|Daan de Vries|
|PayerPerson - BankInformation - BankName|Triodos Bank|
|PayerPerson - BankInformation - BankCode|TRIONL2U|
|PayerPerson - BankInformation - AccountNumber|NL31TRIO0696752808|
|InsuranceCompany - Insurance - StartDateTime||
|InsuranceCompany - Insurance - EndDateTime||
|InsuranceCompany - Insurance - InsuranceType||
|InsuranceCompany - IdentificationNumber||
|InsuranceCompany - OrganizationName||
|InsuranceCompany - InsurantNumber||
|AddressInformation - Street|Singelpark|
|AddressInformation - HouseNumber|1|
|AddressInformation - HouseNumberLetter|a|
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication|Tegenover (code 'to' from code system 'AanduidingBijHuisnummer')|
|AddressInformation - Postcode|3984 NC|
|AddressInformation - PlaceOfResidence|Odijk|
|AddressInformation - Municipality|Bunnik|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation|2 hoog achter|
|AddressInformation - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31668426897|
|ContactInformation - TelephoneNumbers - TelecomType|Mobiel telefoonnummer (code 'MC' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - Comment|Bereikbaar voor 10.00 uur|
|ContactInformation - EmailAddresses - EmailAddress|<daandevries@gmail.com>|
|ContactInformation - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|

### 4.2. Payer: Verzekeraar Geld 1-2-3

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|a16cb97c-da9c-4939-9312-f020f47f36e3 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|PayerPerson - PayerName||
|PayerPerson - BankInformation - BankName||
|PayerPerson - BankInformation - BankCode||
|PayerPerson - BankInformation - AccountNumber||
|InsuranceCompany - Insurance - StartDateTime|01-01-2022|
|InsuranceCompany - Insurance - EndDateTime|01-01-2027|
|InsuranceCompany - Insurance - InsuranceType|Aanvullend + tand (code 'AT' from code system 'Verzekeringssoort')|
|InsuranceCompany - IdentificationNumber|9913 (in identifier system 'UZOVI')|
|InsuranceCompany - OrganizationName|Verzekeraar Geld 1-2-3|
|InsuranceCompany - InsurantNumber|999123587945|
|AddressInformation - Street|Nieuwezijds Voorburgwal|
|AddressInformation - HouseNumber|147|
|AddressInformation - HouseNumberLetter||
|AddressInformation - HouseNumberAddition|Dam|
|AddressInformation - HouseNumberIndication||
|AddressInformation - Postcode|1012 RJ|
|AddressInformation - PlaceOfResidence|Amsterdam|
|AddressInformation - Municipality|Amsterdam|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation||
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - TelephoneNumber||
|ContactInformation - TelephoneNumbers - TelecomType||
|ContactInformation - TelephoneNumbers - NumberType||
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress||
|ContactInformation - EmailAddresses - EmailAddressType||

[Terug naar boven](#testdossier2-xxx_devries)

## 5. MedMij Core: Behandeldoel

### 5.1 Treatment Objective: Gewenste gezondheidstoestand: gaatje in je tand of kies, specifiek doel: normaal

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|7e1ea19e-f80b-4db0-9e0d-011355ab97e1 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider||
|EffectiveDateTime||
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|DesiredHealthcareResult||
|DesiredHealthCondition - StatusName|gaatje in je tand of kies (code '80967001' from code system 'SNOMED CT')|
|DesiredHealthCondition - StatusValue|normaal (code '17621005' from code system 'SNOMED CT')|
|DesiredHealthCondition - StatusDate|31-01-2023|
|DesiredHealthCondition - Comment|Caviteiten in de rechterkies restaureren met composiet.|
|DesiredHealthCondition - MedicalDevice||
|Problem|Cariës rechterkies|
|Priority|Hoge prioriteit (code 'high-priority' from code system 'GoalPriority')|

#### 5.1.1 Problem - Cariës rechterkies (referentiedata)

|Veld|Waarde|
|:--|:--|
|ProblemType|Diagnose (code '282291009' from code system 'SNOMED CT')|
|ProblemName|gaatje in je tand of kies (code '80967001' from code system 'SNOMED CT')|
|FurtherSpecificationProblemName|Cariës rechterkies|
|ProblemAnatomicalLocation - Location|tand en/of kies (code '38199008' from code system 'SNOMED CT')|
|ProblemAnatomicalLocation - Laterality|Rechts (code '24028007' from code system 'SNOMED CT')|
|ProblemStartDate|31-01-2023|
|ProblemEndDate|01-02-2023|
|ProblemStatus|Niet actueel (code '73425007' from code system 'SNOMED CT')|
|VerificationStatus|Bevestigd (code '410605003' from code system 'SNOMED CT')|
|Comment|Caviteiten in de rechterkies op röntgenfoto; restauratieve behandeling gepland.|

### 5.2 Treatment Objective: Verbeteren mondhygiëne en tandsteenreductie

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|6c6309be-5b22-4cc9-939a-84bba70115fd (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider||
|EffectiveDateTime||
|CareType|Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|
|DesiredHealthcareResult|Verbeteren mondhygiëne en tandsteenreductie|
|DesiredHealthCondition - StatusName||
|DesiredHealthCondition - StatusValue||
|DesiredHealthCondition - StatusDate||
|DesiredHealthCondition - Comment||
|DesiredHealthCondition - MedicalDevice||
|Problem||
|Priority|Lage prioriteit (code 'low-priority' from code system 'GoalPriority')|

### 5.3 Treatment Objective: Gewenste gezondheidstoestand: kan kauwen, specifiek doel: geen probleem met kauwen

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|7a0cc6ac-85d3-46c0-8a38-a9221bbc90b0 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider||
|EffectiveDateTime||
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|DesiredHealthcareResult||
|DesiredHealthCondition - StatusName|kan kauwen (code '288919008' from code system 'SNOMED CT')|
|DesiredHealthCondition - StatusValue|geen probleem met kauwen (code '162019007' from code system 'SNOMED CT')|
|DesiredHealthCondition - StatusDate|31-01-2023|
|DesiredHealthCondition - Comment|In de gaten houden of cariës in de rechterkies klachten bij kauwen veroorzaakt.|
|DesiredHealthCondition - MedicalDevice||
|Problem|Cariës rechterkies|
|Priority||

[Terug naar boven](#testdossier2-xxx_devries)

## 6. MedMij Core: Health Professional (referentiedata)

### 6.1 Health Professional: L. del Águila-de Vries

|Veld|Waarde|
|:--|:--|
|HealthProfessionalIdentificationNumber|12301599 (in identifier system 'BIG register inschrijvingsnummer')|
|NameInformation - FirstNames||
|NameInformation - Initials|L.|
|NameInformation - GivenName||
|NameInformation - NameUsage|Geslachtsnaam partner gevolgd door eigen geslachtsnaam (code 'NL3' from code system 'NaamGebruik')|
|NameInformation - LastName - Prefix|de|
|NameInformation - LastName - LastName|Vries|
|NameInformation - LastNamePartner - PartnerPrefix|del|
|NameInformation - LastNamePartner - PartnerLastName|Águila|
|NameInformation - Titles||
|Speciality|Tandartsen, algemeen practicus (code '1200' from code system 'Vektis AGB-medische specialismen')|
|Gender||
|AddressInformation - Street|Zeisterweg|
|AddressInformation - HouseNumber|1|
|AddressInformation - HouseNumberLetter|a|
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication||
|AddressInformation - Postcode|3984 NH|
|AddressInformation - PlaceOfResidence|Odijk|
|AddressInformation - Municipality||
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation||
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31612345678|
|ContactInformation - TelephoneNumbers - TelecomType||
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress|<lieke.delaguila-devries@kiesenkeurig.nl>|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|
|HealthcareProvider|Kies en Keurig B.V.|
|HealthProfessionalRole||

### 6.2 Health Professional: Z. Olifant

|Veld|Waarde|
|:--|:--|
|HealthProfessionalIdentificationNumber|87003259 (in identifier system 'BIG register inschrijvingsnummer')|
|NameInformation - FirstNames||
|NameInformation - Initials|Z.|
|NameInformation - GivenName||
|NameInformation - NameUsage||
|NameInformation - LastName - Prefix||
|NameInformation - LastName - LastName|Olifant|
|NameInformation - LastNamePartner - PartnerPrefix||
|NameInformation - LastNamePartner - PartnerLastName||
|NameInformation - Titles||
|Speciality|Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|
|Gender|Man (code 'M' from code system 'AdministrativeGender')|
|AddressInformation - Street|Zeisterweg|
|AddressInformation - HouseNumber|1|
|AddressInformation - HouseNumberLetter|a|
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication||
|AddressInformation - Postcode|3984 NH|
|AddressInformation - PlaceOfResidence|Odijk|
|AddressInformation - Municipality||
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation||
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31612345443|
|ContactInformation - TelephoneNumbers - TelecomType||
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress|<zayd.olifant@kiesenkeurig.nl>|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|
|HealthcareProvider|Kies en Keurig B.V.|
|HealthProfessionalRole||

[Terug naar boven](#testdossier2-xxx_devries)

## 7. MedMij Core: Healthcare Provider (referentiedata)

### 7.1 Healthcare Provider: Kies en Keurig B.V.

|Veld|Waarde|
|:--|:--|
|HealthcareProviderIdentificationNumber|38380716 (in identifier system 'Vektis AGB-zorgverlener tabel')|
|OrganizationName|Kies en Keurig B.V.|
|DepartmentSpeciality|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31306562727|
|ContactInformation - TelephoneNumbers - TelecomType||
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress|<info@kies-en-keurig.nl>|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|
|AddressInformation - Street|Zeisterweg|
|AddressInformation - HouseNumber|1|
|AddressInformation - HouseNumberLetter|a|
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication||
|AddressInformation - Postcode|3984 NH|
|AddressInformation - PlaceOfResidence|Odijk|
|AddressInformation - Municipality||
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation||
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|
|OrganizationType||
|OrganizationLocation - LocationName||
|OrganizationLocation - LocationNumber||

### 7.2 Healthcare Provider: Locatie Kies

|Veld|Waarde|
|:--|:--|
|HealthcareProviderIdentificationNumber||
|OrganizationName|Locatie Kies|
|DepartmentSpeciality||
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31306562727|
|ContactInformation - TelephoneNumbers - TelecomType||
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress||
|ContactInformation - EmailAddresses - EmailAddressType||
|AddressInformation - Street|Zeisterweg|
|AddressInformation - HouseNumber|1|
|AddressInformation - HouseNumberLetter|a|
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication||
|AddressInformation - Postcode|3984 NH|
|AddressInformation - PlaceOfResidence|Odijk|
|AddressInformation - Municipality||
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation||
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|
|OrganizationType||
|OrganizationLocation - LocationName||
|OrganizationLocation - LocationNumber||

[Terug naar boven](#testdossier2-xxx_devries)

## 8. Verzamelen Mondzorg: Cariësrisico

### 8.1 Caries Risk: 31-01-2023

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|57ab56d4-d5a0-4238-bc67-86605766e4f7 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Kies en Keurig B.V.|
|EffectiveDateTime|31-01-2023 10:43|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|CariesRiskValue|verhoogd (code '35105006' from code system 'SNOMED CT')|
|Performer|L. del Águila-de Vries, Tandarts|
|Comment|Advies: inname van vruchtensap beperken en niet direct na consumptie poetsen.|

### 8.2 Caries Risk: 19-04-2022

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|122f908d-8503-4192-a60c-c49be9e5ddc3 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Kies en Keurig B.V.|
|EffectiveDateTime|19-04-2022 09:20|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|CariesRiskValue|matig (code '6736007' from code system 'SNOMED CT')|
|Performer|L. del Águila-de Vries, Tandarts|
|Comment|Actieve cariës rechterkies en aanhoudend hoog suikergebruik; restauratie vandaag uitgevoerd.|

### 8.3 Caries Risk: 01-03-2021

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|becf28ef-fedb-4f18-889c-3cb62e8cf0d3 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider||
|EffectiveDateTime|01-03-2021|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|CariesRiskValue|laag (code '62482003' from code system 'SNOMED CT')|
|Performer||
|Comment||

[Terug naar boven](#testdossier2-xxx_devries)

## 9. Verzamelen Mondzorg: Dental Fitness

### 9.1 Dental Fitness: 31-01-2023

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|090df8b9-5ed6-41d7-a850-82eef343bb60 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Kies en Keurig B.V.|
|EffectiveDateTime|31-01-2023 10:43|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|DentalFitnessValue|klasse 3 (code '258394001' from code system 'SNOMED CT')|
|Performer|L. del Águila-de Vries, Tandarts|
|Comment|Actieve cariës en slechte mondhygiëne met aanhoudende klachten; onbehandeld waarschijnlijk noodgeval binnen 12 maanden.|

### 9.2 Dental Fitness: 19-04-2022

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|f044d7be-ce3a-449a-a3a3-70de185536c7 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Kies en Keurig B.V.|
|EffectiveDateTime|19-04-2022 09:25|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|DentalFitnessValue|klasse 2 (code '258393007' from code system 'SNOMED CT')|
|Performer|L. del Águila-de Vries, Tandarts|
|Comment|Cariës rechterkies gerestaureerd; mondhygiëne nog matig, geen acute dreiging meer.|

### 9.3 Dental Fitness: 01-03-2021

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|6217c640-3abc-4ac2-a1bd-1187356ef321 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider||
|EffectiveDateTime|01-03-2021|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|DentalFitnessValue|klasse 1 (code '258392002' from code system 'SNOMED CT')|
|Performer||
|Comment||

[Terug naar boven](#testdossier2-xxx_devries)

## 10. Verzamelen Mondzorg: Mondhygiëne

### 10.1 Oral Hygiene: 31-01-2023

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|3ab05e2a-7a6b-4986-b812-79e0dc9e4f33 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Kies en Keurig B.V.|
|EffectiveDateTime|31-01-2023 10:43|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen'), Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|
|OralHygieneValue|zeer slecht (code '1336219002' from code system 'SNOMED CT')|
|Performer|Z. Olifant, Mondhygiënist|
|Comment|Veel tandsteen aanwezig|

### 10.2 Oral Hygiene: 19-04-2022

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|b9579f87-9949-4c66-9e53-0a38a61c0fad (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Kies en Keurig B.V.|
|EffectiveDateTime|19-04-2022 09:30|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen'), Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|
|OralHygieneValue|slecht (code '556001' from code system 'SNOMED CT')|
|Performer|Z. Olifant, Mondhygiënist|
|Comment|Tandsteen deels gereduceerd na instructie; plaque buccaal nog aanwezig.|

### 10.3 Oral Hygiene: 01-03-2021

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|94e74f10-9783-458c-9ad9-11ed4a95e615 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider||
|EffectiveDateTime|01-03-2021|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen'), Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|
|OralHygieneValue|goed (code '20572008' from code system 'SNOMED CT')|
|Performer||
|Comment||

[Terug naar boven](#testdossier2-xxx_devries)

## 11. Verzamelen Mondzorg: Parafunctionele activiteit

### 11.1 Parafunctional Activity: 31-01-2023

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|35b5541a-f39c-4a0f-8c1b-11b6c5ecc7a4 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Kies en Keurig B.V.|
|EffectiveDateTime|31-01-2023 10:43|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ParafunctionalActivityValue|Knarsen 's nachts|
|Performer|L. del Águila-de Vries, Tandarts|
|Comment|Patiënt meldt ochtendklachten in de kaakspieren, kaak klemmen verdwenen; mogelijk bijdragend aan klachten rechterkies, aandachtspunt na restauratie.|

### 11.2 Parafunctional Activity: 19-04-2022

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|78c0bbdd-6dc8-47e0-a315-d6e18319a701 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Kies en Keurig B.V.|
|EffectiveDateTime|19-04-2022 09:35|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ParafunctionalActivityValue|Kaken klemmen overdag|
|Performer|L. del Águila-de Vries, Tandarts|
|Comment|Overdag klemmen bij spanning.|

### 11.3 Parafunctional Activity: 01-03-2021

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|da6ff6af-2f84-4483-b6f6-aa9994d183dd (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider||
|EffectiveDateTime|01-03-2021|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ParafunctionalActivityValue|Nagels bijten|
|Performer||
|Comment||

[Terug naar boven](#testdossier2-xxx_devries)

## 12. Verzamelen Mondzorg: Periodieke Parodontale Screening-score

### 12.1 Periodic Periodontal Screening Score: 31-01-2023

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|af0aa4ae-abdb-4969-a15f-6dbcc8100271 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Kies en Keurig B.V.|
|EffectiveDateTime|31-01-2023 10:43|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|PeriodicPeriodontalScreeningScoreValue|Pockets 4-5 millimeter = mogelijk in orde (code 'ppsscore2' from code system 'PeriodicPeriodontalScreeningScore')|
|Performer|L. del Águila-de Vries, Tandarts|
|Comment|Paro-preventietraject|

### 12.2 Periodic Periodontal Screening Score: 19-04-2022

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|e779fb86-a790-40b2-b5e1-40cbf7355942 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Kies en Keurig B.V.|
|EffectiveDateTime|19-04-2022 09:40|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|PeriodicPeriodontalScreeningScoreValue|Pockets groter dan of gelijk aan 6 millimeter = wellicht niet in orde (code 'ppsscore3' from code system 'PeriodicPeriodontalScreeningScore')|
|Performer|L. del Águila-de Vries, Tandarts|
|Comment|Locale verdieping bij rechterkies; herbeoordeling na hygiëneverbetering.|

### 12.3 Periodic Periodontal Screening Score: 01-03-2021

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|41108dc9-af10-40b0-80a7-1fe2c6d46d32 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider||
|EffectiveDateTime|01-03-2021|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|PeriodicPeriodontalScreeningScoreValue|Pockets 0-3 millimeter = in orde (code 'ppsscore1' from code system 'PeriodicPeriodontalScreeningScore')|
|Performer||
|Comment||

[Terug naar boven](#testdossier2-xxx_devries)

## 13. Verzamelen Mondzorg: Verrichting

### 13.1 Procedure: Eénvlaksvulling composiet

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|32267bc7-82ce-4263-90f1-2e1c6394b767 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Kies en Keurig B.V.|
|StartDateTime|31-01-2023 09:00|
|EndDateTime|31-01-2023 09:45|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ProcedureType|Eénvlaksvulling composiet (code 'V91' from code system 'Vektis Prestatiecodelijst Mondzorg')|
|ProcedureMethod|inbrengen (code '257867005' from code system 'SNOMED CT')|
|ProcedureAnatomicalLocation - Location|tand en/of kies (code '38199008' from code system 'SNOMED CT')|
|ProcedureAnatomicalLocation - Laterality|Rechts (code '24028007' from code system 'SNOMED CT')|
|Indication - ProblemType|Diagnose (code '282291009' from code system 'SNOMED CT')|
|Indication - ProblemName|gaatje in je tand of kies (code '80967001' from code system 'SNOMED CT')|
|Indication - FurtherSpecificationProblemName|Cariës rechterkies|
|Indication - ProblemAnatomicalLocation - Location|tand en/of kies (code '38199008' from code system 'SNOMED CT')|
|Indication - ProblemAnatomicalLocation - Laterality|Rechts (code '24028007' from code system 'SNOMED CT')|
|Indication - ProblemStartDate|31-01-2023|
|Indication - ProblemEndDate|01-02-2023|
|Indication - ProblemStatus|Niet actueel (code '73425007' from code system 'SNOMED CT')|
|Indication - VerificationStatus|Bevestigd (code '410605003' from code system 'SNOMED CT')|
|Indication - Comment|Caviteiten in de rechterkies op röntgenfoto; restauratieve behandeling gepland.|
|Location|Locatie Kies|
|Performer|L. del Águila-de Vries, Tandarts|

### 13.2 Procedure: Maken en beoordelen kaakoverzichtsfoto (OPG)

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|d9f6e136-12e5-4ebe-b1c4-cc2cc06e371b (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Kies en Keurig B.V.|
|StartDateTime|19-04-2022|
|EndDateTime||
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ProcedureType|Maken en beoordelen kaakoverzichtsfoto (OPG) (code 'X21' from code system 'Vektis Prestatiecodelijst Mondzorg')|
|ProcedureMethod||
|ProcedureAnatomicalLocation - Location||
|ProcedureAnatomicalLocation - Laterality||
|Indication - ProblemType||
|Indication - ProblemName||
|Indication - FurtherSpecificationProblemName||
|Indication - ProblemAnatomicalLocation - Location||
|Indication - ProblemAnatomicalLocation - Laterality||
|Indication - ProblemStartDate||
|Indication - ProblemEndDate||
|Indication - ProblemStatus||
|Indication - VerificationStatus||
|Indication - Comment||
|Location|Locatie Kies|
|Performer|L. del Águila-de Vries, Tandarts|

### 13.3 Procedure: Gebitsreiniging

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|bf5f4a8b-a045-4b94-a059-f06bb6bc9a98 (in identifier system '<https://kies-en-keurig.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Kies en Keurig B.V.|
|StartDateTime||
|EndDateTime||
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ProcedureType|Gebitsreiniging (code 'M03' from code system 'Vektis Prestatiecodelijst Mondzorg')|
|ProcedureMethod||
|ProcedureAnatomicalLocation - Location||
|ProcedureAnatomicalLocation - Laterality||
|Indication - ProblemType||
|Indication - ProblemName||
|Indication - FurtherSpecificationProblemName||
|Indication - ProblemAnatomicalLocation - Location||
|Indication - ProblemAnatomicalLocation - Laterality||
|Indication - ProblemStartDate||
|Indication - ProblemEndDate||
|Indication - ProblemStatus||
|Indication - VerificationStatus||
|Indication - Comment||
|Location||
|Performer|Z. Olifant, Mondhygiënist|

[Terug naar boven](#testdossier2-xxx_devries)
