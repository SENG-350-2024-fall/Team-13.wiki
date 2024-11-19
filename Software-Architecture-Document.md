# ICU 360 Software Architecture Document

## Documentation Roadmap and Overview

### Purpose and Scope of SAD

### How SAD is Organized

### How a View is Documented

## Architecture Background

### Problem Overview

#### System Overview

#### Context

#### Driving Requirements

### Solution Overview

#### Architectural Approaches

#### Analysis Results

#### Mapping Requirements to Architecture

## Views

### Logical View

#### Primary Presentation

A graphical representation of key functional modules. Modules include:

- Authentication Module
- Role Management Module
- Prescription Management Module
- Communication Module

#### Element Catalogue
| **Element**                | **Description**                                                |
|----------------------------|---------------------------------------------------------------|
| Authentication Module      | Handles login and role verification                           |
| Role Management Module     | Access control and changes to GUI based on user               |
| Prescription Management Module | Ensures secure assignment of prescriptions                |
| Communication Module       | Allows specified roles to communicate with each other         |


#### Variability Guide

User interface:
- Patients can only see medical information pertaining to them
- Receptionists are only able to see triage results and queue data
- Doctors can see medical information pertaining to each of their patients
- Nurses can only see triage information and immediately relevant information pertaining to patients undergoing triage
- Pharmacists can see doctor recommendations and information about patients requiring prescriptions

Access control:
- Patients are only able to send and receive information to and from the medical staff. They are unable to make any changes to existing stored data.
- Receptionists are in a view only
- Doctors are able to change all patient data and prescription data
- 

### Process View

#### Primary Presentation

#### Element Catalogue

#### Variability Guide

## Mapping Between Views

## Referenced Materials

## Glossary and Acronyms