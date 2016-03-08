###Course of Action

Let´s keep it as pragmatic, easy and iterative as possible. To avoid looping into complexity to early, the approach is to create simple steps that will incrementally develop the library. So, the course of action for now:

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

#####Project Structure

root
  secure
  src
    repository.php
  test
    repository_test.php
  index.php

#####Planing

1. Create project structure (pending)
2. Create basic test cases for reading and writing Buildings. (pending)