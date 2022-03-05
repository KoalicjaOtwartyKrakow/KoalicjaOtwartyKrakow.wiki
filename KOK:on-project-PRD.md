# About this document

This document outlines the scope and required functionality for the _KOK:on_ project.

# Summary

In the wake of the Russian invasion of Ukraine, hundreds of thousands of people migrated to Poland. They have various needs, and one of them is a temporary place to live. Our project aims to connect the hosts and people who need shelter.

## Glossary of terms

**Host** — a person who offers accommodation for people in need.

**Guest** — a person who uses the accommodation provided by the Host.

**Volunteer** — a person who makes sure that the accommodation facility, Host and Guest meet program’s requirements and ensures that all safety protocols are observed.

**Accommodation Unit** — a house/apartment/room owned by the Host and made available to Beneficiaries

# Basic functionality

The system needs to support the following use cases:

## As a Guest (Priority: 1)

* Using my mobile, I want to register myself as a person who needs accommodation
  * Specify basic identification data of people, number of pets, special dietary requirements, etc.
* Alternatively, I want to call one of the Volunteers to register me, providing the same data.
* I want to be notified when accommodation becomes available.

## As a Volunteer (Priority: 1)

* I want to list Accommodation Units
  * Filter by the following criteria:
    * Type
    * Location
    * Capacity
    * …
  * See the occupancy status (as difference between the capacity and the number of occupants).
* I want to list and filter Beneficiaries (criteria?)
  * In this context, filter and sort the list of applicable Accommodation Units
* I want to assign an Accommodation Unit to a Guest
  * After picking a Guest from the list, see a list of available Accommodation Units that would fulfill requirements of a given Guest
  * See detailed information of the Guest side by side with the list of Accommodation Units
* I want to inspect a newly registered host and accommodation unit
  * See a checklist of subtasks
  * Mark subtasks as done (and/or provide additional comments?)
* I want to check in with a Guest after a given period of time
  * See a checklist of subtasks
  * Mark subtasks as done (and/or provide additional comments?)

## As a Host (Priority: 2)

* I want to register in the system.
  * Registration is performed in two steps: providing authentication data and registering the Accommodation Unit.
    * I can at least use email/password or phone number/password authentication, but FB/Google will be nice to have.
    * The system verifies that I provided my own email and/or my own phone number using a one-time code.
  * The Accommodation Unit will be described by:
    * Address
    * Capacity
    * Type
    * …
* If I leave after providing authentication data, I can sign in and go back to registering the Accommodation Unit.
* I want to download an agreement formula.

## As a System Administrator

* I want to manage the list of Volunteers
* I want to view the audit trail of PII as required by regulations (to be specified with legal)

## System components

These use cases will be handled by the following user-facing components:

* A mobile app
* A web app

How the functionality and audience is split between these two is TBD.