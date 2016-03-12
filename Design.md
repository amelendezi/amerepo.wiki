####Method

Simple and pragmatic. Find "a" solution and then improve. Avoid the best solution first.

####Model

To develop the library I will use a simple data model based on the concept of Buildings with Apartments. So, this means we basically have two concepts that are related by a **contains** relationship (i.e. a building contain apartments).

**Building**
* id :: int -> primary key with a.i.
* instanceId :: varchar (36) -> Guid
* name :: varchar (70)

**Apartment**
* id :: int -> primary key with a.i.
* name :: varchar (70)
* owner :: varchar (70)
* resident :: varchar (70)
* building_instanceId :: varchar (36) -> reference key to building

####Infrastructure

**MySQL 5.0.11**
*  Database: amerepo
*  User: amerepouser
*  Pass: fGP37qjthhAp9RU8
  
