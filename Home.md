# Setup Schema
Create property fields
Select from one of the data-types
Number
Text
Date
Phone number
Attachment 
Ratings
Setup formula fields to enable default values assignment
and many more.

Setup additional attributes such as "Prompt-Text" and display style
Enable share and like system functions
Enable SEO on the property

Define the schema objects as AbstractObject /  DerivedObject
Derived Objects inherit properties from the base class Abstract Object

# Setup schema methods
Setup get/set methods on a property or a group of properties
Methods/functions will be specified at the schema level.

Methods will be specified as part of the CRUD set.
The properties and relations that may be created, read, updated or deleted will be mentioned as part of the method itself.

Record level security (for update, read & delete methods) will be defined at the record level.


# Setup Schema Relationships
Remote object lookups
1-1 relationship
1-many relationship
many-many relationships, setup junction records

Setup default value assignment


# Define schema view type
Gallery view (Pinterest style)
Calendar view for dates
Post-card view
Blog page view
and many more.


# Authorizations - System roles and security
Assign schema methods to specific roles and mention properties that each role should have access to.

Levels of security
Record level security
Org level security
Role level security
User level security
Domain level access, User level content (all schema records) is public unless otherwise specified


# Setup state transition definitions
Setup schema states that define the lifecycle of the business object.
Eg. A purchase order object will migrate within the following states:
CREATED / DRAFT
SENT FOR APPROVAL
PENDING APPROVAL
APPROVED
REJECTED
AWAITING VENDOR PICKUP
and many more

# Setup External Integrations 
(via trigger definition configured in JSON)
Available out-of-the-box
-Quickbooks, pass accounting entries
-Mailgun, outbound emailing
-eXotel, phone calling and SMS
and many more

# Setup Master data via mass data ingestion
Import master data / create records from xls