# RESTful Service Endpoints


#  **AddressController**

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


# **CustomerController**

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

#  **ItemOrderController**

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

 # **OwnerController**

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


# **PersonController**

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

# **Item Routes /item**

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



# **SpecificItem Routes /specificItem**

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


# **BusinessScheduleController**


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

# **EmployeeShiftController**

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
