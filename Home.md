The management of IE Bank Corporation has asked for the bank's account management system to be improved in order to provide new features, better system resilience, and improve developer experience. This project attempts to handle the expected workload while ensuring compliance with current banking rules. It is an extension of the present system that was established in earlier sprints.

The primary objectives of the upgrade include:

Adding a homepage with links to other pages.
Introducing a new field for the account country when creating a new account.
Expanding functional tests for all HTTP methods and adjusting the existing unit tests for the new requirements.
Implementing branch protection for repositories to prevent direct pushes to the main branch.
Automating deployment to development and user acceptance testing (UAT) environments before deploying to production.

These enhancements will be implemented as part of this project in order to enhance the developer experience, introduce new functionality, and boost system dependability. The application will have a PostgreSQL database and be developed using Flask (Python) for the backend and Vue.js for the front end. Prior to the final production deployment, Azure will be used to deploy it across several environments.

Assumptions
To maintain continuity, IE Bank Corp.'s current infrastructure will continue to be reliable and available. Errors in the earlier code could cause progress to lag considerably.
The project is predicated on the libraries and packages being current, interoperable, and free of significant dependencies.
There are enough skilled developers accessible to work on the project for the entire time.
The bank is willing to pay for development resources and has the means to keep up the Azure subscription.

Constraints
The test database is SQLite, the production database is PostgreSQL, and the frontend is constructed with Vue.js and the backend with Flask.
Version control requires the use of Git, while code is stored on GitHub and deployment to development and UAT environments is automated via GitHub Actions.
The environments' hardware limitations include:
Azure PostgreSQL Flexible server: Standard_B1ms, Burstable (1 vCore, 2 GiB memory, 640 maximum IOPS)
Basic Service Plan, B1 (1 vCore, 1.75 GiB RAM) for the Azure App Service Plan for Linux
Infrastructure capacity may be constrained by the project's need to stay under a specified budget.
The deadline for completion is October 14, 2024.
It is essential to abide by industry rules like GDPR regarding data security and privacy.

System Context
The IE Bank Account Management System enables customers to manage their bank accounts through a web interface built on the MVC (Model-View-Controller) architecture. It has three components:

Frontend (IE Bank Website): The user-facing interface built with Azure App Service.
Backend (IE Bank API): The controller that processes user activities, interacts with the database, and responds to API calls.
Database (IE Bank Database): The PostgreSQL database used to hold account information.
The frontend sends user queries to the backend, which processes and updates the database as needed. These changes are then mirrored on the front end.

Environment Design
The program will be deployed in two environments: development and UAT.

Development: Deployed anytime new code is uploaded to any branch. It generates the project and runs tests to check the code.
UAT: Deployed when a pull request is submitted to merge into the main branch. End-user testing is carried out here to confirm that the application meets all requirements before going live.
Both setups have distinct deployments of the frontend, backend, and database, all hosted on Azure App Service. Each environment is segregated using distinct resource groups, and Linux is utilized for compatibility and cost-effectiveness.

GitHub Actions will automate deployment for both environments by creating workflows that consist of sequential jobs done by dedicated runners.
Method of Release
Following each code push, the development environment is deployed, initiating the release process. In order to ensure that end-user testing is finished before the system is promoted to production, the UAT environment is deployed prior to merging into the main branch.

functional requirements.
A homepage that includes links to other pages.
Users can create an account by entering their name, currency, and the newly added country section.
Retrieve Accounts: The frontend can show a list of all accounts, including account numbers, statuses, and countries.
Retrieve Account by ID: Users can access specific account information by entering their account number.
Currency support: Each account's supported currencies should be displayed on the webpage.
Balance Check: Users can view their account balances.
Account state: Users can see their account's current state (active or inactive).
Account Name modify: Users can modify the name of their current accounts.
Users can delete accounts using their unique ID.
Testing and deployment
Unit Testing: The backend must be tested with pytest, with functional tests that cover all HTTP methods and major functionality.
Automated Deployment: The project must be automatically deployed to development and UAT environments, with all resources supplied using infrastructure-as-code files. If any tests fail, the deployment should be halted.

Non-functional Requirements
Security
HTTPS Enforcement: All communication between the frontend and backend must use HTTPS and SSL certificates.
Database Security: Set up firewall rules for Azure PostgreSQL and restrict access by IP. Integrate Azure Active Directory to provide user authentication.
Sensitive Data Management: Securely store credentials using Azure Environment Variables.
online Application Firewall (WAF): Turn on security protections to safeguard your application from online vulnerabilities.

To ensure availability and reliability, use Azure Application Insights to continuously monitor and set up Azure Monitor alerts to notify support of any issues.
Auto-scaling: Set up Azure App Services to accommodate traffic spikes.
Read Replicas: Enable read replicas for the database to boost speed and reduce failures.
Blue-Green Deployment: Use deployment slots to reduce downtime during upgrades.

Recoverability
Automated Recovery: Use Azure Resource Manager templates or Terraform files to guarantee the system can be recreated in the event of failure.
Point-in-time Restore: This functionality allows Azure PostgreSQL to recover from data corruption or inadvertent deletion.
Deployment Rollback: Allows for rapid rollback through deployment slots in the event of difficulties with new releases.

Business Continuity
Data redundancy: Make sure your data is backed up across various data centers in case of a disaster.
Redundant Systems: Use failover systems to redirect traffic during system outages.
Disaster Recovery Drills: Regularly test disaster recovery plans to ensure they are ready in the event of a significant outage.
Service Level Agreements (SLAs): Define defined uptime and recovery targets.

System Maintenance and Support
Regular Updates: Set up software updates to deploy security fixes and enhancements.
Monitoring: Use performance and error monitoring tools to identify and fix problems.
User Support: Set up a help desk or ticketing system to handle client queries and technical difficulties.
Documentation: Keep the system architecture, API, and user procedures documentation up to date.
Maintain a disaster recovery strategy in case of unexpected disruptions.

Software Quality Assurance (SQA) requirements
Testing Approach
The project's testing strategy comprises unit testing, functional testing, integration testing, and user acceptance testing.

Unit testing involves using pytest to test individual components, particularly the Account model.
Automated tests guarantee that API endpoints work as intended.
Integration testing involves verifying the interactions between the API and the database.
UAT: Real users will test the system in a production-like environment to ensure its functioning and usability.

Types of tests
Unit Tests: Validate account creation by confirming that all fields are successfully populated and that the account is formed with the appropriate attributes.
Functional tests include basic endpoint testing, account management, and error handling for requests like GET, POST, PUT, and DELETE.
Error Handling Tests: Ensure that the system appropriately handles 404 and 500 failures.
UAT: Users will create accounts, complete transactions, and offer feedback on the system's suitability for their requirements.
This comprehensive methodology guarantees that the application is properly tested at all tiers, from individual components to real-world user scenarios.