# Testdossier3-XXX_Kuiper

Bron: [MedMij R4 DentalCare IG — versie 1.0.0-rc.2](https://simplifier.net/guide/medmij-r4-dentalcare-ig/Home/Test-Material/Test-material-scenario-3?version=1.0.0-rc.2)

[1. MedMij Core: ASA-score 1.0.0-rc3](#1-medmij-core-asa-score)<br>
[2. MedMij Core: Contact 1.0.0-rc3](#2-medmij-core-contact)<br>
[3. MedMij Core: Patiënt 1.0.0-rc.3](#3-medmij-core-patiënt)<br>
[3.1 Patiënt: Sam Kuiper](#31-patiënt-sam-kuiper)<br>
[3.2 Contactpersoon: Tineke Kuiper](#32-contactpersoon-tineke-kuiper)<br>
[4. MedMij Core: Betaler 1.0.0-rc3](#4-medmij-core-betaler)<br>
[4.1 Payer: Sam Kuiper](#41-payer-sam-kuiper)<br>
[4.2 Payer: Verzekeraar Levenslang](#42-payer-verzekeraar-levenslang)<br>
[5. MedMij Core: Behandeldoel 1.0.0-rc3](#5-medmij-core-behandeldoel)<br>
[5.1 Treatment Objective: Trekken snijtand rechtsonder](#51-treatment-objective-trekken-snijtand-rechtsonder)<br>
[5.1.1. Problem: Malocclusie met scheefstand van de snijtand rechtsonder (referentiedata)](#511-problem-malocclusie-met-scheefstand-van-de-snijtand-rechtsonder-referentiedata)<br>
[5.2 Treatment Objective: Wortelpuntoperatie (apexresectie)](#52-treatment-objective-wortelpuntoperatie-apexresectie)<br>
[5.3 Treatment Objective: Gewenste gezondheidstoestand: kan kauwen, specifiek doel: geen probleem met kauwen](#53-treatment-objective-gewenste-gezondheidstoestand-kan-kauwen-specifiek-doel-geen-probleem-met-kauwen)<br>
[5.3.1 Medical Device: Transparante aligner onderboog (referentiedata)](#531-medical-device-transparante-aligner-onderboog-referentiedata)<br>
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
|IdentificationNumber|0b1de392-854f-4708-925c-01886f3ea4bf (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Orthodontiepraktijk Breekijzer B.V.|M (OrganizationName, Health Provider)|M|
|EffectiveDateTime|29-02-2024 10:43|M|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|ASAScoreValue|ASA-score 1 (code '413495001' from code system 'SNOMED CT')|M|M|
|Performer|A. Müller, Orthodontist|S (NameInformation & Speciality, Health Professional)|M|
|Comment||M|M|

[Terug naar boven](#testdossier3-xxx_kuiper)

## 2. MedMij Core: Contact

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|16ce5783-2f21-4c23-900c-7a7b6e5edbc0 (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider||M (OrganizationName, Health Provider)|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|ContactType|Poliklinisch (code 'AMB' from code system 'ActCode')|M|M|
|ContactWith|A. Müller, Orthodontist|S (NameInformation & Speciality, Health Professional)|M|
|Location|Orthodontiepraktijk Breekijzer B.V.|M  (OrganizationName, Health Provider)|M|
|StartDateTime|29-02-2024 09:00|M|M|
|EndDateTime|29-02-2024 09:30|M|M|
|ContactReason - Problem||S|M|
|ContactReason - Procedure||S|M|
|ContactReason - DeviatingResult||S|M|
|ContactReason - CommentContactReason||M|M|
|Origin||-|M|
|Destination||-|M|

[Terug naar boven](#testdossier3-xxx_kuiper)

## 3. MedMij Core: Patiënt

### 3.1 Patiënt: Sam Kuiper

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|NameInformation - FirstNames|Samantha|M|M|
|NameInformation - Initials||M|M|
|NameInformation - GivenName|Sam|M|M|
|NameInformation - NameUsage||M|M|
|NameInformation - LastName - Prefix||M|M|
|NameInformation - LastName - LastName|Kuiper|M|M|
|NameInformation - LastNamePartner - PartnerPrefix||M|M|
|NameInformation - LastNamePartner - PartnerLastName||M|M|
|NameInformation - Titles||M|M|
|AddressInformation - Street|Molendijk|-|M|
|AddressInformation - HouseNumber|6|-|M|
|AddressInformation - HouseNumberLetter||-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|6107 AA|-|M|
|AddressInformation - PlaceOfResidence|Stevensweert|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31475987635|M|M|
|ContactInformation - TelephoneNumbers - TelecomType||M|M|
|ContactInformation - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - Comment||M|M|
|ContactInformation - EmailAddresses - EmailAddress|<s.kuiper@yahoo.com>|M|M|
|ContactInformation - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|M|M|
|PatientIdentificationNumber|999991772 (in identifier system 'Burgerservicenummer')|M|M|
|DateOfBirth|11-11-2011|M|M|
|Gender|Other (code 'O' from code system 'AdministrativeGender')|-|M|
|MultipleBirthIndicator|Ja|-|M|
|DeathIndicator|Nee|-|M|
|DateOfDeath||-|M|

### 3.2 Contactpersoon: Tineke Kuiper

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|NameInformation - FirstNames|Tineke|M|M|
|NameInformation - Initials||M|M|
|NameInformation - GivenName||M|M|
|NameInformation - NameUsage||M|M|
|NameInformation - LastName - Prefix||M|M|
|NameInformation - LastName - LastName|Kuiper|M|M|
|NameInformation - LastNamePartner - PartnerPrefix||M|M|
|NameInformation - LastNamePartner - PartnerLastName||M|M|
|NameInformation - Titles||M|M|
|AddressInformation - Street|Molendijk|-|M|
|AddressInformation - HouseNumber|6|-|M|
|AddressInformation - HouseNumberLetter||-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|6107 AA|-|M|
|AddressInformation - PlaceOfResidence|Stevensweert|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType||-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31475987635|M|M|
|ContactInformation - TelephoneNumbers - TelecomType||M|M|
|ContactInformation - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - Comment||M|M|
|ContactInformation - EmailAddresses - EmailAddress|<t.kuiper@yahoo.nl>|M|M|
|ContactInformation - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|M|M|
|Role|Eerste relatie/contactpersoon (code '01' from code system 'COD472-VEKT')|-|M|
|Relationship|Oma (code 'GRMTH' from code system 'RoleCode')|-|M|

[Terug naar boven](#testdossier3-xxx_kuiper)

## 4. MedMij Core: Betaler

### 4.1 Payer: Sam Kuiper

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|c37ff4b8-0abf-44cb-962a-d071efbacb6c (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|PayerPerson - PayerName|Sam Kuiper|M|M|
|PayerPerson - BankInformation - BankName|ASN bank|M|M|
|PayerPerson - BankInformation - BankCode|ASNBNL21|M|M|
|PayerPerson - BankInformation - AccountNumber|NL88ASNB0157999289|M|M|
|InsuranceCompany - Insurance - StartDateTime||*Zie 4.2*|M|
|InsuranceCompany - Insurance - EndDateTime||*Zie 4.2*|M|
|InsuranceCompany - Insurance - InsuranceType||*Zie 4.2*|M|
|InsuranceCompany - IdentificationNumber||*Zie 4.2*|M|
|InsuranceCompany - OrganizationName||*Zie 4.2*|M|
|InsuranceCompany - InsurantNumber||*Zie 4.2*|M|
|AddressInformation - Street|Molendijk|M|M|
|AddressInformation - HouseNumber|6|M|M|
|AddressInformation - HouseNumberLetter||M|M|
|AddressInformation - HouseNumberAddition||M|M|
|AddressInformation - HouseNumberIndication||M|M|
|AddressInformation - Postcode|6107 AA|M|M|
|AddressInformation - PlaceOfResidence|Stevensweert|M|M|
|AddressInformation - Municipality||M|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|M|M|
|AddressInformation - AdditionalInformation||M|M|
|AddressInformation - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31475987635|M|M|
|ContactInformation - TelephoneNumbers - TelecomType||M|M|
|ContactInformation - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|M|M|
|ContactInformation - TelephoneNumbers - Comment||M|M|
|ContactInformation - EmailAddresses - EmailAddress|<skuiper@yahoo.com>|M|M|
|ContactInformation - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|M|M|

### 4.2 Payer: Verzekeraar Levenslang

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|9d16390a-949a-44ce-b6ee-a8ef65b2ef16 (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|PayerPerson - PayerName||*Zie 4.1*|M|
|PayerPerson - BankInformation - BankName||*Zie 4.1*|M|
|PayerPerson - BankInformation - BankCode||*Zie 4.1*|M|
|PayerPerson - BankInformation - AccountNumber||*Zie 4.1*|M|
|InsuranceCompany - Insurance - StartDateTime|01-01-2025|M|M|
|InsuranceCompany - Insurance - EndDateTime|01-01-2027|M|M|
|InsuranceCompany - Insurance - InsuranceType|Tandverzekering (los) (code 'T' from code system 'Verzekeringssoort')|M|M|
|InsuranceCompany - IdentificationNumber||M|M|
|InsuranceCompany - OrganizationName|Verzekeraar Levenslang|M|M|
|InsuranceCompany - InsurantNumber|653478|M|M|
|AddressInformation - Street|Achter Het Vleeshuis|M|M|
|AddressInformation - HouseNumber|26|M|M|
|AddressInformation - HouseNumberLetter||M|M|
|AddressInformation - HouseNumberAddition||M|M|
|AddressInformation - HouseNumberIndication||M|M|
|AddressInformation - Postcode|6211 GR|M|M|
|AddressInformation - PlaceOfResidence|Maastricht|M|M|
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

[Terug naar boven](#testdossier3-xxx_kuiper)

## 5. MedMij Core: Behandeldoel

### 5.1 Treatment Objective: Trekken snijtand rechtsonder

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|d865180d-cc15-4a33-908c-53f7fc945adb (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider||M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime||M|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|DesiredHealthcareResult|Trekken snijtand rechtsonder|M|M|
|DesiredHealthCondition - StatusName||M|M|
|DesiredHealthCondition - StatusValue||M|M|
|DesiredHealthCondition - StatusDate||M|M|
|DesiredHealthCondition - Comment||M|M|
|DesiredHealthCondition - MedicalDevice||C|M|
|Problem|Malocclusie met scheefstand van de snijtand rechtsonder|S|M|
|Priority|Hoge prioriteit (code 'high-priority' from code system 'GoalPriority')|C|M|

#### 5.1.1. Problem: Malocclusie met scheefstand van de snijtand rechtsonder (referentiedata)

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|ProblemType|Diagnose (code '282291009' from code system 'SNOMED CT')|-|M|
|ProblemName|malocclusie van tanden en/of kiezen (code '47944004' from code system 'SNOMED CT')|S|M|
|FurtherSpecificationProblemName|Malocclusie met scheefstand van de snijtand rechtsonder|-|M|
|ProblemAnatomicalLocation - Location|onderste tandboog (code '88176008' from code system 'SNOMED CT')|-|M|
|ProblemAnatomicalLocation - Laterality||-|M|
|ProblemStartDate|15-11-2023|-|M|
|ProblemEndDate||-|M|
|ProblemStatus|Actueel (code '55561003' from code system 'SNOMED CT')|-|M|
|VerificationStatus|Bevestigd (code '410605003' from code system 'SNOMED CT')|-|M|
|Comment|Malocclusie met scheefstand van de snijtand rechtsonder; orthodontische behandeling met transparante aligner gepland na paro-stabilisatie en extractie.|-|M|

### 5.2 Treatment Objective: Wortelpuntoperatie (apexresectie)

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|1c0f1aa9-78e6-4fae-bdef-e569520de7ad (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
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
|IdentificationNumber|f51b54cf-d589-4b35-9bf8-048a2506d9fe (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider||M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime||M|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|DesiredHealthcareResult||M|M|
|DesiredHealthCondition - StatusName|kan kauwen (code '288919008' from code system 'SNOMED CT')|M|M|
|DesiredHealthCondition - StatusValue|geen probleem met kauwen (code '162019007' from code system 'SNOMED CT')|M|M|
|DesiredHealthCondition - StatusDate|01-08-2025|M|M|
|DesiredHealthCondition - Comment|Na extractie snijtand rechtsonder en orthodontische behandeling met transparante aligner moet het kauwen weer klachtenvrij zijn.|M|M|
|DesiredHealthCondition - MedicalDevice|Transparante aligner onderboog|C|M|
|Problem|Malocclusie met scheefstand van de snijtand rechtsonder|S|M|
|Priority|Hoge prioriteit (code 'high-priority' from code system 'GoalPriority')|C|M|

#### 5.3.1 Medical Device: Transparante aligner onderboog (referentiedata)

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|Product - ProductID|(01)08712345678906(11)240115(17)290115(10)ORTHO24A(21)BVDS0001|-|M|
|Product - ProductType|orthodontische apparatuur (code '25742001' from code system 'SNOMED CT')|-|M|
|ProductDescription|Transparante aligner voor de onderboog|C|M|
|AnatomicalLocation - Location|onderste tandboog (code '88176008' from code system 'SNOMED CT')|-|M|
|AnatomicalLocation - Laterality||-|M|
|Indication|Malocclusie met scheefstand van de snijtand rechtsonder|-|M|
|StartDate|01-02-2024|-|M|
|EndDate|01-08-2025|-|M|
|Comment|Transparante aligner in de onderboog geplaatst na paro-stabilisatie en extractie; controle elke zes weken.|-|M|
|Location|Orthodontiepraktijk Breekijzer B.V.|-|M|
|HealthProfessional|A. Müller, Orthodontist|-|M|

[Terug naar boven](#testdossier3-xxx_kuiper)

## 6. MedMij Core: Health Professional (referentiedata)

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|HealthProfessionalIdentificationNumber|12000512 (in identifier system 'BIG register inschrijvingsnummer')|-|M|
|NameInformation - FirstNames||S|M|
|NameInformation - Initials|A.|S|M|
|NameInformation - GivenName||S|M|
|NameInformation - NameUsage||S|M|
|NameInformation - LastName - Prefix||S|M|
|NameInformation - LastName - LastName|Müller|S|M|
|NameInformation - LastNamePartner - PartnerPrefix||S|M|
|NameInformation - LastNamePartner - PartnerLastName||S|M|
|NameInformation - Titles||S|M|
|Speciality|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|S|M|
|Gender||-|M|
|AddressInformation - Street|Daalderweg|-|M|
|AddressInformation - HouseNumber|1|-|M|
|AddressInformation - HouseNumberLetter||-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|6109 AL|-|M|
|AddressInformation - PlaceOfResidence|Ohé en Laak|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31612345604|-|M|
|ContactInformation - TelephoneNumbers - TelecomType||-|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - Comment||-|M|
|ContactInformation - EmailAddresses - EmailAddress|<muller@orthodontie-breekijzer.nl>|-|M|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|-|M|
|HealthcareProvider|Orthodontiepraktijk Breekijzer B.V.|-|M|
|HealthProfessionalRole||-|M|

[Terug naar boven](#testdossier3-xxx_kuiper)

## 7. MedMij Core: Healthcare Provider (referentiedata)

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|HealthcareProviderIdentificationNumber|12005544 (in identifier system 'Vektis AGB-zorgverlener tabel')|-|M|
|OrganizationName|Orthodontiepraktijk Breekijzer B.V.|M|M|
|DepartmentSpeciality|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|ContactInformation - TelephoneNumbers - TelephoneNumber|0475222123|-|M|
|ContactInformation - TelephoneNumbers - TelecomType||-|M|
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|-|M|
|ContactInformation - TelephoneNumbers - Comment||-|M|
|ContactInformation - EmailAddresses - EmailAddress|<info@orthodontie-breekijzer.nl>|-|M|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|-|M|
|AddressInformation - Street|Daalderweg|-|M|
|AddressInformation - HouseNumber|1|-|M|
|AddressInformation - HouseNumberLetter||-|M|
|AddressInformation - HouseNumberAddition||-|M|
|AddressInformation - HouseNumberIndication||-|M|
|AddressInformation - Postcode|6109 AL|-|M|
|AddressInformation - PlaceOfResidence|Ohé en Laak|-|M|
|AddressInformation - Municipality||-|M|
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|-|M|
|AddressInformation - AdditionalInformation||-|M|
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|-|M|
|OrganizationType||-|M|
|OrganizationLocation - LocationName||-|M|
|OrganizationLocation - LocationNumber||-|M|

[Terug naar boven](#testdossier3-xxx_kuiper)

## 8. Verzamelen Mondzorg: Cariësrisico

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|3f50d1d5-c0d9-4560-9d88-136c807cb93f (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Orthodontiepraktijk Breekijzer B.V.|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|29-02-2024 10:43|M|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|CariesRiskValue|laag (code '62482003' from code system 'SNOMED CT')|M|M|
|Performer|A. Müller, Orthodontist|S (NameInformation & Speciality, Health Professional)|M|
|Comment||M|M|

[Terug naar boven](#testdossier3-xxx_kuiper)

## 9. Verzamelen Mondzorg: Dental Fitness - niet aanwezig

[Terug naar boven](#testdossier3-xxx_kuiper)

## 10. Verzamelen Mondzorg: Mondhygiëne

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|de00e9d8-c703-4099-9206-e8312f41d896 (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Orthodontiepraktijk Breekijzer B.V.|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|29-02-2024 10:43|M|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen'), Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|-|M|
|OralHygieneValue|goed (code '20572008' from code system 'SNOMED CT')|M|M|
|Performer|A. Müller, Orthodontist|S (NameInformation & Speciality, Health Professional)|M|
|Comment|Goede mondhygiëne; eerdere parodontitis met stabiele restpockets.|M|M|

[Terug naar boven](#testdossier3-xxx_kuiper)

## 11. Verzamelen Mondzorg: Parafunctionele activiteit

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|57a9e91e-e828-487a-9744-8deb71b2db08 (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Orthodontiepraktijk Breekijzer B.V.|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|29-02-2024 10:43|M|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|ParafunctionalActivityValue|Tanden knarsen tijdens slaap|M|M|
|Performer|A. Müller, Orthodontist|S (NameInformation & Speciality, Health Professional)|M|
|Comment||M|M|

[Terug naar boven](#testdossier3-xxx_kuiper)

## 12. Verzamelen Mondzorg: Periodieke Parodontale Screening-score

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|195d8c47-374e-43f9-8319-3a0c3388a7a0 (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Orthodontiepraktijk Breekijzer B.V.|M  (OrganizationName, Health Provider)|M|
|EffectiveDateTime|29-02-2024 10:43|M|M|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|-|M|
|PeriodicPeriodontalScreeningScoreValue|Pockets 0-3 millimeter = in orde (code 'ppsscore1' from code system 'PeriodicPeriodontalScreeningScore')|M|M|
|Performer|A. Müller, Orthodontist|S (NameInformation & Speciality, Health Professional)|M|
|Comment|orthodontische behandeling kan gestart worden|M|M|

[Terug naar boven](#testdossier3-xxx_kuiper)

## 13. Verzamelen Mondzorg: Verrichting

|Veld|Waarde|Prioriteit DVP|Prioriteit DVA|
|:--|:--|:--:|:--:|
|IdentificationNumber|93ffd89f-0b65-450b-a515-55846d0fdd7a (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|-|M|
|HealthcareProvider|Orthodontiepraktijk Breekijzer B.V.|M (OrganizationName, Health Provider)|M|
|StartDateTime|29-02-2024|M|M|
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
|Location|Orthodontiepraktijk Breekijzer B.V.|M (OrganizationName, Health Provider)|M|
|Performer|A. Müller, Orthodontist|S (NameInformation & Speciality, Health Professional)|M|

[Terug naar boven](#testdossier3-xxx_kuiper)
