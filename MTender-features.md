**MTender** is based on a tightly coupled modular solution and on a secure and service-oriented architecture, facilitating the exchange of structured information with external information systems using different types of data sources. The central unit itself is designed in a modular way, so that it can solely ensure data exchange, or also operate as process manager (i.e. smart database).

Multiple databases can be synchronised using a single front-end, which allows for implementation in decentralised or multi-tier settings. Given that the central unit is designed to operate as a multi-platform interoperable system, it is underpinned by the certification of distributed electronic procurement platforms that meet functional requirements established under open source conditions. The system can be adapted to different market structures for the provision of (de)centralised e-procurement services and to different approaches regarding the funding or cost-allocation of the system.

The following table provides a high-level description of the MTender modules:

|Feature|Description|
| ------------- | ------------- |
|**Web Portal**|Single government portal providing open access to the eProcurement system and publishing all relevant information on public procurement in Moldova for all public procurement process stakeholders, including civil society.|
|**BPE**|The Business Processing Engine (BPE) is the logical layer responsible for identifying an event, and then selecting and executing the appropriate reaction. It can also trigger a number of assertions. Processing involves tracking and analysing streams of data from events to support better insight and decision making. The rest of the modules are components that ‘work’ as a demand of the BPE.|
|**eBudget**|eBudget allows the online definition and preparation of expenditure items, funding sources, periods of budgeting and budgets in structured form.|
|**ePlanning**|ePlanning allows the scheduling of public procurement procedures from yearly and individual perspectives. Procurement planning involves adopting a coherent approach to the acquisition of work, goods, or services, the definition of the procurement process, the engagement of stakeholders, and the governance of the project.|
|**eAccess**|eAccess allows user administrations on the CDU side to set the workflow, validation rules, data structure and other features of the tender information to be published by the NEPPs.|
|**eNotices**|The eNotices module supports the dispatch of procurement notices for online publication.|
|**eClarification**|The eClarification module allows economic operators to communicate with the contracting authority and request clarifications, both during the tendering process and at the end of the tendering period.|
|**eSubmission**|This module must allow economic operators to prepare their bids in a structured and secure way in response to a contract notice and to submit their bids electronically, using the interactive submission workflows of the electronic procurement system.|
|**eQualification**|This module handles the legal, economic and financial qualification of the tenderer selected for the award of a public contract through European Single Procurement Document (ESPD).|
|**eAuction**|eAuction must facilitate configuration, coding of bidders, and management of electronic auctions.|
|**eEvaluation**|This module provides tools to support the evaluation of tenders by the contracting authorities.|
|**eAwarding**|The module allows for preparation of the contract and awarding of the contract, as well as notifying the stakeholders involved.|
|**eContract Management**|eContract Management is designed to monitor a contract, and any requests and changes once it has been signed. This includes amendments and extensions, deliverables, and performance reports.|
|**eMonitoring**|This module must allow data extraction as well as access to reports and analysis of the data stored in the database. The module will follow the model developed by Transparency International to monitor and analyse public procurement data.|
|**Document Management**|This module is responsible for generating, registering and archiving the decrypted human readable version of the tender documents.|
|**eInvoicing**|This module encompasses the process of issuing, transmitting, and receiving of invoices in a structured electronic format, which allows for their automatic and electronic processing.|
|**eRegistration**|This module allows the creation of users and their registration in the system, creating a unique ID for each user and user record.|
|**eAuthentication**|This module is responsible for identifying the users, and obtaining and setting their authorisation to perform specific actions within the system.|
|**eNotification**|This module enables communications among system users and notifications on new events in the public procurement process.|
|**Cabinets for single users**|Cabinets are dedicated work areas for single users (PPA, Remedies Body and central purchasing bodies) located on the public portal within the system, where they can execute their specific functions and access the information they need within the system.|
|**eComplaint**|This module enables the registration, examination and settlement of complaints using electronic processes within the MTender system.|

Complete information about the functional, non-functional and technical requirements can be consulted at: [Functional, non functional and technical specifications](https://github.com/MTendereProcurementSystem/MTender-Description/blob/master/supporting%20documents/MTender_Technical%20Specification_v17.0.pdf)