# Software Testing Project – BMKG Website

## Project Information

- Course: Software Testing
- Class: LB80
- Group: 11
- Website Under Test: https://www.bmkg.go.id/

## 1. Project Overview

This project focuses on software testing of the official website of Badan Meteorologi, Klimatologi, dan Geofisika (BMKG).

The purpose of this project is to evaluate the functionality, reliability, and correctness of selected website features and API services, including weather forecasts, earthquake information, and maritime weather information.

## 2. Team Members

1. FEBY RIZKY AYUNDA - 2902661946
2. TIFA AILEA ADRIAN TEDJAMULYA - 2902653225
3. NICHOLAS LEONARD TODING - 2902672981

## 3. Testing Objectives

- Verify that selected website features function as expected.
- Validate API responses and returned data.
- Identify potential defects and inconsistencies.
- Compare expected results with actual results.
- Document test execution results and supporting evidence.
- Evaluate API response times and HTTP status codes.

## 4. Testing Scope

The testing scope includes:

- Weather Forecast Information
- Latest Earthquake Information
- Earthquake Magnitude 5.0 and Above
- Felt Earthquake Information
- Earthquake Location and Coordinates
- Earthquake Depth Information
- Earthquake Tsunami Potential Information
- Earthquake Shakemap Information
- Maritime Weather Information
- Maritime Wave Height Information
- Maritime Wind Information

## 5. Testing Methodology

The project consists of the following testing activities:

### Group Black-box Testing

- 5 group test scenarios.
- Focuses on validating website functionality from the user's perspective.

### Individual Functional Testing

- 5 functional test scenarios per member.
- Total: 15 functional test scenarios.

### Individual API Testing

- 5 API test scenarios per member.
- Total: 15 API test scenarios.
- API requests and responses are tested using Postman.

Each member is required to execute at least 5 out of 10 assigned individual test scenarios.

## 6. Task Distribution

- Member, Functional, Scenarios, API Scenarios, Total
- Feby, 5, 5, 10
- Tifa, 5, 5, 10
- Niko, 5, 5, 10
- Total, 15, 15, 30

## 7. Testing Tools

- Postman: API testing and automated response validation.
- Web Browser: Website functional testing.
- Microsoft Excel: Test scenario and test execution documentation.
- GitHub: Project documentation and version control.

## 8. Test Execution Documentation

The test execution report includes:

- Test Case ID
- Test Scenario
- Person in Charge (PIC)
- Test Execution Timestamp
- Test Steps
- Expected Result
- Actual Result
- HTTP Status Code
- Response Time
- Test Status
- Log Report
- Supporting Evidence

API testing evidence consists of:

1. Response Body
2. Postman Console
3. Test Results

## 9. API Test Execution Summary

- Member, Executed, Passed, Failed, Pass Rate
- Feby, 5, 5, 0, 100%
- Tifa, 5, 5, 0, 100%
- Niko, 5, 5, 0, 100%
- Total, 15, 15, 0, 100%

All 15 executed API test cases successfully returned HTTP status code 200 and passed their configured assertions.

## 10. Repository Structure

```text
Project-Testing-Group-11/
├── README.md
├── 01_Test_Scenarios/
│   ├── Group/
│   ├── FEBY/
│   ├── TIFA/
│   └── NIKO/
├── 02_Test_Execution_Report/
│   ├── FEBY/
│   ├── TIFA/
│   └── NIKO/
├── 03_Postman_Collections/
│   ├── FEBY/
│   ├── TIFA/
│   └── NIKO/
└── 04_Testing_Evidence/
    ├── FEBY/
    ├── TIFA/
    └── NIKO/
```

## 11. Conclusion

Based on the executed API test cases, the selected BMKG API services successfully returned the expected responses and passed the configured validation tests.

The API testing results achieved a 100% pass rate across 15 executed test cases. These results apply to the tested scenarios and do not represent complete coverage of the BMKG website.

All test scenarios, execution reports, Postman collections, and supporting evidence are documented in this repository.

Software Testing Project | Group 11 | LB80
