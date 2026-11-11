

## Sprint 1

###  Week 1 (09/08) - Written Daily
*(Replacing the 09/07 daily, which was a holiday)*

| Member | Card(s) | Delivery Estimate | Blocker |
|---|---|---|---|
| Davi Soares | [SCRUM-49] DER Modeling | Tomorrow | None |
| Augusto | [SCRUM-13] Quick Filters Support Endpoint for Home / [SCRUM-12] Search Fields with Basic Filtering | Saturday (depending on Davi's card) | Davi's card |
| Alex | [SCRUM-9] and [SCRUM-32] Frontend Screens | Today | — |
| Luiz | [SCRUM-11] Metadata Form Interface and Rendering of Ingested Files | Today | None |
| João | [SCRUM-8] Upload Endpoint / [SCRUM-26] Duplicate File Control | Between today and tomorrow | None |

###  Week 1 (09/09) - Written Daily

| Member | Card | Status | New Card Taken | Delivery Estimate | Blocker |
|---|---|---|---|---|---|
| Davi Soares | [SCRUM-49] DER Modeling | Delivered | [SCRUM-50] Database Configuration | Today | Me |
| Luiz | [SCRUM-11] Metadata Form Interface and Rendering of Ingested Files | In Progress (99% — PR pending review, shared with the group last night) | [SCRUM-28] Confirmation Interface, Attribute Review and Preview | Today | None |
| Augusto | [SCRUM-13] Quick Filters Support Endpoint for Home / [SCRUM-12] Search Fields with Basic Filtering | Not Started (0%) | — | — | Database modeling |
| João | [SCRUM-8] File Upload with Validation | Delivered | [SCRUM-11] Duplicate Control | — | Davi's card and SCRUM-8 |
| Alex | [SCRUM-9] Document Upload Interface | In Progress (99% — only review left, fixes done) | [SCRUM-32] My Documents Interface | Between today and tomorrow | None |


###  Week 1 (09/11) - Written Daily

| Member | Card | Status | Blocker |
|---|---|---|---|
| Augusto | [SCRUM-13] Quick Filters Support Endpoint for Home / [SCRUM-12] Search Fields with Basic Filtering | Not Started (0%) | None |
| Davi Soares | [SCRUM-52] Configure CI on the API | Not Started (0%) | Mineda's exam |
| Alex | [SCRUM-32] My Documents Interface | Delivered (99% — waiting on Code Review to merge into Dev) | Waiting on Code Review |
| Alex | [SCRUM-46] User Alert Notifications | Not Started (0%) | None |
| João | [SCRUM-26] Duplicate Control | In Progress (70%) | None |
| Luiz | [SCRUM-33] Global Navbar | In Progress (80%) | None |

## Week 2 (09/14) - In-Person Daily
 
| Member | Card | Status | New Card | Blocker |
|---|---|---|---|---|
| Alex | [SCRUM-46] User Alert Notifications | Not Started (0%) | — | Mineda's exam + trouble running the backend (possibly a Docker issue) |
| Augusto | [SCRUM-15] Document Details Screen and Integrated Viewer Interface | Not Started (0%) | Yes — starts on Wednesday (09/16) | Mineda's exam |
| João | [SCRUM-26] Duplicate Control | Merged (Delivered) | — | Mineda's exam (no new development until 09/16) |
| Luiz | [SCRUM-33] Navbar / [SCRUM-28] Confirmation Interface | Merged (Delivered, merge conflict resolved) | — | Mineda's exam (no new development until 09/16) |
| Davi | [SCRUM-51] Configure CI | Merged (Delivered) | — | Mineda's exam (no new development until 09/16) |
 
##  Daily Report — 09/14
 
Today's daily marked the closing of several open cards: João, Luiz, and Davi merged their respective cards (SCRUM-26, SCRUM-33 + SCRUM-28, and SCRUM-51), representing a solid volume of consolidated deliveries since the start of the sprint. Luiz had a merge conflict between SCRUM-33 and SCRUM-28, but managed to resolve it.
 
On the other hand, the team is entering a near-total development pause: Davi, Augusto, João, and Luiz won't produce new code until Tuesday (09/15), resuming only on Wednesday (09/16), due to Mineda's exam. Alex is also not making progress on his card (SCRUM-46, still 0%), but for two combined reasons: he's also focused on the exam and reported a technical issue running the backend environment, possibly related to Docker — this needs team support as soon as possible.
 
Augusto already has his next card defined (SCRUM-15 — Document Details Screen and Integrated Viewer Interface), but will only start development on Wednesday.
 
### Points raised in the daily
- Luiz suggested that frontend screens go through PO validation before moving forward in the flow.
- Proposed change to work distribution: each developer will take on their own backend and frontend cards, instead of splitting them between different people.
- Code best practice: remove code comments before opening the final PR.
### Pull Request best practices (defined by the Scrum Master)
- Assign the card to the author (Assignees field on GitHub)
- A PR for an unfinished card should be opened as Draft
- PR description in English
- Include the Jira card link in the PR description

###  Week 2 (09/16) - Written Daily

| Member | Card | Status | New Card Taken | Delivery Estimate | Blocker |
|---|---|---|---|---|---|
| Augusto | [SCRUM-15] Document Detail Screen Interface and Integrated Viewer | Not Started (0%) | — | Sunday | None |
| Alex | [SCRUM-46] User Alert Notifications | In Progress (5%) | — | Today | None |
| Davi | [SCRUM-14] Documentation Reading | Not Started (0%) | — | Friday | Unknown |
| João | [SCRUM-41] Document Details Endpoint and Access Permission Control | Not Started (0%) | — | Friday | None |
| Luiz | [SCRUM-29] Metadata Validation, Identifier Code Generation | In Progress (0%) | — | Today | None |

### 📆 Week 2 (09/18) - Written Daily

| Member | Card | Status | Delivery Estimate | Blocker |
|---|---|---|---|---|
| João | [SCRUM-41] Document Details Endpoint and Access Permission Control | In Progress (99%) | — | Ready for PR |
| João | [SCRUM-15] Details Screen Interface | In Progress (99%) | — | Ready for PR |
| Davi Soares | [SCRUM-14] Document Reading | In Progress (5%) | — | Very new concepts |
| Alex | [SCRUM-46] User Alert Notifications | In Progress (99%) | 09/24 | Depends on SCRUM-25 and SCRUM-45 (aligned with SM — card stays open until dependencies are done) |
| Alex | [SCRUM-25] Suggestions Screen Implementation | In Progress (90%) | Today | None |
| Augusto | [SCRUM-34] Quick Action Buttons and Home Redirect | In Progress (99%, Code Review) | As soon as approved | None |
| Augusto | [SCRUM-14] Document Details Screen Interface and Integrated Viewer | In Progress (99%, Code Review) | As soon as approved | None |
| Luiz | [SCRUM-31] Form Submission Notifications and Redirect | In Progress (90%) | Today | None |

### 📆 Week 3 (09/21) - In-Person Daily

| Member | Card | Status/Kanban Column | % Complete | Delivery Estimate | Blocker |
|---|---|---|---|---|---|
| Alex | [SCRUM-43] Friendly Error Handling for Loading and Suggestions | In Progress | — | — | None |
| Alex | [SCRUM-46] User Alert Notifications | Blocked | — | — | Depends on SCRUM-25 (already merged) and SCRUM-45 (Davi, in progress) — unblocks once Davi finishes |
| Augusto | [SCRUM-44] Document Viewer Interface with Pagination | Starting tomorrow (09/22) | 0% | — | None |
| Davi Soares | [SCRUM-45] Consume and Load Suggestions | In Progress (PR pending) | 1% | 09/23 | None |
| João | [SCRUM-27] Event Log Registration (back) | In Progress (PR pending) | 98% | Wednesday | Frontend errors (said he'll resolve it himself) |
| Luiz | [SCRUM-36] Direct Search Endpoint (back) | In Progress | — | — | None |
| Luiz | [SCRUM-30] Event Log Registration (back) | In Progress | — | — | None |
| Luiz | [SCRUM-37] Listing Endpoint (back) | In Progress | — | — | None |
| Luiz | [SCRUM-35] Listing Interface (front) | In Progress | — | — | None |

**Backlog card (to do):** [SCRUM-47] Visual Restriction Layer and Access Request

### 📆 Week 3 (09/23) - Written Daily

| Member | Card | Status | % Complete | Delivery Estimate | Blocker |
|---|---|---|---|---|---|
| Augusto | [SCRUM-44] Document Viewer Interface with Pagination | In Progress | 40% | By Friday | Figuring out how to handle .doc file viewing |
| Alex | [SCRUM-43] Friendly Error Handling for Loading and Suggestions | In Progress | 99% | — | Code review requested |
| João | [SCRUM-27] User Log Registration | In Progress | 95% | Today | Just needs to fix conflicts |
| Davi Soares | [SCRUM-45] AI Suggestions Frontend | In Progress | 90% | Today | Struggling with frontend, having trouble with v-if |
| Luiz | [SCRUM-47] Visual Restriction Layer and Access Request | In Progress | 90% | — | Waiting on SCRUM-44 (Document Viewer Interface) to check for potential conflicts |

### 📆 Week 3 (09/25) - Written Daily

| Member | Card | Status | % Complete | Blocker |
|---|---|---|---|---|
| Davi Soares | [SCRUM-45] AI Suggestions Frontend | Delivered | — | — |
| Augusto | N/A - Document viewing fix and minor fixes | In Progress | — | — |
| João | N/A - Upload/review/duplicate fix (front and back) | In Progress | — | Waiting on Code Review |
| Alex | [SCRUM-43] Friendly Error Handling for Loading and Suggestions | Delivered | 100% | — |
| Luiz | [SCRUM-47] Visual Restriction Layer and Access Request | Delivered | 100% | — |


## Sprint 2

### 📆 Week 1 (10/05) - Written Daily

| Member | Card | Delivery Estimate | Blocker |
|---|---|---|---|
| Luiz | [SCRUM-67] Restructuring of the Actions Column in Document Listing | 10/05 (today) | None |
| Alex | [SCRUM-70] Review Submission Endpoint with Pending Status | 10/07 | None |
| Davi Soares | [SCRUM-65] Classification Model Implementation and Tag Extraction | 10/13/2026 | Pending: AI classification of the collection by group members |
| Augusto | [SCRUM-54] Drafting and Registration of the Terms of Adherence (LGPD) | 10/09 | None |
| João | [SCRUM-57] Personal Data Query, Edit and Deletion Request Endpoint | 10/07 | None |

### 📆 Week 1 (10/07) - Written Daily

| Member | Card | Delivery Estimate | Blocker |
|---|---|---|---|
| João | [SCRUM-58] Deleted Records Table | 10/09 | None |
| Luiz | [SCRUM-66] Dynamic Navbar by Profile | 10/07 | None |
| Alex | [SCRUM-71] Submission and Review Listing and Moderation Endpoint | 10/09 | None |
| Davi Soares | [SCRUM-65] Classification Model Implementation and Tag Extraction | 10/13/2026 | Pending: working on the collection extraction script and starting the training algorithm |
| Augusto | [SCRUM-54] Drafting and Registration of the Terms of Adherence (LGPD) | 10/09 | None |


### 📆 Week 1 (10/09) - Written Daily

| Member | Card | Status | % Complete | Delivery Estimate | Blocker |
|---|---|---|---|---|---|
| Augusto | [SCRUM-54] Drafting and Registration of the Terms of Adherence Draft | In Progress | 100% | 10/09 | Waiting on Code Review |
| João | [SCRUM-58] Deleted Records Table | In Progress | 100% | 10/09 | Available for Code Review |
| Davi Soares | [SCRUM-65] Classification Model Implementation and Tag Extraction | In Progress | — | 10/13/2026 | Pending: building the collection extraction script and starting the training algorithm |
| Luiz | [SCRUM-72] Logical Archiving of Documents by Area | In Progress | — | 10/10/2026 | None |
| Alex | [SCRUM-73] Access Request Management Endpoint | In Progress | — | 10/10/2026 | None |

### 📆 Week 2 (10/12) - Written Daily
*(Written daily due to the holiday)*

| Member | Card | Delivery Estimate | Blocker |
|---|---|---|---|
| Luiz | [SCRUM-81] Technical Review Evaluation and Decision Modal Component | 10/12/2026 | Waiting for the PR of card SCRUM-72 to be approved |
| Alex | [SCRUM-56] Granular Consent Acceptance/Refusal Registration and Query Endpoint | 10/13/2026 | Waiting for the PR of card SCRUM-55 to be approved |
| Augusto | [SCRUM-61] Data Subject Management / Profile Screen | 10/14/2026 | None |
| Davi Soares | [SCRUM-65] Classification Model Implementation and Tag Extraction | 10/13/2026 | Pending: building the collection extraction script and starting the training algorithm |
| João | No card for now (will pick one up tomorrow, 10/13) | — | Military service |

### 📆 Week 2 (10/14) - Written Daily

| Member | Card | Delivery Estimate | Blocker |
|---|---|---|---|
| João | [SCRUM-60] Traceability and Auditing | Today (10/14) | None |
| Alex | [SCRUM-76] Search Endpoint with Tag and Content Indexing | Today (10/14) | None |
| Luiz | [SCRUM-62] Terms Acceptance History Component in the Data Subject Area | Today (10/14) | None |
| Davi Soares | [SCRUM-65] Classification Model Implementation and Tag Extraction | 10/13/2026 | Pending: finish merging all responses to train the model |
| Augusto | [SCRUM-59] Authorship Anonymization in Documents by Deletion (LGPD) | 10/16/2026 | Fix the points raised by Isa and Luiz |


### 📆 Week 2 (10/16) - Written Daily

| Member | Card | Status | Delivery Estimate | Blocker |
|---|---|---|---|---|
| Augusto | [SCRUM-59] Authorship Anonymization in Documents by Deletion (LGPD) | In Progress | 10/16/2026 | Fix the points raised by Isa and Luiz |
| Alex | [SCRUM-76] Search Endpoint with Tag and Content Indexing | In Progress | Waiting on Code Review | Needs CR for approval |
| Alex | [SCRUM-79] Search Results Interface with Snippet Highlighting | In Progress | 10/18/2026 | Depends on SCRUM-76 |
| Luiz | [SCRUM-75] Ingestion and Events Tracking Endpoint | In Progress | 10/17/2026 | Depends on SCRUM-65 (Davi) |
| Davi Soares | [SCRUM-65] Classification Model Implementation and Tag Extraction | In Progress | 10/13/2026 (overdue) | Training the model with the collected data |
| João | [SCRUM-60] Traceability and Auditing (Edit and Deletion Log) | Delivered | 10/15/2026 | None (not merged yet because he was reviewing Alex's comment) |

### 📆 Week 3 (10/19) - In-Person Daily

| Member | Card | Status | Delivery Estimate | Blocker |
|---|---|---|---|---|
| Augusto | [SCRUM-59] Authorship Anonymization in Documents by Deletion (LGPD) | In Code Review | In CR | Waiting on Code Review |
| Augusto | [SCRUM-78] Consolidated Summary Display Component | Blocked | N/A (blocked) | UI is done, waiting for Bispo to decide the API contract |
| Alex | [SCRUM-76] Search Endpoint with Tag and Content Indexing | Delivered | — | None |
| Alex | [SCRUM-79] Search Results Interface with Snippet Highlighting | Delivered | — | None |
| Davi Soares | [SCRUM-65] Classification Model Implementation and Tag Extraction | In Progress | 10/21/2026 | Had issues with the classification and asked Professor Mineda for guidance |
| Luiz | [SCRUM-75] Ingestion and Events Tracking Endpoint | Delivered | — | None |
| João | [SCRUM-77] LLM Integration for Search Synthesis and Reformulation | In Progress | 10/21/2026 | Depended on SCRUM-76 (now delivered, so no longer blocking) |

### 📆 Week 3 (10/21) - Written Daily

| Member | Card | Delivery Estimate | Blocker |
|---|---|---|---|
| Augusto | [SCRUM-78] Consolidated Summary Display Component | N/A (blocked) | UI is done, waiting for Bispo to decide the API contract |
| Augusto | [SCRUM-82] Improvements to the Documents and Reviews Screen | Today (10/21) | Needs to write the PR description to send it to Code Review |
| Luiz | [SCRUM-80] General System Diagram | Friday (10/23) | None |
| Alex | [SCRUM-83] Document Selection and Deletion in Upload and New Review | Thursday (10/22) | None |
| Davi Soares | [SCRUM-65] Classification Model Implementation and Tag Extraction | Today (10/21) | - |
| João | Daily not submitted (as of 7:45 PM) | — | — |

## Sprint 3

### 📆 Week 1 (11/02) - No Daily
*(No daily held due to the holiday, All Souls' Day)*

### 📆 Week 1 (11/04) - Written Daily

| Member | Card | Delivery Estimate | Blocker |
|---|---|---|---|
| Luiz | [SCRUM-85] Recommended Documents Carousel on the Viewing Screen | Finished and merged | None |
| Luiz | [SCRUM-84] Dynamic Document Grouping Endpoint by Theme/Project | Finished and merged | None |
| Luiz | [SCRUM-88] Access Group Modeling and User Association | 11/06 | None |
| Augusto | [SCRUM-87] "Favorite/Save" Button and Personal Library Screen | 11/06 | Code Review |
| Augusto | [SCRUM-94] Access Request Component on the Viewing Screen | 11/06 | Code Review |
| João | [SCRUM-86] Favorites Endpoint | Today (11/04) | Code Review |
| Alex | [SCRUM-93] Access Requests Viewing and Listing on the Manager Dashboard | 11/05 | None |
| Davi Soares | [SCRUM-103/104] Authentication and Login Screen | 11/06 | None |



### 📆 Week 1 (06/11) - Written Daily

| Member | Card | Delivery Estimate | Blocker |
|---|---|---|---|
| Augusto | [SCRUM-87] "Favorite/Save" Button and Personal Library Screen | Finished and merged | None |
| Augusto | [SCRUM-94] Access Request Component on the Viewing Screen | Finished and merged | None |
| Augusto | [SCRUM-97] Notification Center / Dropdown in Header | Starting 11/07 | Login environment setup; fixing bugs in the same branch |
| Alex | [SCRUM-93] Access Requests Viewing and Listing on the Manager Dashboard | Finished, awaiting Code Review | None |
| Alex | [SCRUM-91] Employee and Group Management Tab on the Manager Dashboard | 11/07 | Waiting for João to complete the backend |
| Luiz | [SCRUM-88] Access Group Modeling and User Association | Finished | Pull Request validation requested |
| Luiz | [SCRUM-89] Group-Based Access Control and Confidentiality Middleware | 11/08 | None |
| João | [SCRUM-90] Access Groups Endpoints | 11/07 | None |
| Davi Soares | Ollama Server Setup for Developers | Finished | None |
| Davi Soares | [SCRUM-103/104] Authentication and Login Screen | Finished and merged | None |
| Davi Soares | [SCRUM-95] Notifications | 11/12 | None |


### 📆 Week 2 (09/11) - In-Person Daily

| Member | Card | Delivery Estimate | Blocker |
|---|---|---|---|
| João | [SCRUM-100] Screenshot and Content Copy Protection | Open - further investigation needed | Unable to prevent screenshots; solution left open for further investigation and double-check |

**Daily Discussion - Database Infrastructure and Backups**

- Discussed the backup strategy and the possibility of providing a shared cloud database hosted on a VM, allowing all developers to use a common database and generate data for backup testing.
- Davi proposed taking responsibility for the infrastructure during the final phase of the project, provided that changes to the main database logic are frozen once the team starts using the shared VM database.
- Augusto will review whether additional database fields or tables are needed before migrating to the shared environment.
- Based on the initial assessment, the Notifications feature appears to be the only one requiring new database fields or tables.
- The team will double-check the database requirements before proceeding with the migration.


### 📆 Week 2 (11/11) - Written Daily

| Member | Card | Delivery Estimate | Blocker |
|---|---|---|---|
| Augusto | No card assigned | Will pick up a new card tonight | No API development since Monday |
| João | [SCRUM-105] Manager Reviews Document Access Requests | 11/11 | Awaiting Code Review |
| Alex | [SCRUM-91] Employee and Group Management Tab on the Manager Dashboard | 11/11 | Frontend fixes pending |
| Davi Soares | [SCRUM-95] Notifications | Finished and delivered | None |
| Luiz | [SCRUM-106] Conditional Permissions Persistence by Confidentiality Level on Upload | Pull Request expected on 11/11; deadline set for 11/14 | None |

**Additional Updates**

- Davi Soares will focus on infrastructure and backup implementation starting 11/11, as previously agreed.
- Davi requested support from another team member to define and understand the business rules required for the backup process.
- Luiz transferred [SCRUM-101] to Davi Soares, following Monday's meeting, since Davi will be responsible for handling the VM-related implementation.

 