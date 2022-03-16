# RESTful Service Endpoints


*  **AddressController**

    * @GetMapping -> “/address/all”, “/address/all/”
      * Description: gets all addresses in persisted in database
      * Parameters: none
      * Return value: List of AddressDto


    * @GetMapping -> “/address/{id}”, “/address/{id}/”
      * Description: gets address with specific ID from database
      * Parameters: int id (address’ id)
      * Return value: AddressDto

    * @GetMapping -> “/address/{id}/persons”, “/address/{id}/persons/”
      * Description: gets all people that live at the specified address
      * Parameters: int id (address’ id)
      * Return value: List of PersonDto

    * @PostMapping -> “/address”, “/address/”
      * Description: creates address with specified parameters
      * Parameters: String city, String streetAddress, String postalCode, Integer  unitNr, Integer personId
      * Return value: AddressDto


* **CustomerController**

    * @GetMapping -> “/customer/view/all”, “/customer/view/all/”
      * Description: gets all customers persisted in database
      * Parameters: none
      * Return value: List of CustomerDtos


    * @GetMapping -> “/customer/view/{id}”, “/customer/view/{id}/”
      * Description: gets customer with specified roleId
      * Parameters: int id (customer’s id/roleId)
      * Return value: CustomerDto


    * @GetMapping -> “/customer/login”, “/customer/login/”
      * Description: gets customer with specified email
      * Parameters: email (i.e associated Person's email) and password
      * Return value: CustomerDto
 
    * @PutMapping -> "/customer/{username}/updatePasword", "/customer/{username}/updatePassword/"
      * Description: updates the customers active password
      * Parameters: email/username (i.e associated Person's email), current password, newPassword
      * Return value: CustomerDto

    * @PutMapping ->"/customer/{customerId}/payForOrder/{itemOrderId}","/customer/{customerId}/payForOrder/{itemOrderId}/"
      * Description: allows the customer to pay for a specific ItemOrder, changes boolean "Paid" to true for a specific instance of ItemOrder that belongs to the customer. 
      * Parameters: customer Id/RoleId and the itemOrderId
      * Return value:CustomerDto

    * @PostMapping -> "/customer/create/{personId}/", "/customer/create/{personId}/"
      * Description: creates customer with specified parameters
      * Parameters: Integer personId, String password
      * Return value: CustomerDto

    * @DeleteMapping -> "/customer/delete/{customerId}/", "/customer/delete/{customerId}/"
      * Description: deletes customer
      * Parameters: Integer customerId/RoleId
      * Return value: void

*  **ItemOrderController**

    * @GetMapping -> “/itemOrder/all”, “/itemOrder/all/”
      * Description: gets all ItemOrders persisted in database
      * Parameters: none
      * Return value: List of ItemOrderDto

    * @PostMapping -> “/itemOrder/create/{itemOrder}/”, “/itemOrder/”
      * Description: creates itemOrder with specified parameter
      * Parameters: ItemOrder itemOrder
      * Return value: ItemOrderDto

    * @GetMapping -> “/itemOrder/{id}”, “/itemOrder/{id}/”
      * Description: gets all ItemOrders with specified id
      * Parameters: int id (itemOrder’s id)
      * Return value: ItemOrderDto

    * @GetMapping -> “/itemOrder/{customer}”, “/itemOrder/{customer}/”
      * Description: gets all ItemOrders from specific customer
      * Parameters: Customer customer
      * Return value: List<ItemOrderDto>

 * **OwnerController**

    * @GetMapping -> "/owner/view", "/owner/view"
      * Description: Retrieve the owner from the database
      * Parameters: none
      * Return value: List of OwnerDtos

    * @PostMapping -> "/owner/create/", "/owner/create"
      * Description: gets Owner with specified id
      * Parameters: integer personId
      * Return value: OwnerDto

    * @PutMapping -> "/owner/{id}/update/", "/owner/{id}/update"
      * Description: Updates owner password
      * Parameters: ownerId/personId
      * Return value: OwnerDto
 
    * @GetMapping -> "/owner/view/{id}", "/owner/view/{id}/"
      * Description: gets owner based on ownerId/personId
      * Parameters: integer ownerId/personId
      * Return Value: OwnerDto

    * @DeleteMapping -> "/owner/{id}/delete", "/owner/{id}/delete/"
      * Description: Deletes owner from database
      * Parameters: integer ownerId
      * Return value: none


  * **PersonController**

   * @GetMapping -> "person/view/all", "person/view/all/"
      * Description: gets all people in the database
      * Parameters: none
      * Return value: List of PersonDtos

  * @GetMapping -> "person/view/{id}", "person/view/{id}/"
    * Description: gets person with specified id
    * Parameters: int personId
    * Return value: present

  * @PostMapping -> "/person/create", "/person/create/"}
    * Description: creates person
    * Parameters: String name, String email, Integer addressId
    * Return value: PersonDto

  * @PutMapping -> "/person/update/{id}/", "/person/update/{id}"
    * Description: update person with specified id with the specified parameters
    * Parameters: String name, String email, Integer addressId, Integer id
    * Return value: PersonDto

  * @DeleteMapping -> "/person/delete/{id}/" , "/person/delete/{id}"
    * Description: deletes all people and their addresses from database
    * Parameters: integer personId
    * Return value: none

*  **ItemController**

  * **Get All Item "/item/view/all" or "/item/view/all/"**
    * description: get all items persisted in the database
    * input: none
    * output: all the items as a list of objects

  * **Get Item by ID "/item/view/{id}" or "/item/view/{id}/"**
    * description: get item with specified itemId
    * input: an item id
    * output: an itemDto

  * **Get Item By Availability "/item/view/{availability}" or "/item/view/{availability}/"**
    * description: get items with specified availability
    * input: an item's availability as a String
    * output: a list of itemDto

  * **Get Item By ItemType "/item/view/{itemtype}" or "/item/view/{item type}/"**
    * description: get items with specified item type
    * input: an item's itemType as a String
    * output: a list of itemDto

  * **Create Item "/item" or "/item/"**
    * description: create item with specified parameters
    * input: a name as a String, a stock as an int, a price as a float, an availability as a String, an type as a String
    * output: a new itemDto

  * **Update Item  "/item/update/{id}" or "/item/update/{id}"**
    * description: update item with specified parameters
    * input: an item as an Item, an availability as a String, an type as a String, a stock as an int, a price as a float, a name as a String
    * output: the updated itemDto

  * **Delete Item  "/item/delete/{id}" or "/item/delete/{id}/"**
    * description: delete item with specified Id from the database
    * input: an item as an Item
    * output: a String



* **SpecificItem Controller**

  * **Get All SpecificItem "/specificItem/view/all" or "/specificItem/view/all/"**
    * description: get all specific items persisted in the database
    * input: none
    * output: all the specific items as a list of objects

  * **Get SpecificItem by ID "/specificItem/view/{id}" or "/specificItem/view/{id}/"**
    * description: get specific item with specified specificItemId
    * input: a specificItem id
    * output: a specificItemDto

  * **Create SpecificItem "/specificItem/create" or "/specificItem/create/"**
    * description: create specific item with specified parameters
    * input: an orderId as an int, an itemId as an int, a quantity as an int
    * output: a new specificItemDto

  * **Update SpecificItem  "/item/{id}/update" or "/item/{id}/update"**
    * description: update specific item with specified parameters
    * input: a quantity as an int, a specificItemId as an int
    * output: the updated specificItemDto

  * **Delete SpecificItem  "/item/{id}/delete" or "/item/{id}/delete/"**
    * description: delete specific item with specified Id from the database
    * input: a specific item id as an int
    * output: void


* **BusinessScheduleController**


  * @GetMapping -> “/businessSchedule/all”, “/businessSchedule/all/”
    * Description: gets all business schedules persisted in the database
    * Parameters: none
    * Return value: List of BusinessScheduleDto

  * @GetMapping -> "/BusinessSchedule/view/{id}", "/BusinessSchedule/view/{id}/"
    * Description: gets business schedule with the specified id
    * Parameters: int id
    * Return value: BusinessSchduleDto

  * @PostMapping ->"/businessSchedule/create", "/businessSchedule/create/"
    * Description: creates a business schedule for the store
    * Parameters: Day day, Time startTime, Time endTime, Owner owner
    * Return value: BusinessScheduleDto

  * @PutMapping -> "/businessSchedule/update/{id}/" , "/businessSchedule/update/{id}"
    * Description: update business schedule with specified id with the specified parameters
    * Parameters: Day day, Time startTime, Time endTime, Integer scheduleId, Owner owner
    * Return value: BusinessScheduleDto

  * @DeleteMapping -> "/delete/BusinessSchedule/{id}", "/delete/BusinessSchedule/{id}/"
    * Description: deletes all business schedules that match the Id from the database
    * Parameters: Integer businessScheduleID
    * Return value: void

* **EmployeeShiftController**

  * @GetMapping -> "/employeeShift/all", "/employeeShift/all/"
    * Description: gets all employee shifts persisted in the database
    * Parameters: none
    * Return value: List of EmployeeShiftDto

  * @GetMapping -> "/employeeShift/view/{id}", "/employeeShift/view/{id}/"
    * Description: gets employee shift with the specified id
    * Parameters: int employeeShiftId 
    * Return value: EmployeeShiftDto

  * @PostMapping -> "/employeeShift/create", "/employeeShift/create/"
    * Description: creates an employee shift
    * Parameters: Time startTime, Time endTime, Integer SheculeId, Owner owner
    * Return value: EmployeeShiftDto

  * @PutMapping -> “/employeeShift/update/{id}/”
    * Description: update employee shift with specified id with the specified parameters
    * Parameters: Time startTime, Time endTime, Integer SheculeId
    * Return value: EmployeeShiftDto

  * @DeleteMapping -> "/employeeShift/delete/{id}", "/employeeShift/delete/{id}/"
    * Description: deletes all employee shifts with this Id from the database
    * Parameters: Integer id 
    * Return value: void

# Software Quality Assurance Plan:
> Unit testing based on JUnit framework covers Service Tests and Persistence Tests. The Dtos and Controllers are not covered by unit testing. Instead, they are covered by integration testing in Postman.
//insert code coverage metrics from EclEmma here

* Service Tests:
The Service Tests are done using the JUnit framework. A Service Test class holds an instance of a Repository and a Service class and calls each Service method. If an incorrect input is passed as a parameter, the Service Test Class ensures that the correct error message is displayed.  If the parameters are correct, then the Service Test class will assert that the method functions correctly.
> Example: TestItemService holds an instance of the Item class and calls its methods, asserting afterwards that the method behaves as intended.	
//can include pictures of tests passing as an example here

* Persistence Tests:
The Persistence Tests are done using the JUnit framework. Each Persistence Test class holds an instance of required repositories. The purpose of the persistence tests is to ensure that the persisting of data to the database and its retrieval both work.
For each persistence test, an instance of a class from the domain model is created, persisted, set to null, and recovered using an instance of a repository. The tests then ensure that the recovered object has equal fields to the object that was persisted.
//can include pictures of tests passing as an example here

* Controller and Dto Tests:
//add Postman testing here



# Meeting Minutes:
March 8 2022: 1 hour meeting
Discussion of domain model
Adaptation of domain model to accommodate for SpecificItem and Owner’s password
Delegation and discussion of controllers and service classes.
March 10 2022: 1 hour meeting
Discussion of implementation of scheduling functionality of CostLo for store and employees. 
Delegation of code development for newly created model changes.
Delegation of controller testing and service test files.
March 12 2022:
General discussion and debugging of problems encountered during controller and service testing.
Addressing of common merge issues caused by changes in model and dao while service testing.
March 14 2022:
Addressing issues while debugging controllers methods with Postman.
March 15 2022:
Discussing of Use-Case implementation, general controller finalizations and discussion of integration testing.


# Key design decisions: 
Added SpecificItem class to avoid data duplication
Item class has two enums in order to keep track of what kind of item it is (Household, Food, Electronics, Toy) as well as its availability (Unavailable, Online, PickUp, InPerson): ItemType and Availability.
Addition of BusinessSchedule class, along with persistence, dao, dto, controller and more.
Addition of EmployeeSchedule class, along with persistence, dao, dto, controller and more.
While many use cases are undergone by the customer, use case methods that pertain to to updating, deleting and creating itemOrders and specificItems should be located in their respective controllers, and solely called by the customer. This was done to ensure good practice.
//add more here

# Success Spectrum:
![Screen Shot 2022-03-12 at 2 37 33 AM](https://user-images.githubusercontent.com/89990471/158008768-9ccaead5-4489-4a9f-aef9-fc1cb4f35644.png)
![Screen Shot 2022-03-12 at 2 37 54 AM](https://user-images.githubusercontent.com/89990471/158008784-1e6e0baf-10ab-40a2-a2ef-31c20a488e3e.png)
