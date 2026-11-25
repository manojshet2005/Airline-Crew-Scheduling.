# Airline Crew Scheduling – Duty-Limit Validator

**Case Study 57 | AI in Software Engineering | Dayananda Sagar University**

A Python-based Duty-Limit Validator prototype developed for Case Study 57. The project demonstrates how software engineering practices and automated validation can help check crew duty schedules against defined duty-time constraints.

## 1. Project Overview

Airlines must schedule crew members while ensuring that their duty schedules comply with applicable duty-time requirements. A scheduling violation can create operational and safety risks and may result in a flight being grounded.

This project focuses on developing a **Duty-Limit Validator** that checks whether a crew member's proposed duty schedule satisfies a set of predefined validation rules.

The case study considers an airline scenario involving approximately 400 crew members. The current prototype demonstrates the validation logic rather than implementing a complete airline scheduling system.

## 2. Project Objectives

- Validate daily duty hours.
- Check minimum rest requirements between duties.
- Monitor total duty hours within a rolling seven-day period.
- Identify invalid inputs.
- Provide clear validation results and rejection messages.
- Apply software engineering practices throughout development.
- Demonstrate automated testing, version control and containerization.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Testing Framework | Pytest |
| Web Framework Dependency | Flask |
| Version Control | Git |
| Repository Hosting | GitHub |
| CI/CD Tool | Jenkins |
| Containerization | Docker |

## 4. Duty Validation Rules

The prototype uses the following four rules:

| Rule ID | Validation Rule | Condition |
|---|---|---|
| R1 | Daily duty limit | Maximum 10 hours |
| R2 | Minimum rest period | At least 10 hours |
| R3 | Weekly duty limit | Maximum 60 hours in 7 days |
| R4 | Input validation | Negative values are rejected |

**Important:** These values are educational demonstration assumptions for this academic prototype. They are not verified aviation regulations or certified legal duty limits.

The validator permits values exactly equal to the defined limits.

## 5. System Workflow

1. Receive the crew member's duty information.
2. Check whether the input values are valid.
3. Verify the daily duty-hour limit.
4. Verify the minimum rest requirement.
5. Verify the rolling seven-day duty-hour limit.
6. Return an acceptance or rejection result with an appropriate message.

## 6. Project Structure

```text
Airline-Crew-Scheduling/
│
├── duty_validator.py
├── test_duty_validator.py
├── requirements.txt
├── Dockerfile
├── Jenkinsfile
└── README.md
```

## 7. Installation and Setup

### Prerequisites

- Python 3.10 or later
- Git
- pip
- Docker (for container execution)
- Jenkins (for CI/CD pipeline execution)

### Step 1: Clone the repository

```bash
git clone "https://github.com/manojshet2005/Airline-Crew-Scheduling..git"
```

### Step 2: Navigate to the project directory

```bash
cd Airline-Crew-Scheduling.
```

### Step 3: Install dependencies

```bash
python -m pip install -r requirements.txt
```

## 8. Running the Project

Execute the validator:

```bash
python duty_validator.py
```

The program executes predefined sample inputs and displays the corresponding validation results.

## 9. Running Tests

The project uses Pytest for automated testing.

Execute the test suite:

```bash
python -m pytest -v test_duty_validator.py
```

The tests verify the duty validation rules, boundary conditions and invalid inputs.

## 10. Docker Execution

The project includes a Dockerfile for containerized test execution.

Build the Docker image:

```bash
docker build -t duty-limit-validator .
```

Run the container:

```bash
docker run --rm duty-limit-validator
```

The configured container executes the project's automated test suite.

## 11. Software Engineering Methodology

The project follows the process model and agile framework specified in Case Study 57.

**Spiral Model – SDLC**

The Spiral Model is used as the selected software development process, emphasizing iterative development, risk identification and evaluation.

**Scrum – Agile Framework**

Scrum is the selected agile framework. The project uses backlog-based task organization and incremental development practices.

## 12. Version Control and CI/CD

**Git and GitHub**

Git is used for source-code version control, branching and change management. GitHub hosts the project repository and supports collaboration through issues and pull requests.

**Jenkins**

A Jenkinsfile is included to demonstrate automated build and testing pipeline configuration.

## 13. Limitations

- This is an academic prototype, not a complete airline crew scheduling platform.
- It validates duty-time constraints but does not generate optimized crew rosters.
- The prototype assumptions must not be treated as actual aviation regulations.
- It does not replace regulatory verification or qualified human oversight.
- Production deployment would require additional security, scalability, regulatory validation and operational testing.

## 14. Future Enhancements

- Develop a complete crew scheduling interface.
- Support multiple crew members and larger scheduling datasets.
- Integrate verified regulatory duty-time rules.
- Introduce database-backed schedule management.
- Add advanced monitoring and reporting.
- Explore optimization techniques for crew roster generation.

## 15. Academic Information

| Detail | Information |
|---|---|
| Student | Manoj Satish Shet |
| Roll Number | 57 |
| Programme | B.Tech Computer Science and Engineering |
| University | Dayananda Sagar University |
| Course | AI in Software Engineering |
| Academic Year | 2026–2027 |
| Case Study | Case 57 – Airline Crew Scheduling |
| Prototype | Duty-Limit Validator |

---

**Project developed as part of the AI in Software Engineering academic assignment.**
