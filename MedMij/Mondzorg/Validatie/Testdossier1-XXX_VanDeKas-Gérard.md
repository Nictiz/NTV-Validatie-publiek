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

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|d93920a0-ca0a-4898-8d84-de812e167ec9 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Dental care '64|
|EffectiveDateTime|31-05-2025 09:05|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ASAScoreValue|ASA-score 2 (code '413496000' from code system 'SNOMED CT')|
|Performer|T.A.N.D. de León, Tandarts|
|Comment|Geen relevante gezondheidsrisico's, geen medicatie of allergieën. Patiënt is zwanger|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 2. MedMij Core: Contact

### 2.1 Encounter: 18-06-2026

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|0fce290f-cbe1-42be-9647-3202102911c3 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Dental care '64|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ContactType|Anders (code 'OTH' from code system 'NullFlavor'): Tandarts Periodiek Preventief Onderzoek|
|ContactWith|T.A.N.D. de León, Tandarts|
|Location|Praktijklocatie '64|
|StartDateTime|18-06-2026 10:00|
|EndDateTime|18-06-2026 11:00|
|ContactReason - Problem||
|ContactReason - Procedure||
|ContactReason - DeviatingResult|Vorige orthopantomogram (röntgenfoto) was in 2025|
|ContactReason - CommentContactReason|Jaarlijkse periodiek preventief onderzoek|
|Origin||
|Destination||

### 2.2 Encounter: 31-05-2025

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|7cc43bc1-8af6-41ba-8309-bac964ab0a46 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Dental care '64|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ContactType|Anders (code 'OTH' from code system 'NullFlavor'): Tandarts Periodiek Preventief Onderzoek|
|ContactWith|T.A.N.D. de León, Tandarts|
|Location|Praktijklocatie '64|
|StartDateTime|31-05-2025 10:00|
|EndDateTime|31-05-2025 11:00|
|ContactReason - Problem|Cariës linksonderhoektand|
|ContactReason - Procedure||
|ContactReason - DeviatingResult||
|ContactReason - CommentContactReason|Periodiek preventief onderzoek: cariës linksonderhoektand vastgesteld; restauratie gepland. Tevens gingivitis bij zeer slechte mondhygiëne.|
|Origin|Eigen woonomgeving (code '264362003' from code system 'SNOMED CT')|
|Destination||

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 3. MedMij Core: Patiënt

### 3.1 Patiënt: Josie van de Kas-Gérard

|Veld|Waarde|
|:--|:--|
|Name Information - FirstNames|Joséphine|
|Name Information - Initials|J.A.|
|Name Information - GivenName|Josie|
|Name Information - NameUsage|Geslachtsnaam partner gevolgd door eigen geslachtsnaam (code 'NL3' from code system 'NaamGebruik')|
|Name Information - LastName - Prefix||
|Name Information - LastName - LastName|Gérard|
|Name Information - LastNamePartner - PartnerPrefix|van de|
|Name Information - LastNamePartner - PartnerLastName|Kas|
|Name Information - Titles||
|Address Information - Street|Langeweg|
|Address Information - HouseNumber|21|
|Address Information - HouseNumberLetter||
|Address Information - HouseNumberAddition||
|Address Information - HouseNumberIndication|Bij (code 'by' from code system 'AanduidingBijHuisnummer')|
|Address Information - Postcode|3343 LD|
|Address Information - PlaceOfResidence|Hendrik-Ido-Ambacht|
|Address Information - Municipality||
|Address Information - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|Address Information - AdditionalInformation|Boven de bakkerij|
|Address Information - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|
|Contact Information - TelephoneNumbers - TelephoneNumber|+31600112233|
|Contact Information - TelephoneNumbers - TelecomType|Mobiel telefoonnummer (code 'MC' from code system 'AddressUse')|
|Contact Information - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|
|Contact Information - TelephoneNumbers - Comment||
|Contact Information - EmailAddresses - EmailAddress|<josie.vandekas-gerard@test.com>|
|Contact Information - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|
|PatientIdentificationNumber|220284234 (in identifier system 'Burgerservicenummer')|
|DateOfBirth|08-02-1979|
|Gender|Vrouw (code 'F' from code system 'AdministrativeGender')|
|MultipleBirthIndicator||
|DeathIndicator|Nee|
|DateOfDeath||

### 3.2 Contactpersoon: Karel van de Kas

|Veld|Waarde|
|:--|:--|
|Name Information - FirstNames|Karel|
|Name Information - Initials|K.A.S.|
|Name Information - GivenName||
|Name Information - NameUsage|Eigen geslachtsnaam (code 'NL1' from code system 'NaamGebruik')|
|Name Information - LastName - Prefix|van de|
|Name Information - LastName - LastName|Kas|
|Name Information - LastNamePartner - PartnerPrefix||
|Name Information - LastNamePartner - PartnerLastName||
|Name Information - Titles|MSc|
|Address Information - Street|Langeweg|
|Address Information - HouseNumber|21|
|Address Information - HouseNumberLetter||
|Address Information - HouseNumberAddition||
|Address Information - HouseNumberIndication|Bij (code 'by' from code system 'AanduidingBijHuisnummer')|
|Address Information - Postcode|3343 LD|
|Address Information - PlaceOfResidence|Hendrik-Ido-Ambacht|
|Address Information - Municipality||
|Address Information - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|Address Information - AdditionalInformation|Boven de bakkerij|
|Address Information - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|
|Contact Information - TelephoneNumbers - TelephoneNumber|+31611112222|
|Contact Information - TelephoneNumbers - TelecomType|Mobiel telefoonnummer (code 'MC' from code system 'AddressUse')|
|Contact Information - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|
|Contact Information - TelephoneNumbers - Comment|Bereikbaar op werkdagen tussen 9.00 en 17.00 uur|
|Contact Information - EmailAddresses - EmailAddress|<karel.vandekas@yohoo.com>|
|Contact Information - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|
|Role|Eerste relatie/contactpersoon (code '01' from code system 'COD472-VEKT')-|
|Role|Mantelzorger (code '100001' from code system 'ExtraRolcodes')|
|Relationship||

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 4. MedMij Core: Betaler

### 4.1 Payer: Josie van de Kas-Gérard

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|506d2f7d-8f65-45e9-8329-267a4417461b (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|PayerPerson - PayerName|Josie van de Kas-Gérard|
|PayerPerson - BankInformation - BankName|Knab Bank|
|PayerPerson - BankInformation - BankCode|KNABNL2H|
|PayerPerson - BankInformation - AccountNumber|NL27KNAB0648795462|
|InsuranceCompany - Insurance - StartDateTime||
|InsuranceCompany - Insurance - EndDateTime||
|InsuranceCompany - Insurance - InsuranceType||
|InsuranceCompany - IdentificationNumber||
|InsuranceCompany - OrganizationName||
|InsuranceCompany - InsurantNumber||
|AddressInformation - Street|Langeweg|
|AddressInformation - HouseNumber|21|
|AddressInformation - HouseNumberLetter||
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication|Bij (code 'by' from code system 'AanduidingBijHuisnummer')|
|AddressInformation - Postcode|3343 LD|
|AddressInformation - PlaceOfResidence|Hendrik-Ido-Ambacht|
|AddressInformation - Municipality||
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation|Boven de Bakkerij|
|AddressInformation - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31600112233|
|ContactInformation - TelephoneNumbers - TelecomType|Mobiel telefoonnummer (code 'MC' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress|<josie.vandekas-gerard@test.com>|
|ContactInformation - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|

### 4.2 Payer: Zorgkantoor Versaille

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|a42deef3-60b7-4223-9e64-b7bc0b6e3223 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|PayerPerson - PayerName||
|PayerPerson - BankInformation - BankName||
|PayerPerson - BankInformation - BankCode||
|PayerPerson - BankInformation - AccountNumber||
|InsuranceCompany - Insurance - StartDateTime|01-01-2025|
|InsuranceCompany - Insurance - EndDateTime|01-01-2026|
|InsuranceCompany - Insurance - InsuranceType|Basis (code 'B' from code system 'Verzekeringssoort')|
|InsuranceCompany - IdentificationNumber|9901 (in identifier system 'UZOVI')|
|InsuranceCompany - OrganizationName|Zorgkantoor Versaille|
|InsuranceCompany - InsurantNumber|12349978|
|AddressInformation - Street|Groot Heiligland|
|AddressInformation - HouseNumber|62|
|AddressInformation - HouseNumberLetter||
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication||
|AddressInformation - Postcode|2011 ES|
|AddressInformation - PlaceOfResidence|Haarlem|
|AddressInformation - Municipality||
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation||
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - TelephoneNumber|0235555775|
|ContactInformation - TelephoneNumbers - TelecomType||
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress||
|ContactInformation - EmailAddresses - EmailAddressType||

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 5. MedMij Core: Behandeldoel

### 5.1 Treatment Objective: Gingivitis/tandvleesontsteking behandelen

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|d2c42a42-f050-4974-b921-b3336dc2ff7c (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Dental care '64|
|EffectiveDateTime|31-05-2025|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen'), Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|
|DesiredHealthcareResult|Gingivitis/tandvleesontsteking behandelen|
|DesiredHealthCondition - StatusName||
|DesiredHealthCondition - StatusValue||
|DesiredHealthCondition - StatusDate||
|DesiredHealthCondition - Comment||
|DesiredHealthCondition - MedicalDevice||
|Problem||
|Priority|Hoge prioriteit (code 'high-priority' from code system 'GoalPriority')|

### 5.2 Treatment Objective: Cariës linksonderhoektand restaureren

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|1a56adb6-cb4c-465b-a8e3-1cc99de9f981 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Dental care '64|
|EffectiveDateTime|31-05-2025|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|DesiredHealthcareResult|Cariës linksonderhoektand restaureren|
|DesiredHealthCondition - StatusName||
|DesiredHealthCondition - StatusValue||
|DesiredHealthCondition - StatusDate||
|DesiredHealthCondition - Comment||
|DesiredHealthCondition - MedicalDevice||
|Problem||
|Priority|Hoge prioriteit (code 'high-priority' from code system 'GoalPriority')|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 6. MedMij Core: Health Professional (referentiedata)

### 6.1 Health Professional: T.A.N.D. de León

|Veld|Waarde|
|:--|:--|
|HealthProfessionalIdentificationNumber|12070100 (in identifier system 'BIG register inschrijvingsnummer')|
|NameInformation - FirstNames||
|NameInformation - Initials|T.A.N.D.|
|NameInformation - GivenName||
|NameInformation - NameUsage||
|NameInformation - LastName - Prefix|de|
|NameInformation - LastName - LastName|León|
|NameInformation - LastNamePartner - PartnerPrefix||
|NameInformation - LastNamePartner - PartnerLastName||
|NameInformation - Titles||
|Speciality|Tandartsen, algemeen practicus (code '1200' from code system 'Vektis AGB-medische specialismen')|
|Gender||
|AddressInformation - Street|Van Kijfhoekstraat|
|AddressInformation - HouseNumber|146|
|AddressInformation - HouseNumberLetter|bis|
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication||
|AddressInformation - Postcode|3341 SN|
|AddressInformation - PlaceOfResidence|Hendrik-Ido-Ambacht|
|AddressInformation - Municipality||
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation||
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31698765432|
|ContactInformation - TelephoneNumbers - TelecomType||
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress|<deleon@dentalcare64.nl>|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|
|HealthcareProvider|Dental care '64|
|HealthProfessionalRole||

### 6.2 Health Professional: S. Visser

|Veld|Waarde|
|:--|:--|
|HealthProfessionalIdentificationNumber|12102677 (in identifier system 'BIG register inschrijvingsnummer')|
|NameInformation - FirstNames||
|NameInformation - Initials|S.|
|NameInformation - GivenName||
|NameInformation - NameUsage||
|NameInformation - LastName - Prefix||
|NameInformation - LastName - LastName|Visser|
|NameInformation - LastNamePartner - PartnerPrefix||
|NameInformation - LastNamePartner - PartnerLastName||
|NameInformation - Titles||
|Speciality|Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|
|Gender|Vrouw (code 'F' from code system 'AdministrativeGender')|
|AddressInformation - Street|Van Kijfhoekstraat|
|AddressInformation - HouseNumber|146|
|AddressInformation - HouseNumberLetter|bis|
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication||
|AddressInformation - Postcode|3341 SN|
|AddressInformation - PlaceOfResidence|Hendrik-Ido-Ambacht|
|AddressInformation - Municipality||
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation||
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31601268734|
|ContactInformation - TelephoneNumbers - TelecomType||
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress|<visser@dentalcare64.nl>|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|
|HealthcareProvider|Dental care '64|
|HealthProfessionalRole||

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 7. MedMij Core: Healthcare Provider (referentiedata)

### 7.1 Healthcare Provider: Dental care '64

|Veld|Waarde|
|:--|:--|
|HealthcareProviderIdentificationNumber|12007338 (in identifier system 'Vektis AGB-zorgverlener tabel')|
|OrganizationName|Dental Care '64|
|DepartmentSpeciality|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31786819000|
|ContactInformation - TelephoneNumbers - TelecomType||
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress|<contact@dentalcare64.nl>|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|
|AddressInformation - Street|Van Kijfhoekstraat|
|AddressInformation - HouseNumber|146|
|AddressInformation - HouseNumberLetter|bis|
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication||
|AddressInformation - Postcode|3341 SN|
|AddressInformation - PlaceOfResidence|Hendrik-Ido-Ambacht|
|AddressInformation - Municipality||
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation||
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|
|OrganizationType||
|OrganizationLocation - LocationName||
|OrganizationLocation - LocationNumber||

### 7.2 Healthcare Provider: Praktijklocatie '64

|Veld|Waarde|
|:--|:--|
|HealthcareProviderIdentificationNumber||
|OrganizationName|Praktijklocatie '64|
|DepartmentSpeciality||
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31781234567|
|ContactInformation - TelephoneNumbers - TelecomType||
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress||
|ContactInformation - EmailAddresses - EmailAddressType||
|AddressInformation - Street|Van Kijfhoekstraat|
|AddressInformation - HouseNumber|146|
|AddressInformation - HouseNumberLetter|bis|
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication||
|AddressInformation - Postcode|3341 SN|
|AddressInformation - PlaceOfResidence|Hendrik-Ido-Ambacht|
|AddressInformation - Municipality||
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation||
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|
|OrganizationType||
|OrganizationLocation - LocationName||
|OrganizationLocation - LocationNumber||

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 8. Verzamelen Mondzorg: Cariësrisico

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|66962541-3f96-4583-94ae-8596458a0f33 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Dental care '64|
|EffectiveDateTime|31-05-2025 10:30|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|CariesRiskValue|verhoogd (code '35105006' from code system 'SNOMED CT')|
|Performer|T.A.N.D. de León, Tandarts|
|Comment|Advies: 1x per dag flossen en 2x per dag 2minuten poetsen.|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 9. Verzamelen Mondzorg: Dental Fitness

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|4620afb4-0c01-4715-b351-d7aabdd0ba10 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Dental care '64|
|EffectiveDateTime|31-05-2025 10:15|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|DentalFitnessValue|klasse 2 (code '258393007' from code system 'SNOMED CT')|
|Performer|T.A.N.D. de León, Tandarts|
|Comment|Actieve cariës en gingivitis; restauratieve behandeling gepland.|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 10. Verzamelen Mondzorg: Mondhygiëne

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|12b92f41-ea63-4967-85b1-be1f944ff2e5 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Dental care '64|
|EffectiveDateTime|31-05-2025 10:45|
|CareType|Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|
|OralHygieneValue|zeer slecht (code '1336219002' from code system 'SNOMED CT')|
|Performer|S. Visser, Mondhygiënist|
|Comment||

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 11. Verzamelen Mondzorg: Parafunctionele activiteit

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|63437bbb-1be5-4abd-bb8f-da6fd2eb7242 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Dental care '64|
|EffectiveDateTime|31-05-2025 10:10|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ParafunctionalActivityValue|Kaakklemmen tijdens slaap|
|Performer|T.A.N.D. de León, Tandarts|
|Comment||

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 12. Verzamelen Mondzorg: Periodieke Parodontale Screening-score

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|2f38f4ad-9d98-40cc-ba0b-1809c16f0a98 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Dental care '64|
|EffectiveDateTime|31-05-2025 10:05|
|CareType|Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|
|PeriodicPeriodontalScreeningScoreValue|Pockets 4-5 millimeter = mogelijk in orde (code 'ppsscore2' from code system 'PeriodicPeriodontalScreeningScore')|
|Performer|S. Visser, Mondhygiënist|
|Comment|Mogelijke parodontale vervolgbehandeling, in de gaten houden; gingivitis bij zeer slechte mondhygiëne|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)

## 13. Verzamelen Mondzorg: Verrichting

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|f43b439a-6698-4b53-908d-2bd6ee4ce1b8 (in identifier system '<https://dental-care-64.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Dental care '64|
|StartDateTime|31-05-2025 09:00|
|EndDateTime|31-05-2025 09:45|
|CareType|Tandartsen (code '1200' from code system 'Vektis AGB-medische specialismen')|
|ProcedureType|Tweevlaksvulling composiet (code 'V92' from code system 'Vektis Prestatiecodelijst Mondzorg')|
|ProcedureMethod|Aanbrengen / plaatsen (code '360030002' from code system 'SNOMED CT')|
|ProcedureAnatomicalLocation - Location|tand en/of kies (code '38199008' from code system 'SNOMED CT')|
|ProcedureAnatomicalLocation - Laterality|Links (code '7771000' from code system 'SNOMED CT')|
|Indication - ProblemType|Diagnose (code '282291009' from code system 'SNOMED CT')|
|Indication - ProblemName|gaatje in je tand of kies (code '80967001' from code system 'SNOMED CT')|
|Indication - FurtherSpecificationProblemName|Cariës linksonderhoektand|
|Indication - ProblemAnatomicalLocation - Location|tand en/of kies (code '38199008' from code system 'SNOMED CT')|
|Indication - ProblemAnatomicalLocation - Laterality|Links (code '7771000' from code system 'SNOMED CT')|
|Indication - ProblemStartDate|31-05-2025 10:00|
|Indication - ProblemEndDate||
|Indication - ProblemStatus|Actueel (code '55561003' from code system 'SNOMED CT')|
|Indication - VerificationStatus|Bevestigd (code '410605003' from code system 'SNOMED CT')|
|Indication - Comment|Actieve cariës vastgesteld tijdens periodiek preventief onderzoek. Restauratieve behandeling (tweevlaksvulling) en preventief advies besproken.|
|Location|Praktijklocatie '64|
|Performer|T.A.N.D. de León, Tandarts|

[Terug naar boven](#testdossier1-xxx_vandekas-gérard)
