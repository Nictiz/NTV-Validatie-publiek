# Testdossier3-XXX_vandeStok

Bron: [MedMij R4 DentalCare IG — versie 1.0.0-rc.2](https://simplifier.net/guide/medmij-r4-dentalcare-ig/Home/Test-Material/Test-material-scenario-3?version=1.0.0-rc.2)

[1. MedMij Core: ASA-score 1.0.0-rc3](#1-medmij-core-asa-score)<br>
[2. MedMij Core: Contact 1.0.0-rc3](#2-medmij-core-contact)<br>
[3. MedMij Core: Patiënt 1.0.0-rc.3](#3-medmij-core-patiënt)<br>
[3.1 Patiënt: Beer van de stok](#31-patiënt-beer-van-de-stok)<br>
[3.2 Contactpersoon: Piet Klaas](#32-contactpersoon-piet-klaas)<br>
[4. MedMij Core: Betaler 1.0.0-rc3](#4-medmij-core-betaler)<br>
[4.1 Payer: Berend van de Stok](#41-payer-berend-van-de-stok)<br>
[4.2 Payer: Verzekeraar Helderzicht](#42-payer-verzekeraar-helderzicht)<br>
[5. MedMij Core: Behandeldoel 1.0.0-rc3](#5-medmij-core-behandeldoel)<br>
[5.1 Treatment Objective: Trekken snijtand linksboven](#51-treatment-objective-trekken-snijtand-linksboven)<br>
[5.2 Treatment Objective: Wortelpuntoperatie (apexresectie)](#52-treatment-objective-wortelpuntoperatie-apexresectie)<br>
[5.3 Treatment Objective: Gewenste gezondheidstoestand: kan kauwen, specifiek doel: geen probleem met kauwen](#53-treatment-objective-gewenste-gezondheidstoestand-kan-kauwen-specifiek-doel-geen-probleem-met-kauwen)<br>
[6. MedMij Core: Health Professional data 1.0.0-rc.3 (referentiedata)](#6-medmij-core-health-professional-referentiedata)<br>
[7. MedMij Core: Healthcare Provider 1.0.0-rc.3 (referentiedata)](#7-medmij-core-healthcare-provider-referentiedata)<br>
[8. Verzamelen Mondzorg: Cariësrisico 1.0.0-rc2](#8-verzamelen-mondzorg-cariësrisico)<br>
[9. Verzamelen Mondzorg: Dental Fitness 1.0.0-rc2 - niet aanwezig](#9-verzamelen-mondzorg-dental-fitness---niet-aanwezig)<br>
[10. Verzamelen Mondzorg: Mondhygiëne 1.0.0-rc2](#10-verzamelen-mondzorg-mondhygiëne)<br>
[11. Verzamelen Mondzorg: Parafunctionele activiteit 1.0.0-rc2](#11-verzamelen-mondzorg-parafunctionele-activiteit)<br>
[12. Verzamelen Mondzorg: Periodieke Parodontale Screening-score 1.0.0-rc2](#12-verzamelen-mondzorg-periodieke-parodontale-screening-score)<br>
[13. Verzamelen Mondzorg: Verrichting 1.0.0-rc2](#13-verzamelen-mondzorg-verrichting)

## 1. MedMij Core: ASA-score

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|0892c80d-df37-438a-ae24-20243feec745 (in identifier system '<https://orthodontiepraktijk-dijkstra.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Orthodontiepraktijk Dijkstra|M (OrganizationName, Health Provider)|M|
|EffectiveDateTime|01-01-2024 10:43|M|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|ASAScoreValue|ASA-score 3 (code '413497009' from code system 'SNOMED CT')|M|M|
|Performer|B. Dijkstra, Orthodontist|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Allergisch voor gluten, heeft nierziekte en bloedarmoede|M|M|

[Terug naar boven](#testdossier3-xxx_vandestok)

## 2. MedMij Core: Contact

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|bb9c5cf0-25e5-47e4-a9a9-350ec964fc6d (in identifier system '<https://orthodontiepraktijk-dijkstra.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider||M (OrganizationName, Health Provider)|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|ContactType|Poliklinisch (code 'AMB' from code system 'ActCode')|M|M|
|ContactWith|B. Dijkstra, Orthodontist|S (NameInformation & Speciality, Health Professional)|M|
|Location|Orthodontiepraktijk Dijkstra|M  (OrganizationName, Health Provider)|M|
|StartDateTime|01-08-2025 09:00|M|M|
|EndDateTime|01-08-2025 09:30|M|M|
|ContactReason - Problem||S|M|
|ContactReason - Procedure||S|M|
|ContactReason - DeviatingResult||S|M|
|ContactReason - CommentContactReason||M|M|
|Origin||-|M|
|Destination||-|M|

[Terug naar boven](#testdossier3-xxx_vandestok)

## 3. MedMij Core: Patiënt

### 3.1 Patiënt: Beer van de stok

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|NameInformation - FirstNames|Berend|M|M|
|NameInformation - Initials||M|M|
|NameInformation - GivenName|Beer|M|M|
|NameInformation - NameUsage||M|M|
|NameInformation - LastName - Prefix|van de|M|M|
|NameInformation - LastName - LastName|Stok|M|M|
|NameInformation - LastNamePartner - PartnerPrefix||M|M|
|NameInformation - LastNamePartner - PartnerLastName||M|M|
|NameInformation - Titles||M|M|
|AddressInformation - Street|Bloemstraat|-|M|
|AddressInformation - HouseNumber|25|-|M|
|AddressInformation - HouseNumberLetter||-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|5678 BB|-|M|
|AddressInformation - PlaceOfResidence|Bergen op Zoom|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31687654321|M|M|
|ContactInformation - TelephoneNumbers - TelecomType|Mobiel telefoonnummer (code 'MC' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - Comment||M|M|
|ContactInformation - EmailAddresses - EmailAddress|<berendvandestok@gmail.com>|M|M|
|ContactInformation - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|M|M|
|PatientIdentificationNumber|999998304 (in identifier system 'Burgerservicenummer')|M|M|
|DateOfBirth|04-05-1980|M|M|
|Gender|Man (code 'M' from code system 'AdministrativeGender')|-|M|
|MultipleBirthIndicator||-|M|
|DeathIndicator|Nee|-|M|
|DateOfDeath||-|M|

### 3.2 Contactpersoon: Piet Klaas

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|NameInformation - FirstNames|Piet|M|M|
|NameInformation - Initials||M|M|
|NameInformation - GivenName||M|M|
|NameInformation - NameUsage||M|M|
|NameInformation - LastName - Prefix||M|M|
|NameInformation - LastName - LastName|Klaas|M|M|
|NameInformation - LastNamePartner - PartnerPrefix||M|M|
|NameInformation - LastNamePartner - PartnerLastName||M|M|
|NameInformation - Titles||M|M|
|AddressInformation - Street||-|M|
|AddressInformation - HouseNumber||-|M|
|AddressInformation - HouseNumberLetter||-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode||-|M|
|AddressInformation - PlaceOfResidence||-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country||-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType||-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber||M|M|
|ContactInformation - TelephoneNumbers - TelecomType||M|M|
|ContactInformation - TelephoneNumbers - NumberType||M|M|
|ContactInformation - TelephoneNumbers - Comment||M|M|
|ContactInformation - EmailAddresses - EmailAddress||M|M|
|ContactInformation - EmailAddresses - EmailAddressType||M|M|
|Role|Eerste relatie/contactpersoon (code '01' from code system 'COD472-VEKT')|-|M|
|Relationship|Vader (code 'FTH' from code system 'RoleCode')|-|M|

[Terug naar boven](#testdossier3-xxx_vandestok)

## 4. MedMij Core: Betaler

### 4.1 Payer: Berend van de Stok

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|d2987f88-2494-4bf5-aca4-7838c0d84d54 (in identifier system '<https://orthodontiepraktijk-dijkstra.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|PayerPerson - PayerName|Berend van de Stok|M|M|
|PayerPerson - BankInformation - BankName|ABNA|M|M|
|PayerPerson - BankInformation - BankCode|ABNA00NL|M|M|
|PayerPerson - BankInformation - AccountNumber|NL00ABNA0001234567|M|M|
|InsuranceCompany - Insurance - StartDateTime||*Zie 4.2*|M|
|InsuranceCompany - Insurance - EndDateTime||*Zie 4.2*|M|
|InsuranceCompany - Insurance - InsuranceType||*Zie 4.2*|M|
|InsuranceCompany - IdentificationNumber||*Zie 4.2*|M|
|InsuranceCompany - OrganizationName||*Zie 4.2*|M|
|InsuranceCompany - InsurantNumber||*Zie 4.2*|M|
|AddressInformation - Street|Bloemstraat|M|M|
|AddressInformation - HouseNumber|25|M|M|
|AddressInformation - HouseNumberLetter||M|M|
|AddressInformation - HouseNumberAddition||M|M|
|AddressInformation - HouseNumberIndication||M|M|
|AddressInformation - Postcode|5678 BB|M|M|
|AddressInformation - PlaceOfResidence|Bergen op Zoom|M|M|
|AddressInformation - Municipality||M|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|M|M|
|AddressInformation - AdditionalInformation||M|M|
|AddressInformation - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31687654321|M|M|
|ContactInformation - TelephoneNumbers - TelecomType|Mobiel telefoonnummer (code 'MC' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - Comment||M|M|
|ContactInformation - EmailAddresses - EmailAddress|<berendvandestok@gmail.com>|M|M|
|ContactInformation - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|M|M|

### 4.2 Payer: Verzekeraar Helderzicht

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|27c25ab9-9ec7-4f2e-b125-adad8694ca1f (in identifier system '<https://orthodontiepraktijk-dijkstra.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|PayerPerson - PayerName||*Zie 4.1*|M|
|PayerPerson - BankInformation - BankName||*Zie 4.1*|M|
|PayerPerson - BankInformation - BankCode||*Zie 4.1*|M|
|PayerPerson - BankInformation - AccountNumber||*Zie 4.1*|M|
|InsuranceCompany - Insurance - StartDateTime|01-01-2024|M|M|
|InsuranceCompany - Insurance - EndDateTime|01-01-2026|M|M|
|InsuranceCompany - Insurance - InsuranceType|Tandverzekering (los) (code 'T' from code system 'Verzekeringssoort')|M|M|
|InsuranceCompany - IdentificationNumber||M|M|
|InsuranceCompany - OrganizationName|Verzekeraar Helderzicht|M|M|
|InsuranceCompany - InsurantNumber|12345679|M|M|
|AddressInformation - Street|Parksingel|M|M|
|AddressInformation - HouseNumber|8|M|M|
|AddressInformation - HouseNumberLetter||M|M|
|AddressInformation - HouseNumberAddition||M|M|
|AddressInformation - HouseNumberIndication||M|M|
|AddressInformation - Postcode|9995 XX|M|M|
|AddressInformation - PlaceOfResidence|Den Helder|M|M|
|AddressInformation - Municipality||M|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|M|M|
|AddressInformation - AdditionalInformation||M|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber||M|M|
|ContactInformation - TelephoneNumbers - TelecomType||M|M|
|ContactInformation - TelephoneNumbers - NumberType||M|M|
|ContactInformation - TelephoneNumbers - Comment||M|M|
|ContactInformation - EmailAddresses - EmailAddress||M|M|
|ContactInformation - EmailAddresses - EmailAddressType||M|M|

[Terug naar boven](#testdossier3-xxx_vandestok)

## 5. MedMij Core: Behandeldoel

### 5.1 Treatment Objective: Trekken snijtand linksboven

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|fa406aee-3588-4c45-b282-c4a3fb5464de (in identifier system '<https://orthodontiepraktijk-dijkstra.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider||M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime||M|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|DesiredHealthcareResult|Trekken snijtand linksboven|M|M|
|DesiredHealthCondition - StatusName||M|M|
|DesiredHealthCondition - StatusValue||M|M|
|DesiredHealthCondition - StatusDate||M|M|
|DesiredHealthCondition - Comment||M|M|
|DesiredHealthCondition - MedicalDevice||C|M|
|Problem|Malocclusie met scheefstand van de snijtand linksboven|S|M|
|Priority|Hoge prioriteit (code 'high-priority' from code system 'GoalPriority')|C|M|

#### 5.1.1. Problem: Malocclusie met scheefstand van de snijtand linksboven (referentiedata)

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|ProblemType|Diagnose (code '282291009' from code system 'SNOMED CT')|-|M|
|ProblemName|malocclusie van tanden en/of kiezen (code '47944004' from code system 'SNOMED CT')|S|M|
|FurtherSpecificationProblemName|Malocclusie met scheefstand van de snijtand linksboven|-|M|
|ProblemAnatomicalLocation - Location|bovenste tandboog (code '39481002' from code system 'SNOMED CT')|-|M|
|ProblemAnatomicalLocation - Laterality||-|M|
|ProblemStartDate|15-11-2023|-|M|
|ProblemEndDate||-|M|
|ProblemStatus|Actueel (code '55561003' from code system 'SNOMED CT')|-|M|
|VerificationStatus|Bevestigd (code '410605003' from code system 'SNOMED CT')|-|M|
|Comment|Malocclusie met scheefstand van de snijtand linksboven; orthodontische behandeling met vaste beugel gepland na paro-stabilisatie en extractie.|-|M|

### 5.2 Treatment Objective: Wortelpuntoperatie (apexresectie)

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|594f942b-f84f-43db-85e8-f473b7187428 (in identifier system '<https://orthodontiepraktijk-dijkstra.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider||M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime||M|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|DesiredHealthcareResult|Wortelpuntoperatie (apexresectie)|M|M|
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
|IdentificationNumber|9fe343ae-b170-4a5f-9491-9fb9eaebca23 (in identifier system '<https://orthodontiepraktijk-dijkstra.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider||M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime||M|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|DesiredHealthcareResult||M|M|
|DesiredHealthCondition - StatusName|kan kauwen (code '288919008' from code system 'SNOMED CT')|M|M|
|DesiredHealthCondition - StatusValue|geen probleem met kauwen (code '162019007' from code system 'SNOMED CT')|M|M|
|DesiredHealthCondition - StatusDate|01-08-2025|M|M|
|DesiredHealthCondition - Comment|Na extractie snijtand linksboven en orthodontische behandeling met vaste beugel moet het kauwen weer klachtenvrij zijn.|M|M|
|DesiredHealthCondition - MedicalDevice|Vaste multibracket-beugel bovenboog|C|M|
|Problem|Malocclusie met scheefstand van de snijtand linksboven|S|M|
|Priority|Hoge prioriteit (code 'high-priority' from code system 'GoalPriority')|C|M|

#### 5.3.1 Medical Device: Vaste multibracket-beugel bovenboog (referentiedata)

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|Product - ProductID|(01)08712345678906(11)240115(17)290115(10)ORTHO24A(21)BVDS0001|-|M|
|Product - ProductType|orthodontische apparatuur (code '25742001' from code system 'SNOMED CT')|-|M|
|ProductDescription|Vaste multibracket-beugel voor de bovenboog|C|M|
|AnatomicalLocation - Location|bovenste tandboog (code '39481002' from code system 'SNOMED CT')|-|M|
|AnatomicalLocation - Laterality||-|M|
|Indication|Malocclusie met scheefstand van de snijtand linksboven|-|M|
|StartDate|01-02-2024|-|M|
|EndDate|01-08-2025|-|M|
|Comment|Vaste multibracket-beugel in de bovenboog geplaatst na paro-stabilisatie en extractie; controle elke zes weken.|-|M|
|Location|Orthodontiepraktijk Dijkstra|-|M|
|HealthProfessional|B. Dijkstra, Orthodontist|-|M|

[Terug naar boven](#testdossier3-xxx_vandestok)

## 6. MedMij Core: Health Professional (referentiedata)

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|HealthProfessionalIdentificationNumber|12000003 (in identifier system 'BIG register inschrijvingsnummer')|-|M|
|NameInformation - FirstNames||S|M|
|NameInformation - Initials|B.|S|M|
|NameInformation - GivenName||S|M|
|NameInformation - NameUsage||S|M|
|NameInformation - LastName - Prefix||S|M|
|NameInformation - LastName - LastName|Dijkstra|S|M|
|NameInformation - LastNamePartner - PartnerPrefix||S|M|
|NameInformation - LastNamePartner - PartnerLastName||S|M|
|NameInformation - Titles||S|M|
|Speciality|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|S|M|
|Gender||-|M|
|AddressInformation - Street|Stationsstraat|-|M|
|AddressInformation - HouseNumber|18|-|M|
|AddressInformation - HouseNumberLetter||-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|4611 XX|-|M|
|AddressInformation - PlaceOfResidence|Bergen op Zoom|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31612345604|-|M|
|ContactInformation - TelephoneNumbers - TelecomType||-|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - Comment||-|M|
|ContactInformation - EmailAddresses - EmailAddress|<dijkstra@orthodontiedijkstra.nl>|-|M|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|-|M|
|HealthcareProvider|Orthodontiepraktijk Dijkstra|-|M|
|HealthProfessionalRole||-|M|

[Terug naar boven](#testdossier3-xxx_vandestok)

## 7. MedMij Core: Healthcare Provider (referentiedata)

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|HealthcareProviderIdentificationNumber|13004567 (in identifier system 'Vektis AGB-zorgverlener tabel')|-|M|
|OrganizationName|Orthodontiepraktijk Dijkstra|M|M|
|DepartmentSpeciality|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|0164123456|-|M|
|ContactInformation - TelephoneNumbers - TelecomType||-|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - Comment||-|M|
|ContactInformation - EmailAddresses - EmailAddress|<info@orthodontiedijkstra.nl>|-|M|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|-|M|
|AddressInformation - Street|Stationsstraat|-|M|
|AddressInformation - HouseNumber|18|-|M|
|AddressInformation - HouseNumberLetter||-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|4611 XX|-|M|
|AddressInformation - PlaceOfResidence|Bergen op Zoom|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|-|M|
|OrganizationType||-|M|
|OrganizationLocation - LocationName||-|M|
|OrganizationLocation - LocationNumber||-|M|

[Terug naar boven](#testdossier3-xxx_vandestok)

## 8. Verzamelen Mondzorg: Cariësrisico

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|7d351e57-3ee3-4a7c-8e93-2c3789d0314a (in identifier system '<https://orthodontiepraktijk-dijkstra.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Orthodontiepraktijk Dijkstra|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|01-01-2024 10:43|M|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|CariesRiskValue|verhoogd (code '35105006' from code system 'SNOMED CT')|M|M|
|Performer|B. Dijkstra, Orthodontist|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Verhoogd risico mede i.v.m. comorbiditeit (nierziekte, bloedarmoede).|M|M|

[Terug naar boven](#testdossier3-xxx_vandestok)

## 9. Verzamelen Mondzorg: Dental Fitness - niet aanwezig

[Terug naar boven](#testdossier3-xxx_vandestok)

## 10. Verzamelen Mondzorg: Mondhygiëne

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|f8d64a19-1350-4c20-9567-9395b8ba0978 (in identifier system '<https://orthodontiepraktijk-dijkstra.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Orthodontiepraktijk Dijkstra|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|01-01-2024 10:43|M|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen'), Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|-|M|
|OralHygieneValue|goed (code '20572008' from code system 'SNOMED CT')|M|M|
|Performer|B. Dijkstra, Orthodontist|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Goede mondhygiëne; eerdere parodontitis met stabiele restpockets.|M|M|

[Terug naar boven](#testdossier3-xxx_vandestok)

## 11. Verzamelen Mondzorg: Parafunctionele activiteit

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|87ecdf20-f2b0-4024-aaf7-67548be399a4 (in identifier system '<https://orthodontiepraktijk-dijkstra.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Orthodontiepraktijk Dijkstra|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|01-01-2024 10:43|M|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|ParafunctionalActivityValue|Tanden knarsen tijdens slaap|M|M|
|Performer|B. Dijkstra, Orthodontist|S (NameInformation & Speciality, Health Professional)|M|
|Comment||M|M|

[Terug naar boven](#testdossier3-xxx_vandestok)

## 12. Verzamelen Mondzorg: Periodieke Parodontale Screening-score

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|04f2e128-5ce8-491f-b518-b6afe4c69447 (in identifier system '<https://orthodontiepraktijk-dijkstra.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Orthodontiepraktijk Dijkstra|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|01-01-2024 10:43|M|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|PeriodicPeriodontalScreeningScoreValue|Pockets groter dan of gelijk aan 6 millimeter = wellicht niet in orde (code 'ppsscore3' from code system 'PeriodicPeriodontalScreeningScore')|M|M|
|Performer|B. Dijkstra, Orthodontist|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Verwezen naar paro; orthodontische behandeling pas na paro-stabilisatie (jan–feb 2024).|M|M|

[Terug naar boven](#testdossier3-xxx_vandestok)

## 13. Verzamelen Mondzorg: Verrichting

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|1b48b2b6-2a04-41b6-a86b-06652937a253 (in identifier system '<https://orthodontiepraktijk-dijkstra.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Orthodontiepraktijk Dijkstra|M (OrganizationName, Health Provider)|M|
|StartDateTime|01-01-2024|M|M|
|EndDateTime||M|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|ProcedureType|Eerste consult (code 'F121A' from code system 'Vektis Prestatiecodelijst Mondzorg')|M|M|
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
|Location|Orthodontiepraktijk Dijkstra|M (OrganizationName, Health Provider)|M|
|Performer|B. Dijkstra, Orthodontist|S (NameInformation & Speciality, Health Professional)|M|

[Terug naar boven](#testdossier3-xxx_vandestok)
