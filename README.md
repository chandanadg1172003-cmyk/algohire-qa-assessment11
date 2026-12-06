# algohire-qa-assessment11
QA Engineer Fresher Assessment – Manual Testing, API Testing and Test Documentation



 # Algohire Technologies – QA Engineer Assessment

**Candidate:** CHANDANA D G  
**Role:** QA Engineer – Fresher  
**Assessment:** Manual Testing, API Testing and Quality Assurance

## 1. Project Overview

This repository contains my QA Engineer assessment work for Algohire Technologies.

The assessment focuses on testing the Restful Booker demonstration application, identifying potential defects, validating API behavior, preparing test cases and documenting quality assurance activities.

## 2. Application Under Test

- **Website:** https://automationintesting.online/
- **API Base URL:** https://restful-booker.herokuapp.com/
- **API Documentation:** https://restful-booker.herokuapp.com/apidoc/index.html
- **Database practice:** https://dbfiddle.uk/

## 3. Testing Activities

### Manual Testing
- Functional testing
- Exploratory testing
- Positive and negative testing
- Form validation testing
- Booking workflow testing
- UI and data consistency checks

### API Testing
Tool: Postman

API operations explored:
- GET – Retrieve booking IDs
- GET – Retrieve booking details
- POST – Authentication
- POST – Create booking
- PUT – Update booking
- PATCH – Partially update booking
- DELETE – Delete booking
- Negative testing for invalid IDs and input data

### API Observations
- Invalid credentials returned a response containing "Bad credentials".
- A missing first name resulted in an Internal Server Error.
- An invalid check-in date was accepted and returned as `0NaN-aN-aN`.
- Booking creation, retrieval, update and deletion workflows were exercised.

## 4. Repository Structure

```text
algohire-qa-assessment/
│
├── README.md
├── Part-1-Product-Understanding/
├── Part-2-Exploratory-Testing/
├── Part-3-Test-Cases/
├── Part-4-API-Testing/
├── Part-5-SQL-Testing/
├── Part-6-Bug-Reports/
├── Part-7-Test-Strategy/
├── Automation/
├── Evidence/
└── Final-Report/
```

## 5. Tools Used

- Postman
- GitHub
- SQL
- Browser Developer Tools
- Manual Testing Techniques

## 6. Assessment Status

The repository will be updated with the completed test cases, API collection, SQL queries, bug reports, evidence and final test strategy.

Only observed and verified results will be documented.

## 7. Important Note

All booking information used for testing is fictional test data. Authentication tokens and passwords will not be published in this repository.

---

**Prepared by:** CHANDANA D G  
**Role:** QA Engineer – Fresher
