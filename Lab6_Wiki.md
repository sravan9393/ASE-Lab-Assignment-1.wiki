# Assignment_6 Objective : 

To create a CRUD API for data regarding the customers with fields such as customer id, customer name, customer email and methods for adding, viewing, updating and removing the customer. Also to create the command line functions using express framework.

## Submitted by :

**Dinesh Kumar Reddy Kusam :** Class ID - 14 and **Sravan Pagadala :** Class ID - 21

## Implementations:

* We have created the CRUD API for customers data with Customer_ID, Customer_Name, Customer_email.
* Implemented methods for adding, viewing, updating and removing the customer.
* Created command line functions using express framework.

## Functions :

* Implemented function for adding the customer.

    var addCustomer = (customerId,customerName,customerEmail) => {
    var CustomerInfo = fetchCust();
    var Cust = {customerId,customerName,customerEmail}

    var duplicateCust =  CustomerInfo.filter((Cust) => {
        return Cust.customerId === customerId;
    });

    if (duplicateCust.length === 0){
        CustomerInfo.push(Cust);
        saveCustomers(CustomerInfo);
        return Cust
    }


* Implemented function for viewing the customer.

var getAllCust = () => {
    return fetchCust();
};


    var getCust = (customerId) => {

    var CustomerInfo = fetchCust();

    var getCustomers =  CustomerInfo.filter((Cust) => {
        return Cust.customerId === customerId;
    });

    return getCustomers[0]


* Implemented function for updating the customer.

var updateCust = (customerId,customerName,customerEmail) => {

    var CustomerInfo = fetchCust();
    var Cust = {customerId,customerName,customerEmail}

    var filteredCust = CustomerInfo.filter((Cust) => {
        return Cust.customerId !== customerId;
    });

    if ( CustomerInfo.length !== filteredCust.length ) {
        filteredCust.push(Cust);
        saveCustomers(filteredCust);
        return Cust;
    }

* Implemented function for removing the customer.

    var removeCust = (customerId) => {

    var CustomerInfo = fetchCust();

    var filteredCust =  CustomerInfo.filter((Cust) => {
        return Cust.customerId !== customerId;
    });

    saveCustomers(filteredCust);

    return CustomerInfo.length !== filteredCust.length

## Command line functions using express framework:

* We have created the command line operations for customer related data as follows.

![](https://github.com/sravan9393/ASE-Lab-Assignment-1/blob/master/Lab6/Documentation/customer_options.PNG)

* Configured list of commands like add, list, read, update and remove commands.

![](https://github.com/sravan9393/ASE-Lab-Assignment-1/blob/master/Lab6/Documentation/add%2C%20view%2C%20remove%2C%20update.PNG)

* We have also implemented read, update and delete commands.

![](https://github.com/sravan9393/ASE-Lab-Assignment-1/blob/master/Lab6/Documentation/3.PNG)

* Outputs of all the commands :

For Adding the customer :

![](https://github.com/sravan9393/ASE-Lab-Assignment-1/blob/master/Lab6/Documentation/add.PNG)

For viewing the customer :

![](https://github.com/sravan9393/ASE-Lab-Assignment-1/blob/master/Lab6/Documentation/view.PNG)

For updating the customer :

![](https://github.com/sravan9393/ASE-Lab-Assignment-1/blob/master/Lab6/Documentation/update.PNG)

For removing the customers :

![](https://github.com/sravan9393/ASE-Lab-Assignment-1/blob/master/Lab6/Documentation/remove.PNG)

## Tasks :

* Dinesh Kusam -- Created Add, View functions.
* Sravan Pagadala -- Created Update and Remove functions


