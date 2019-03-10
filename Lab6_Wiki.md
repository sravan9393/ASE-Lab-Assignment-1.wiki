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


