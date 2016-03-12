####Method

Simple and pragmatic. Find "a" solution and then improve. Avoid the best solution first.

####Model

To develop the library I will use a simple data model based on the concept of Buildings with Apartments. So, this means we basically have two concepts that are related by a **contains** relationship (i.e. a building contain apartments).

**Building**
* Id
* Name

**Apartment**
* Id
* Name
* Owner
* Resident
* Building Id

####Infrastructure

* MySQL
  Database: amerepo
  User: admin
  Pass: *****
  
