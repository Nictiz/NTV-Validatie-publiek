# Testdossier1-XXX_VanDeKas-Gérard

Bron: [MedMij R4 DentalCare IG — versie 1.0.0-rc.2](https://simplifier.net/guide/medmij-r4-dentalcare-ig/Home/Test-Material/Test-material-scenario-1?version=1.0.0-rc.2)

[1. MedMij Core: ASA-score 1.0.0-rc3](#1-medmij-core-asa-score)<br>
[2. MedMij Core: Contact 1.0.0-rc3](#2-medmij-core-contact)<br>
[2.1 Encounter: 18-06-2026](#21-encounter-18-06-2026)<br>
[2.2 Encounter: 31-05-2025](#22-encounter-31-05-2025)<br>
[3. MedMij Core: Patiënt 1.0.0-rc.3](#3-medmij-core-patiënt)<br>
[3.1 Patiënt: Josie van de Kas-Gérard](#31-patiënt-josie-van-de-kas-gérard)<br>
[3.2 Contactpersoon: Karel van de Kas](#32-contactpersoon-karel-van-de-kas)<br>
[4. MedMij Core: Betaler 1.0.0-rc3](#4-medmij-core-betaler)<br>
[4.1 Payer: Josie van de Kas-Gérard](#41-payer-josie-van-de-kas-gérard)<br>
[4.2 Payer: Zorgkantoor Versaille](#42-payer-zorgkantoor-versaille)<br>
[5. MedMij Core: Behandeldoel 1.0.0-rc3](#5-medmij-core-behandeldoel)<br>
[5.1 Treatment Objective: Gingivitis/tandvleesontsteking behandelen](#51-treatment-objective-gingivitistandvleesontsteking-behandelen)<br>
[5.2 Treatment Objective: Cariës linksonderhoektand restaureren](#52-treatment-objective-cariës-linksonderhoektand-restaureren)<br>
[6. MedMij Core: Health Professional 1.0.0-rc.3 (referentiedata)](#6-medmij-core-health-professional-referentiedata)<br>
[6.1 Health Professional: T.A.N.D. de León](#61-health-professional-tand-de-león)<br>
[6.2 Health Professional: S. Visser](#62-health-professional-s-visser)<br>
[7. MedMij Core: Healthcare Provider 1.0.0-rc.3 (referentiedata)](#7-medmij-core-healthcare-provider-referentiedata)<br>
[7.1 Healthcare Provider: Dental care '64](#71-healthcare-provider-dental-care-64)<br>
[7.2 Healthcare Provider: Praktijklocatie '64](#72-healthcare-provider-praktijklocatie-64)<br>
[8. Verzamelen Mondzorg: Cariësrisico 1.0.0-rc2](#8-verzamelen-mondzorg-cariësrisico)<br>
[9. Verzamelen Mondzorg: Dental Fitness 1.0.0-rc2](#9-verzamelen-mondzorg-dental-fitness)<br>
[10. Verzamelen Mondzorg: Mondhygiëne 1.0.0-rc2](#10-verzamelen-mondzorg-mondhygiëne)<br>
[11. Verzamelen Mondzorg: Parafunctionele activiteit 1.0.0-rc2](#11-verzamelen-mondzorg-parafunctionele-activiteit)<br>
[12. Verzamelen Mondzorg: Periodieke Parodontale Screening-score 1.0.0-rc2](#12-verzamelen-mondzorg-periodieke-parodontale-screening-score)<br>
[13. Verzamelen Mondzorg: Verrichting 1.0.0-rc2](#13-verzamelen-mondzorg-verrichting)

## 1. MedMij Core: ASA-score

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|d93920a0-ca0a-4898-8d84-de812e167ec9 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Dental care '64|M (OrganizationName, Health Provider)|M|
|EffectiveDateTime|31-05-2025 09:05|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ASAScoreValue|ASA-score 2 (code '413495001' from code system 'SNOMED CT')|M|M|
|Performer|T.A.N.D. de León, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Geen relevante gezondheidsrisico's, geen medicatie of allergieën. Patiënt is zwanger|M|M|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 2. MedMij Core: Contact

### 2.1 Encounter: 18-06-2026

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|0fce290f-cbe1-42be-9647-3202102911c3 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Dental care '64|M (OrganizationName, Health Provider)|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ContactType|Anders (code 'OTH' from code system 'NullFlavor'): Tandarts Periodiek Preventief Onderzoek|M|M|
|ContactWith|T.A.N.D. de León, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Location|Praktijklocatie '64|M (OrganizationName, Health Provider)|M|
|StartDateTime|18-06-2026 10:00|M|M|
|EndDateTime|18-06-2026 11:00|M|M|
|ContactReason - Problem||S|M|
|ContactReason - Procedure||S|M|
|ContactReason - DeviatingResult|Vorige orthopantomogram (röntgenfoto) was in 2025|S|M|
|ContactReason - CommentContactReason|Jaarlijkse periodiek preventief onderzoek|M|M|
|Origin||-|M|
|Destination||-|M|

### 2.2 Encounter: 31-05-2025

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|7cc43bc1-8af6-41ba-8309-bac964ab0a46 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Dental care '64|S (NameInformation & Speciality, Health Professional)|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ContactType|Anders (code 'OTH' from code system 'NullFlavor'): Tandarts Periodiek Preventief Onderzoek|M|M|
|ContactWith|T.A.N.D. de León, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Location|Praktijklocatie '64|M  (OrganizationName, Health Provider)|M|
|StartDateTime|31-05-2025 10:00|M|M|
|EndDateTime|31-05-2025 11:00|M|M|
|ContactReason - Problem|Cariës linksonderhoektand|S|M|
|ContactReason - Procedure||S|M|
|ContactReason - DeviatingResult||S|M|
|ContactReason - CommentContactReason|Periodiek preventief onderzoek: cariës linksonderhoektand vastgesteld; restauratie gepland. Tevens gingivitis bij zeer slechte mondhygiëne.|M|M|
|Origin|Eigen woonomgeving (code '264362003' from code system 'SNOMED CT')|-|M|
|Destination||-|M|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 3. MedMij Core: Patiënt

### 3.1 Patiënt: Josie van de Kas-Gérard

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|Name Information - FirstNames|Joséphine|M|M|
|Name Information - Initials|J.A.|M|M|
|Name Information - GivenName|Josie|M|M|
|Name Information - NameUsage|Geslachtsnaam partner gevolgd door eigen geslachtsnaam (code 'NL3' from code system 'NaamGebruik')|M|M|
|Name Information - LastName - Prefix||M|M|
|Name Information - LastName - LastName|Gérard|M|M|
|Name Information - LastNamePartner - PartnerPrefix|van de|M|M|
|Name Information - LastNamePartner - PartnerLastName|Kas|M|M|
|Name Information - Titles||M|M|
|Address Information - Street|Langeweg|-|M|
|Address Information - HouseNumber|21|-|M|
|Address Information - HouseNumberLetter||-|M|
|Address Information - HouseNumberAddition||-|M|
|Address Information - HouseNumberIndication|Bij (code 'by' from code system 'AanduidingBijHuisnummer')|-|M|
|Address Information - Postcode|3343 LD|-|M|
|Address Information - PlaceOfResidence|Hendrik-Ido-Ambacht|-|M|
|Address Information - Municipality||-|M|
|Address Information - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|Address Information - AdditionalInformation|Boven de bakkerij|-|M|
|Address Information - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|-|M|
|Contact Information - TelephoneNumbers - TelephoneNumber|+31600112233|M|M|
|Contact Information - TelephoneNumbers - TelecomType|Mobiel telefoonnummer (code 'MC' from code system 'AddressUse')|M|M|
|Contact Information - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|M|M|
|Contact Information - TelephoneNumbers - Comment||M|M|
|Contact Information - EmailAddresses - EmailAddress|<josie.vandekas-gerard@test.com>|M|M|
|Contact Information - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|M|M|
|PatientIdentificationNumber|220284234 (in identifier system 'Burgerservicenummer')|M|M|
|DateOfBirth|08-02-1979|M|M|
|Gender|Man (code 'M' from code system 'AdministrativeGender')|-|M|
|MultipleBirthIndicator||-|M|
|DeathIndicator|Nee|-|M|
|DateOfDeath||-|M|

### 3.2 Contactpersoon: Karel van de Kas

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|Name Information - FirstNames|Karel|M|M|
|Name Information - Initials|K.A.S.|M|M|
|Name Information - GivenName||M|M|
|Name Information - NameUsage|Eigen geslachtsnaam (code 'NL1' from code system 'NaamGebruik')|M|M|
|Name Information - LastName - Prefix|van de|M|M|
|Name Information - LastName - LastName|Kas|M|M|
|Name Information - LastNamePartner - PartnerPrefix||M|M|
|Name Information - LastNamePartner - PartnerLastName||M|M|
|Name Information - Titles|MSc|M|M|
|Address Information - Street|Langeweg|-|M|
|Address Information - HouseNumber|21|-|M|
|Address Information - HouseNumberLetter||-|M|
|Address Information - HouseNumberAddition||-|M|
|Address Information - HouseNumberIndication|Bij (code 'by' from code system 'AanduidingBijHuisnummer')|-|M|
|Address Information - Postcode|3343 LD|-|M|
|Address Information - PlaceOfResidence|Hendrik-Ido-Ambacht|-|M|
|Address Information - Municipality||-|M|
|Address Information - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|Address Information - AdditionalInformation|Boven de bakkerij|-|M|
|Address Information - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|-|M|
|Contact Information - TelephoneNumbers - TelephoneNumber|+31611112222|M|M|
|Contact Information - TelephoneNumbers - TelecomType|Mobiel telefoonnummer (code 'MC' from code system 'AddressUse')|M|M|
|Contact Information - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|M|M|
|Contact Information - TelephoneNumbers - Comment|Bereikbaar op werkdagen tussen 9.00 en 17.00 uur|M|M|
|Contact Information - EmailAddresses - EmailAddress|<karel.vandekas@yohoo.com>|M|M|
|Contact Information - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|M|M|
|Role|Eerste relatie/contactpersoon (code '01' from code system 'COD472-VEKT')-|-|M|
|Role|Mantelzorger (code '100001' from code system 'ExtraRolcodes')|-|M|
|Relationship||-|M|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 4. MedMij Core: Betaler

### 4.1 Payer: Josie van de Kas-Gérard

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|506d2f7d-8f65-45e9-8329-267a4417461b (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|PayerPerson - PayerName|Josie van de Kas-Gérard|M|M|
|PayerPerson - BankInformation - BankName|Knab Bank|M|M|
|PayerPerson - BankInformation - BankCode|KNABNL2H|M|M|
|PayerPerson - BankInformation - AccountNumber|NL27KNAB0648795462|M|M|
|InsuranceCompany - Insurance - StartDateTime||*Zie 4.2*|M|
|InsuranceCompany - Insurance - EndDateTime||*Zie 4.2*|M|
|InsuranceCompany - Insurance - InsuranceType||*Zie 4.2*|M|
|InsuranceCompany - IdentificationNumber||*Zie 4.2*|M|
|InsuranceCompany - OrganizationName||*Zie 4.2*|M|
|InsuranceCompany - InsurantNumber||*Zie 4.2*|M|
|AddressInformation - Street|Langeweg|M|M|
|AddressInformation - HouseNumber|21|M|M|
|AddressInformation - HouseNumberLetter||M|M|
|AddressInformation - HouseNumberAddition||M|M|
|AddressInformation - HouseNumberIndication|Bij (code 'by' from code system 'AanduidingBijHuisnummer')|M|M|
|AddressInformation - Postcode|3343 LD|M|M|
|AddressInformation - PlaceOfResidence|Hendrik-Ido-Ambacht|M|M|
|AddressInformation - Municipality||M|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|M|M|
|AddressInformation - AdditionalInformation|Boven de Bakkerij|M|M|
|AddressInformation - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31600112233|M|M|
|ContactInformation - TelephoneNumbers - TelecomType|Mobiel telefoonnummer (code 'MC' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - Comment||M|M|
|ContactInformation - EmailAddresses - EmailAddress|<josie.vandekas-gerard@test.com>|M|M|
|ContactInformation - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|M|M|

### 4.2 Payer: Zorgkantoor Versaille

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|a42deef3-60b7-4223-9e64-b7bc0b6e3223 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|PayerPerson - PayerName||*Zie 4.1*|M|
|PayerPerson - BankInformation - BankName||*Zie 4.1*|M|
|PayerPerson - BankInformation - BankCode||*Zie 4.1*|M|
|PayerPerson - BankInformation - AccountNumber||*Zie 4.1*|M|
|InsuranceCompany - Insurance - StartDateTime|01-01-2025|M|M|
|InsuranceCompany - Insurance - EndDateTime|01-01-2026|M|M|
|InsuranceCompany - Insurance - InsuranceType|Basis (code 'B' from code system 'Verzekeringssoort')|M|M|
|InsuranceCompany - IdentificationNumber|9901 (in identifier system 'UZOVI')|M|M|
|InsuranceCompany - OrganizationName|Zorgkantoor Versaille|M|M|
|InsuranceCompany - InsurantNumber|12349978|M|M|
|AddressInformation - Street|Groot Heiligland|M|M|
|AddressInformation - HouseNumber|62|M|M|
|AddressInformation - HouseNumberLetter||M|M|
|AddressInformation - HouseNumberAddition||M|M|
|AddressInformation - HouseNumberIndication||M|M|
|AddressInformation - Postcode|2011 ES|M|M|
|AddressInformation - PlaceOfResidence|Haarlem|M|M|
|AddressInformation - Municipality||M|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|M|M|
|AddressInformation - AdditionalInformation||M|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|0235555775|M|M|
|ContactInformation - TelephoneNumbers - TelecomType||M|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - Comment||M|M|
|ContactInformation - EmailAddresses - EmailAddress||M|M|
|ContactInformation - EmailAddresses - EmailAddressType||M|M|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 5. MedMij Core: Behandeldoel

### 5.1 Treatment Objective: Gingivitis/tandvleesontsteking behandelen

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|d2c42a42-f050-4974-b921-b3336dc2ff7c (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Dental care '64|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|31-05-2025|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen'), Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|-|M|
|DesiredHealthcareResult|Gingivitis/tandvleesontsteking behandelen|M|M|
|DesiredHealthCondition - StatusName||M|M|
|DesiredHealthCondition - StatusValue||M|M|
|DesiredHealthCondition - StatusDate||M|M|
|DesiredHealthCondition - Comment||M|M|
|DesiredHealthCondition - MedicalDevice||C|M|
|Problem||S|M|
|Priority|Hoge prioriteit (code 'high-priority' from code system 'GoalPriority')|C|M|

### 5.2 Treatment Objective: Cariës linksonderhoektand restaureren

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|1a56adb6-cb4c-465b-a8e3-1cc99de9f981 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Dental care '64|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|31-05-2025|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|DesiredHealthcareResult|Cariës linksonderhoektand restaureren|M|M|
|DesiredHealthCondition - StatusName||M|M|
|DesiredHealthCondition - StatusValue||M|M|
|DesiredHealthCondition - StatusDate||M|M|
|DesiredHealthCondition - Comment||M|M|
|DesiredHealthCondition - MedicalDevice||C|M|
|Problem||S|M|
|Priority|Hoge prioriteit (code 'high-priority' from code system 'GoalPriority')|C|M|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 6. MedMij Core: Health Professional (referentiedata)

### 6.1 Health Professional: T.A.N.D. de León

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|HealthProfessionalIdentificationNumber|12070100 (in identifier system 'BIG register inschrijvingsnummer')|-|M|
|NameInformation - FirstNames||S|M|
|NameInformation - Initials|T.A.N.D.|S|M|
|NameInformation - GivenName||S|M|
|NameInformation - NameUsage||S|M|
|NameInformation - LastName - Prefix|de|S|M|
|NameInformation - LastName - LastName|León|S|M|
|NameInformation - LastNamePartner - PartnerPrefix||S|M|
|NameInformation - LastNamePartner - PartnerLastName||S|M|
|NameInformation - Titles||S|M|
|Speciality|Tandartsen, algemeen practicus (code '1200' from code system 'Vektis AGB-medische specialismen')|S|M|
|Gender||-|M|
|AddressInformation - Street|Van Kijfhoekstraat|-|M|
|AddressInformation - HouseNumber|146|-|M|
|AddressInformation - HouseNumberLetter|bis|-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|3341 SN|-|M|
|AddressInformation - PlaceOfResidence|Hendrik-Ido-Ambacht|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31698765432|-|M|
|ContactInformation - TelephoneNumbers - TelecomType||-|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - Comment||-|M|
|ContactInformation - EmailAddresses - EmailAddress|<deleon@dentalcare64.nl>|-|M|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|-|M|
|HealthcareProvider|Dental care '64|-|M|
|HealthProfessionalRole||-|M|

### 6.2 Health Professional: S. Visser

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|HealthProfessionalIdentificationNumber|12102677 (in identifier system 'BIG register inschrijvingsnummer')|-|M|
|NameInformation - FirstNames||S|M|
|NameInformation - Initials|S.|S|M|
|NameInformation - GivenName||S|M|
|NameInformation - NameUsage||S|M|
|NameInformation - LastName - Prefix||S|M|
|NameInformation - LastName - LastName|Visser|S|M|
|NameInformation - LastNamePartner - PartnerPrefix||S|M|
|NameInformation - LastNamePartner - PartnerLastName||S|M|
|NameInformation - Titles||S|M|
|Speciality|Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|S|M|
|Gender|Vrouw (code 'F' from code system 'AdministrativeGender')|-|M|
|AddressInformation - Street|Van Kijfhoekstraat|-|M|
|AddressInformation - HouseNumber|146|-|M|
|AddressInformation - HouseNumberLetter|bis|-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|3341 SN|-|M|
|AddressInformation - PlaceOfResidence|Hendrik-Ido-Ambacht|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31601268734|-|M|
|ContactInformation - TelephoneNumbers - TelecomType||-|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - Comment||-|M|
|ContactInformation - EmailAddresses - EmailAddress|<visser@dentalcare64.nl>|-|M|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|-|M|
|HealthcareProvider|Dental care '64|-|M|
|HealthProfessionalRole||-|M|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 7. MedMij Core: Healthcare Provider (referentiedata)

### 7.1 Healthcare Provider: Dental care '64

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|HealthcareProviderIdentificationNumber|12007338 (in identifier system 'Vektis AGB-zorgverlener tabel')|-|M|
|OrganizationName|Dental Care '64|M|M|
|DepartmentSpeciality|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31786819000|-|M|
|ContactInformation - TelephoneNumbers - TelecomType||-|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - Comment||-|M|
|ContactInformation - EmailAddresses - EmailAddress|<contact@dentalcare64.nl>|-|M|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|-|M|
|AddressInformation - Street|Van Kijfhoekstraat|-|M|
|AddressInformation - HouseNumber|146|-|M|
|AddressInformation - HouseNumberLetter|bis|-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|3341 SN|-|M|
|AddressInformation - PlaceOfResidence|Hendrik-Ido-Ambacht|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|-|M|
|OrganizationType||-|M|
|OrganizationLocation - LocationName||-|M|
|OrganizationLocation - LocationNumber||-|M|

### 7.2 Healthcare Provider: Praktijklocatie '64

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|HealthcareProviderIdentificationNumber||-|M|
|OrganizationName|Praktijklocatie '64|M|M|
|DepartmentSpeciality||-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31781234567|-|M|
|ContactInformation - TelephoneNumbers - TelecomType||-|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - Comment||-|M|
|ContactInformation - EmailAddresses - EmailAddress||-|M|
|ContactInformation - EmailAddresses - EmailAddressType||-|M|
|AddressInformation - Street|Van Kijfhoekstraat|-|M|
|AddressInformation - HouseNumber|146|-|M|
|AddressInformation - HouseNumberLetter|bis|-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|3341 SN|-|M|
|AddressInformation - PlaceOfResidence|Hendrik-Ido-Ambacht|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|-|M|
|OrganizationType||-|M|
|OrganizationLocation - LocationName||-|M|
|OrganizationLocation - LocationNumber||-|M|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 8. Verzamelen Mondzorg: Cariësrisico

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|66962541-3f96-4583-94ae-8596458a0f33 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Dental care '64|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|31-05-2025 10:30|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|CariesRiskValue|verhoogd (code '35105006' from code system 'SNOMED CT')|M|M|
|Performer|T.A.N.D. de León, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Advies: 1x per dag flossen en 2x per dag 2minuten poetsen.|M|M|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 9. Verzamelen Mondzorg: Dental Fitness

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|4620afb4-0c01-4715-b351-d7aabdd0ba10 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Dental care '64|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|31-05-2025 10:15|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|DentalFitnessValue|klasse 2 (code '258393007' from code system 'SNOMED CT')|M|M|
|Performer|T.A.N.D. de León, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Actieve cariës en gingivitis; restauratieve behandeling gepland.|M|M|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 10. Verzamelen Mondzorg: Mondhygiëne

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|12b92f41-ea63-4967-85b1-be1f944ff2e5 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Dental care '64|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|31-05-2025 10:45|M|M|
|CareType|Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|-|M|
|OralHygieneValue|zeer slecht (code '1336219002' from code system 'SNOMED CT')|M|M|
|Performer|S. Visser, Mondhygiënist|S (NameInformation & Speciality, Health Professional)|M|
|Comment||M|M|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 11. Verzamelen Mondzorg: Parafunctionele activiteit

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|63437bbb-1be5-4abd-bb8f-da6fd2eb7242 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Dental care '64|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|31-05-2025 10:10|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ParafunctionalActivityValue|Kaakklemmen tijdens slaap|M|M|
|Performer|T.A.N.D. de León, Tandarts|S (NameInformation & Speciality, Health Professional)|M|
|Comment||M|M|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 12. Verzamelen Mondzorg: Periodieke Parodontale Screening-score

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|2f38f4ad-9d98-40cc-ba0b-1809c16f0a98 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Dental care '64|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|31-05-2025 10:05|M|M|
|CareType|Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|-|M|
|PeriodicPeriodontalScreeningScoreValue|Pockets 4-5 millimeter = mogelijk in orde (code 'ppsscore2' from code system 'PeriodicPeriodontalScreeningScore')|M|M|
|Performer|S. Visser, Mondhygiënist|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Mogelijke parodontale vervolgbehandeling, in de gaten houden; gingivitis bij zeer slechte mondhygiëne|M|M|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 13. Verzamelen Mondzorg: Verrichting

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|f43b439a-6698-4b53-908d-2bd6ee4ce1b8 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Dental care '64|M (OrganizationName, Health Provider)|M|
|StartDateTime|31-05-2025 09:00|M|M|
|EndDateTime|31-05-2025 09:45|M|M|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|-|M|
|ProcedureType|Tweevlaksvulling composiet (code 'V92' from code system 'Vektis Prestatiecodelijst Mondzorg')|M|M|
|ProcedureMethod|Aanbrengen / plaatsen (code '360030002' from code system 'SNOMED CT')|S|M|
|ProcedureAnatomicalLocation - Location|tand en/of kies (code '38199008' from code system 'SNOMED CT')|C|M|
|ProcedureAnatomicalLocation - Laterality|Links (code '7771000' from code system 'SNOMED CT')|-|M|
|Indication - ProblemType|Diagnose (code '282291009' from code system 'SNOMED CT')|-|M|
|Indication - ProblemName|gaatje in je tand of kies (code '80967001' from code system 'SNOMED CT')|S|M|
|Indication - FurtherSpecificationProblemName|Cariës linksonderhoektand|-|M|
|Indication - ProblemAnatomicalLocation - Location|tand en/of kies (code '38199008' from code system 'SNOMED CT')|-|M|
|Indication - ProblemAnatomicalLocation - Laterality|Links (code '7771000' from code system 'SNOMED CT')|-|M|
|Indication - ProblemStartDate|31-05-2025 10:00|-|M|
|Indication - ProblemEndDate||-|M|
|Indication - ProblemStatus|Actueel (code '55561003' from code system 'SNOMED CT')|-|M|
|Indication - VerificationStatus|Bevestigd (code '410605003' from code system 'SNOMED CT')|-|M|
|Indication - Comment|Actieve cariës vastgesteld tijdens periodiek preventief onderzoek. Restauratieve behandeling (tweevlaksvulling) en preventief advies besproken.|-|M|
|Location|Praktijklocatie '64|M (OrganizationName, Health Provider)|M|
|Performer|T.A.N.D. de León, Tandarts|S (NameInformation & Speciality, Health Professional)|M|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)
