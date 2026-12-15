# Spec Delta

## Purpose

Records the value the borrower declares for each lent work and the insurance certificates it sends for those works. It also shows, for each work of an approved loan, whether the work can travel as far as insurance is concerned.

## ADDED Requirements

### Requirement: Borrower declares the value of each lent work
The system SHALL allow the borrowing institution to declare a value in euros for each work of a loan whose request has the status "approved". The system SHALL NOT record a declared value for a work of a loan request that is pending or refused.

#### Scenario: Value is declared for a work of an approved loan
- **GIVEN** an approved loan that includes the work with inventory number 2024.017
- **WHEN** the borrower declares a value of 25,000 euros for that work
- **THEN** the declared value of work 2024.017 for that loan is 25,000 euros

#### Scenario: Value is declared for a work of a pending loan request
- **GIVEN** a loan request with the status "pending"
- **WHEN** the borrower declares a value for one of its works
- **THEN** the declared value is not recorded
- **AND** the borrower is told that values are declared only for the works of an approved loan

### Requirement: Insurance certificate names the museum as beneficiary
The system SHALL accept an insurance certificate from the borrower only if it names the Riverside Regional Museum as beneficiary. A certificate that names another beneficiary SHALL NOT be accepted, and the borrower SHALL be told that the museum must be named as beneficiary.

#### Scenario: Certificate names the museum as beneficiary
- **GIVEN** an approved loan with a work declared at 25,000 euros
- **WHEN** the borrower sends an insurance certificate for that work for 25,000 euros, naming the Riverside Regional Museum as beneficiary
- **THEN** the certificate is accepted for that work

#### Scenario: Certificate names the borrower as beneficiary
- **GIVEN** an approved loan with a work declared at 25,000 euros
- **WHEN** the borrower sends an insurance certificate for that work that names the borrower itself as beneficiary
- **THEN** the certificate is not accepted
- **AND** the borrower is told that the certificate must name the Riverside Regional Museum as beneficiary

### Requirement: Work is insured for its declared value
The system SHALL accept an insurance certificate for a work only if it insures that work for at least the work's declared value. A certificate that insures the work for less SHALL NOT be accepted for that work, and the borrower SHALL be told that the work must be insured for its declared value.

#### Scenario: Insured amount equals the declared value
- **GIVEN** a work of an approved loan declared at 40,000 euros
- **WHEN** the borrower sends a certificate naming the museum as beneficiary that insures the work for 40,000 euros
- **THEN** the certificate is accepted for that work

#### Scenario: Insured amount is below the declared value
- **GIVEN** a work of an approved loan declared at 40,000 euros
- **WHEN** the borrower sends a certificate naming the museum as beneficiary that insures the work for 30,000 euros
- **THEN** the certificate is not accepted for that work
- **AND** the borrower is told that the work must be insured for its declared value of 40,000 euros

### Requirement: Works worth less than ten thousand euros travel without insurance
The system SHALL show a work of an approved loan as able to travel without an insurance certificate when its declared value is less than ten thousand euros.

#### Scenario: Work declared below ten thousand euros
- **GIVEN** a work of an approved loan declared at 9,500 euros
- **AND** no insurance certificate has been sent for it
- **WHEN** the registrar's office looks up the work on that loan
- **THEN** the work is shown as able to travel

### Requirement: Works worth ten thousand euros or more travel only once insured
The system SHALL show a work of an approved loan declared at ten thousand euros or more as able to travel only once an accepted insurance certificate covers it. Until then the work SHALL be shown as unable to travel, with the reason that its insurance certificate is missing. A work with no declared value SHALL be shown as unable to travel, with the reason that its value is not declared.

#### Scenario: Work declared at exactly ten thousand euros without a certificate
- **GIVEN** a work of an approved loan declared at 10,000 euros
- **AND** no insurance certificate has been accepted for it
- **WHEN** the registrar's office looks up the work on that loan
- **THEN** the work is shown as unable to travel
- **AND** the reason given is that its insurance certificate is missing

#### Scenario: Work declared above ten thousand euros with an accepted certificate
- **GIVEN** a work of an approved loan declared at 25,000 euros
- **AND** an accepted certificate insures it for 25,000 euros with the museum as beneficiary
- **WHEN** the registrar's office looks up the work on that loan
- **THEN** the work is shown as able to travel

#### Scenario: Work without a declared value
- **GIVEN** a work of an approved loan for which no value has been declared
- **WHEN** the registrar's office looks up the work on that loan
- **THEN** the work is shown as unable to travel
- **AND** the reason given is that its value is not declared
