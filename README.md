# Creating Tables and Constraints for a Pet Salon Database

## Objective
This project turns an entity-relationship design for a pet salon into working SQL tables. It uses primary keys, foreign keys, unique and check constraints, and subtype tables to enforce the business rules. Well-defined constraints protect data quality, because the database itself rejects records that break the rules, such as a pet with no owner or an unknown species.

## Skills Learned
- Writing CREATE TABLE statements with appropriate data types and NOT NULL rules
- Naming primary key, foreign key, unique, and check constraints
- Modeling superclass and subclass tables that share a primary key
- Enforcing allowed values with CHECK constraints
- Building a composite primary key for a bridge table
- Reviewing AI-generated SQL against a design before running it

## Tools Used
- Oracle Live SQL (the SQL environment named in the assignment; my screenshots were taken in Oracle FreeSQL)
- Lucid (ERD tool named in the assignment, used for the earlier design)
- ChatGPT (named in the assignment as an optional learning aid)
- Claude (AI tool I used to check syntax and cross-reference my diagram)
- Microsoft Word (used to collect the screenshots and solutions)

## Steps

### Part 1: Customer and Its Subtypes
I created the customer table with a primary key, a unique email address, and a check that limits the customer type to IND or BUS. The individual_customer and business_customer tables each use custid as both their primary key and a foreign key back to customer. Business customers also have a unique tax ID.

![Ref 1: Create table statement for customer, with a primary key, a unique email constraint, and a check constraint on the customer type, followed by the sysdate query.](images/ref1.png)
*Ref 1: Create table statement for customer, with a primary key, a unique email constraint, and a check constraint on the customer type, followed by the sysdate query.*

![Ref 2: Create table statement for individual_customer, with a primary key and a foreign key that references customer, followed by the sysdate query.](images/ref2.png)
*Ref 2: Create table statement for individual_customer, with a primary key and a foreign key that references customer, followed by the sysdate query.*

![Ref 3: Create table statement for business_customer, with a primary key, a unique tax ID, and a foreign key that references customer, followed by the sysdate query.](images/ref3.png)
*Ref 3: Create table statement for business_customer, with a primary key, a unique tax ID, and a foreign key that references customer, followed by the sysdate query.*

### Part 2: Groomer and Service
I created the groomer table with a primary key on groomid. The service table has a primary key, a check that the price is zero or greater, and a check that the duration is greater than zero.

![Ref 4: Create table statement for groomer, with a primary key on groomid, followed by the sysdate query.](images/ref4.png)
*Ref 4: Create table statement for groomer, with a primary key on groomid, followed by the sysdate query.*

![Ref 5: Create table statement for service, with check constraints on price and duration, followed by the sysdate query.](images/ref5.png)
*Ref 5: Create table statement for service, with check constraints on price and duration, followed by the sysdate query.*

### Part 3: Pet and Its Subtypes
The pet table references customer through a foreign key and only allows DOG or CAT as the species. The dog and cat tables each share the pet's primary key and reference pet through a foreign key. The cat table also limits the declawed value to YES or NO.

![Ref 6: Create table statement for pet, with a primary key, a check on species, and a foreign key to customer, followed by the sysdate query.](images/ref6.png)
*Ref 6: Create table statement for pet, with a primary key, a check on species, and a foreign key to customer, followed by the sysdate query.*

![Ref 7: Create table statement for dog, with a primary key and a foreign key that references pet, followed by the sysdate query.](images/ref7.png)
*Ref 7: Create table statement for dog, with a primary key and a foreign key that references pet, followed by the sysdate query.*

![Ref 8: Create table statement for cat, with a primary key, a check on the declaw value, and a foreign key that references pet, followed by the sysdate query.](images/ref8.png)
*Ref 8: Create table statement for cat, with a primary key, a check on the declaw value, and a foreign key that references pet, followed by the sysdate query.*

### Part 4: Appointment and Appointment_Service
The appointment table has foreign keys to pet and groomer. The appointment_service bridge table resolves the many-to-many link between appointments and services. Its primary key combines appid and servid, and it has foreign keys to both tables.

![Ref 9: Create table statement for appointment, with a primary key and foreign keys to pet and groomer, followed by the sysdate query.](images/ref9.png)
*Ref 9: Create table statement for appointment, with a primary key and foreign keys to pet and groomer, followed by the sysdate query.*

![Ref 10: Create table statement for appointment_service, with a composite primary key, a check on the charged price, and foreign keys to appointment and service, followed by the sysdate query.](images/ref10.png)
*Ref 10: Create table statement for appointment_service, with a composite primary key, a check on the charged price, and foreign keys to appointment and service, followed by the sysdate query.*

### Part 5: Reflection on Using AI
I used Claude for syntax help, especially composite keys and constraint names, and to cross-check the script against my diagram. It was less helpful when I asked it to delete tables I did not need, which caused errors, and it made small formatting mistakes that did not match the class examples. I treated each AI output as a draft. I compared it against my design, ran it in small pieces, and kept only the parts I understood. I missed one check on the groomer table at first, and I caught it before submitting by asking the AI to review everything.
