# About this document

This document outlines the scope and required functionality for the _KOK:on_ project.

# Summary

In the wake of the Russian invasion of Ukraine, hundreds of thousands of people migrated to Poland. They have various needs, and one of them is a temporary place to live. Our project aims to connect the hosts and people who need shelter.

## Glossary of terms

**Host** — a person who offers accommodation for people in need.

**Beneficiary** — a person who uses the accommodation provided by the Host.

**Volunteer** — a person who makes sure that the accommodation facility, Host and Beneficiary meet program’s requirements and ensures that all safety protocols are observed.

**Accommodation Unit** — a house/apartment/room owned by the Host and made available to Beneficiaries

# Basic functionality

The system needs to support the following use cases:

* As a Host
  * I want to register my house/apartment/room as an accommodation unit available for the Beneficiaries.
  * I want to download an agreement formula.
* As a Beneficiary
  * I want to register myself as a person who needs accommodation
    * Specify basic identification data of people, number of pets, special dietary requirements, etc.
  * I want to be notified when accommodation becomes available
* As a Volunteer
  * I want to list and filter Accommodation Units by the following criteria:
    * Type
    * Location
    * Capacity
    * …
  * I want to list and filter Beneficiaries (criteria?)
  * I want to assign an Accommodation Unit with a Beneficiary
  * I want to inspect a newly registered host and accommodation unit
    * See a checklist of subtasks
    * Mark subtasks as done (and/or provide additional comments?)
  * I want to check in with a Beneficiary after a given period of time
    * See a checklist of subtasks
    * Mark subtasks as done (and/or provide additional comments?)
* As a System Administrator
  * I want to manage the list of Volunteer
  * I want to view the audit trail of PII as required by regulations

These use cases will be handled by the following user-facing components:

* A mobile app
* A web app

How the functionality and audience is split between these two is TBD.