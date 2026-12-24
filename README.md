# Library-Management1

##1.Project Overview
The Library-Management System is a software Application used to manage library activities such as 
book management searching  and returning project

##2. Stakeholders
|Sr. |No.  | Stakeholder  | Responsibility  |
|1   |admin |Manages users & System settings. |
|2   | libration | Adds, updates, issues |
|3   |faculty |Searches & borrows books|
|4   |library manager |Moniters library activities & reports|
|5   |student| Searches, borrows, & returns books|
|6   |System |Calculates fines and manages notifications.|

## 3. User Stories & Acceptance Criteria

### US01 - User registration

**As a** Student,
**I want** to register in the library system,
**So that** I can access library services.

**Acceptance Criteria:**
Given the student is on the registration page
When the student enters valid details & clicks register
Then the system should create a new account
And display a registration success message

### US02- User Login
**As a** Registered User,
**I want** to log in using my email & accepted.
**So that** I can access my library account.

**Acceptance Criteria:**
Given the user has a registered account
When the user enters valid email & password
And clicks the login button
Then the system should open the user dashboard

### US03 - Add & Manage Books
**As a** Libratian,
**I want** to add, update & delete book details,
**So that** I can maintain accurate library records.

**Acceptance Criteria:**
Given the librarian is logged into the system
When the librarian enters valid book details
And clicks Add book
Then the system should save the book details
And display a success message

### US04 - Search Books
**As a** Student,
**I want** to search books by title, author or category,
**So that** I can easily find required books.

**Acceptance Criteria:**
Given the student is on the book search page
When the student enters a valid book title
Then the system should display matching books
And show their availability status

Scenario: Search Unavailable book

Given a book is not available in the library
When the student searches for that book
Then the system should display its unavailable status

Scenario: Book not found

Given the entered keyword does not match any book
When the student performs a search
Then the system should display No Books Found

## Definition of Ready (DoR)
1. User story is clearly defined.
2. Acceptance criteria are prepared.
3. Requirements are understood.
4. Priority is assigned.
5. Dependencies are identified.

## Definition of Done (DoD)
1. All acceptance criteria are satisfied.
2. Functionality is implemented.
3. Code is reviewed.
4. Testing is completed.
5. Code is merged into the main branch.












