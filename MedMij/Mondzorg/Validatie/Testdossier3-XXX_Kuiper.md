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

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|0b1de392-854f-4708-925c-01886f3ea4bf (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Orthodontiepraktijk Breekijzer B.V.|
|EffectiveDateTime|29-02-2024 10:43|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|
|ASAScoreValue|ASA-score 1 (code '413495001' from code system 'SNOMED CT')|
|Performer|A. Müller, Orthodontist|
|Comment||

[Terug naar boven](#testdossier3-xxx_kuiper)

## 2. MedMij Core: Contact

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|16ce5783-2f21-4c23-900c-7a7b6e5edbc0 (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider||
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|
|ContactType|Poliklinisch (code 'AMB' from code system 'ActCode')|
|ContactWith|A. Müller, Orthodontist|
|Location|Orthodontiepraktijk Breekijzer B.V.|
|StartDateTime|29-02-2024 09:00|
|EndDateTime|29-02-2024 09:30|
|ContactReason - Problem||
|ContactReason - Procedure||
|ContactReason - DeviatingResult||
|ContactReason - CommentContactReason||
|Origin||
|Destination||

[Terug naar boven](#testdossier3-xxx_kuiper)

## 3. MedMij Core: Patiënt

### 3.1 Patiënt: Sam Kuiper

|Veld|Waarde|
|:--|:--|
|NameInformation - FirstNames|Samantha|
|NameInformation - Initials||
|NameInformation - GivenName|Sam|
|NameInformation - NameUsage||
|NameInformation - LastName - Prefix||
|NameInformation - LastName - LastName|Kuiper|
|NameInformation - LastNamePartner - PartnerPrefix||
|NameInformation - LastNamePartner - PartnerLastName||
|NameInformation - Titles||
|AddressInformation - Street|Molendijk|
|AddressInformation - HouseNumber|6|
|AddressInformation - HouseNumberLetter||
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication||
|AddressInformation - Postcode|6107 AA|
|AddressInformation - PlaceOfResidence|Stevensweert|
|AddressInformation - Municipality||
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation||
|AddressInformation - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31475987635|
|ContactInformation - TelephoneNumbers - TelecomType||
|ContactInformation - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress|<s.kuiper@yahoo.com>|
|ContactInformation - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|
|PatientIdentificationNumber|999998341 (in identifier system 'Burgerservicenummer')|
|DateOfBirth|11-11-2011|
|Gender|Other (code 'O' from code system 'AdministrativeGender')|
|MultipleBirthIndicator|Ja|
|DeathIndicator|Nee|
|DateOfDeath||

### 3.2 Contactpersoon: Tineke Kuiper

|Veld|Waarde|
|:--|:--|
|NameInformation - FirstNames|Tineke|
|NameInformation - Initials||
|NameInformation - GivenName||
|NameInformation - NameUsage||
|NameInformation - LastName - Prefix||
|NameInformation - LastName - LastName|Kuiper|
|NameInformation - LastNamePartner - PartnerPrefix||
|NameInformation - LastNamePartner - PartnerLastName||
|NameInformation - Titles||
|AddressInformation - Street|Molendijk|
|AddressInformation - HouseNumber|6|
|AddressInformation - HouseNumberLetter||
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication||
|AddressInformation - Postcode|6107 AA|
|AddressInformation - PlaceOfResidence|Stevensweert|
|AddressInformation - Municipality||
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation||
|AddressInformation - AddressType||
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31475987635|
|ContactInformation - TelephoneNumbers - TelecomType||
|ContactInformation - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress|<t.kuiper@yahoo.nl>|
|ContactInformation - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|
|Role|Eerste relatie/contactpersoon (code '01' from code system 'COD472-VEKT')|
|Relationship|Oma (code 'GRMTH' from code system 'RoleCode')|

[Terug naar boven](#testdossier3-xxx_kuiper)

## 4. MedMij Core: Betaler

### 4.1 Payer: Sam Kuiper

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|c37ff4b8-0abf-44cb-962a-d071efbacb6c (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|
|PayerPerson - PayerName|Sam Kuiper|
|PayerPerson - BankInformation - BankName|ASN bank|
|PayerPerson - BankInformation - BankCode|ASNBNL21|
|PayerPerson - BankInformation - AccountNumber|NL88ASNB0157999289|
|InsuranceCompany - Insurance - StartDateTime||
|InsuranceCompany - Insurance - EndDateTime||
|InsuranceCompany - Insurance - InsuranceType||
|InsuranceCompany - IdentificationNumber||
|InsuranceCompany - OrganizationName||
|InsuranceCompany - InsurantNumber||
|AddressInformation - Street|Molendijk|
|AddressInformation - HouseNumber|6|
|AddressInformation - HouseNumberLetter||
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication||
|AddressInformation - Postcode|6107 AA|
|AddressInformation - PlaceOfResidence|Stevensweert|
|AddressInformation - Municipality||
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation||
|AddressInformation - AddressType|Officieel adres (code 'HP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31475987635|
|ContactInformation - TelephoneNumbers - TelecomType||
|ContactInformation - TelephoneNumbers - NumberType|Telefoonnummer thuis (code 'HP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress|<skuiper@yahoo.com>|
|ContactInformation - EmailAddresses - EmailAddressType|Privé e-mailadres (code 'HP' from code system 'AddressUse')|

### 4.2 Payer: Verzekeraar Levenslang

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|9d16390a-949a-44ce-b6ee-a8ef65b2ef16 (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|
|PayerPerson - PayerName||
|PayerPerson - BankInformation - BankName||
|PayerPerson - BankInformation - BankCode||
|PayerPerson - BankInformation - AccountNumber||
|InsuranceCompany - Insurance - StartDateTime|01-01-2025|
|InsuranceCompany - Insurance - EndDateTime|01-01-2027|
|InsuranceCompany - Insurance - InsuranceType|Tandverzekering (los) (code 'T' from code system 'Verzekeringssoort')|
|InsuranceCompany - IdentificationNumber||
|InsuranceCompany - OrganizationName|Verzekeraar Levenslang|
|InsuranceCompany - InsurantNumber|653478|
|AddressInformation - Street|Achter Het Vleeshuis|
|AddressInformation - HouseNumber|26|
|AddressInformation - HouseNumberLetter||
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication||
|AddressInformation - Postcode|6211 GR|
|AddressInformation - PlaceOfResidence|Maastricht|
|AddressInformation - Municipality||
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation||
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - TelephoneNumber||
|ContactInformation - TelephoneNumbers - TelecomType||
|ContactInformation - TelephoneNumbers - NumberType||
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress||
|ContactInformation - EmailAddresses - EmailAddressType||

[Terug naar boven](#testdossier3-xxx_kuiper)

## 5. MedMij Core: Behandeldoel

### 5.1 Treatment Objective: Trekken snijtand rechtsonder

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|d865180d-cc15-4a33-908c-53f7fc945adb (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider||
|EffectiveDateTime||
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|
|DesiredHealthcareResult|Trekken snijtand rechtsonder|
|DesiredHealthCondition - StatusName||
|DesiredHealthCondition - StatusValue||
|DesiredHealthCondition - StatusDate||
|DesiredHealthCondition - Comment||
|DesiredHealthCondition - MedicalDevice||
|Problem|Malocclusie met scheefstand van de snijtand rechtsonder|
|Priority|Hoge prioriteit (code 'high-priority' from code system 'GoalPriority')|

#### 5.1.1. Problem: Malocclusie met scheefstand van de snijtand rechtsonder (referentiedata)

|Veld|Waarde|
|:--|:--|
|ProblemType|Diagnose (code '282291009' from code system 'SNOMED CT')|
|ProblemName|malocclusie van tanden en/of kiezen (code '47944004' from code system 'SNOMED CT')|
|FurtherSpecificationProblemName|Malocclusie met scheefstand van de snijtand rechtsonder|
|ProblemAnatomicalLocation - Location|onderste tandboog (code '88176008' from code system 'SNOMED CT')|
|ProblemAnatomicalLocation - Laterality||
|ProblemStartDate|15-11-2023|
|ProblemEndDate||
|ProblemStatus|Actueel (code '55561003' from code system 'SNOMED CT')|
|VerificationStatus|Bevestigd (code '410605003' from code system 'SNOMED CT')|
|Comment|Malocclusie met scheefstand van de snijtand rechtsonder; orthodontische behandeling met transparante aligner gepland na paro-stabilisatie en extractie.|

### 5.2 Treatment Objective: Wortelpuntoperatie (apexresectie)

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|1c0f1aa9-78e6-4fae-bdef-e569520de7ad (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider||
|EffectiveDateTime||
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|
|DesiredHealthcareResult|Wortelpuntoperatie (apexresectie)|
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
|IdentificationNumber|f51b54cf-d589-4b35-9bf8-048a2506d9fe (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider||
|EffectiveDateTime||
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|
|DesiredHealthcareResult||
|DesiredHealthCondition - StatusName|kan kauwen (code '288919008' from code system 'SNOMED CT')|
|DesiredHealthCondition - StatusValue|geen probleem met kauwen (code '162019007' from code system 'SNOMED CT')|
|DesiredHealthCondition - StatusDate|01-08-2025|
|DesiredHealthCondition - Comment|Na extractie snijtand rechtsonder en orthodontische behandeling met transparante aligner moet het kauwen weer klachtenvrij zijn.|
|DesiredHealthCondition - MedicalDevice|Transparante aligner onderboog|
|Problem|Malocclusie met scheefstand van de snijtand rechtsonder|
|Priority|Hoge prioriteit (code 'high-priority' from code system 'GoalPriority')|

#### 5.3.1 Medical Device: Transparante aligner onderboog (referentiedata)

|Veld|Waarde|
|:--|:--|
|Product - ProductID|(01)08712345678906(11)240115(17)290115(10)ORTHO24A(21)BVDS0001|
|Product - ProductType|orthodontische apparatuur (code '25742001' from code system 'SNOMED CT')|
|ProductDescription|Transparante aligner voor de onderboog|
|AnatomicalLocation - Location|onderste tandboog (code '88176008' from code system 'SNOMED CT')|
|AnatomicalLocation - Laterality||
|Indication|Malocclusie met scheefstand van de snijtand rechtsonder|
|StartDate|01-02-2024|
|EndDate|01-08-2025|
|Comment|Transparante aligner in de onderboog geplaatst na paro-stabilisatie en extractie; controle elke zes weken.|
|Location|Orthodontiepraktijk Breekijzer B.V.|
|HealthProfessional|A. Müller, Orthodontist|

[Terug naar boven](#testdossier3-xxx_kuiper)

## 6. MedMij Core: Health Professional (referentiedata)

|Veld|Waarde|
|:--|:--|
|HealthProfessionalIdentificationNumber|12000512 (in identifier system 'BIG register inschrijvingsnummer')|
|NameInformation - FirstNames||
|NameInformation - Initials|A.|
|NameInformation - GivenName||
|NameInformation - NameUsage||
|NameInformation - LastName - Prefix||
|NameInformation - LastName - LastName|Müller|
|NameInformation - LastNamePartner - PartnerPrefix||
|NameInformation - LastNamePartner - PartnerLastName||
|NameInformation - Titles||
|Speciality|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|
|Gender||
|AddressInformation - Street|Daalderweg|
|AddressInformation - HouseNumber|1|
|AddressInformation - HouseNumberLetter||
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication||
|AddressInformation - Postcode|6109 AL|
|AddressInformation - PlaceOfResidence|Ohé en Laak|
|AddressInformation - Municipality||
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation||
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - TelephoneNumber|+31612345604|
|ContactInformation - TelephoneNumbers - TelecomType||
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress|<muller@orthodontie-breekijzer.nl>|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|
|HealthcareProvider|Orthodontiepraktijk Breekijzer B.V.|
|HealthProfessionalRole||

[Terug naar boven](#testdossier3-xxx_kuiper)

## 7. MedMij Core: Healthcare Provider (referentiedata)

|Veld|Waarde|
|:--|:--|
|HealthcareProviderIdentificationNumber|12005544 (in identifier system 'Vektis AGB-zorgverlener tabel')|
|OrganizationName|Orthodontiepraktijk Breekijzer B.V.|
|DepartmentSpeciality|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|
|ContactInformation - TelephoneNumbers - TelephoneNumber|0475222123|
|ContactInformation - TelephoneNumbers - TelecomType||
|ContactInformation - TelephoneNumbers - NumberType|Zakelijk telefoonnummer (code 'WP' from code system 'AddressUse')|
|ContactInformation - TelephoneNumbers - Comment||
|ContactInformation - EmailAddresses - EmailAddress|<info@orthodontie-breekijzer.nl>|
|ContactInformation - EmailAddresses - EmailAddressType|Zakelijk e-mailadres (code 'WP' from code system 'AddressUse')|
|AddressInformation - Street|Daalderweg|
|AddressInformation - HouseNumber|1|
|AddressInformation - HouseNumberLetter||
|AddressInformation - HouseNumberAddition||
|AddressInformation - HouseNumberIndication||
|AddressInformation - Postcode|6109 AL|
|AddressInformation - PlaceOfResidence|Ohé en Laak|
|AddressInformation - Municipality||
|AddressInformation - Country|Nederland (code 'NL' from code system 'ISO 3166-1 (alpha-2)')|
|AddressInformation - AdditionalInformation||
|AddressInformation - AddressType|Werkadres (code 'WP' from code system 'AddressUse')|
|OrganizationType||
|OrganizationLocation - LocationName||
|OrganizationLocation - LocationNumber||

[Terug naar boven](#testdossier3-xxx_kuiper)

## 8. Verzamelen Mondzorg: Cariësrisico

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|3f50d1d5-c0d9-4560-9d88-136c807cb93f (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Orthodontiepraktijk Breekijzer B.V.|
|EffectiveDateTime|29-02-2024 10:43|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|
|CariesRiskValue|laag (code '62482003' from code system 'SNOMED CT')|
|Performer|A. Müller, Orthodontist|
|Comment||

[Terug naar boven](#testdossier3-xxx_kuiper)

## 9. Verzamelen Mondzorg: Dental Fitness - niet aanwezig

[Terug naar boven](#testdossier3-xxx_kuiper)

## 10. Verzamelen Mondzorg: Mondhygiëne

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|de00e9d8-c703-4099-9206-e8312f41d896 (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Orthodontiepraktijk Breekijzer B.V.|
|EffectiveDateTime|29-02-2024 10:43|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen'), Mondhygiënisten (code '8700' from code system 'Vektis AGB-medische specialismen')|
|OralHygieneValue|goed (code '20572008' from code system 'SNOMED CT')|
|Performer|A. Müller, Orthodontist|
|Comment|Goede mondhygiëne; eerdere parodontitis met stabiele restpockets.|

[Terug naar boven](#testdossier3-xxx_kuiper)

## 11. Verzamelen Mondzorg: Parafunctionele activiteit

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|57a9e91e-e828-487a-9744-8deb71b2db08 (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Orthodontiepraktijk Breekijzer B.V.|
|EffectiveDateTime|29-02-2024 10:43|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|
|ParafunctionalActivityValue|Tanden knarsen tijdens slaap|
|Performer|A. Müller, Orthodontist|
|Comment||

[Terug naar boven](#testdossier3-xxx_kuiper)

## 12. Verzamelen Mondzorg: Periodieke Parodontale Screening-score

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|195d8c47-374e-43f9-8319-3a0c3388a7a0 (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Orthodontiepraktijk Breekijzer B.V.|
|EffectiveDateTime|29-02-2024 10:43|
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|
|PeriodicPeriodontalScreeningScoreValue|Pockets 0-3 millimeter = in orde (code 'ppsscore1' from code system 'PeriodicPeriodontalScreeningScore')|
|Performer|A. Müller, Orthodontist|
|Comment|orthodontische behandeling kan gestart worden|

[Terug naar boven](#testdossier3-xxx_kuiper)

## 13. Verzamelen Mondzorg: Verrichting

|Veld|Waarde|
|:--|:--|
|IdentificationNumber|93ffd89f-0b65-450b-a515-55846d0fdd7a (in identifier system '<https://orthodontiepraktijk-breekijzer.nl/fhir/NamingSystem/resource-business-identifier>')|
|HealthcareProvider|Orthodontiepraktijk Breekijzer B.V.|
|StartDateTime|29-02-2024|
|EndDateTime||
|CareType|Tandartsspecialisten dentomaxillaire orthopaedie (code '1300' from code system 'Vektis AGB-medische specialismen')|
|ProcedureType|Eerste consult (code 'F121A' from code system 'Vektis Prestatiecodelijst Mondzorg')|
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
|Location|Orthodontiepraktijk Breekijzer B.V.|
|Performer|A. Müller, Orthodontist|

[Terug naar boven](#testdossier3-xxx_kuiper)
