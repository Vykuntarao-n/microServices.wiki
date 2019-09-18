# Welcome to the microServices wiki!

## Defining the Microservices
### Microservices Explanation
#### Understanding the Monolith
#### Understanding Microservices 
### Practical Considerations

# What are Microservices

Best described as
An Architectural Style

An alternative to more traditional monolithic applications

Decomposition of single systems into a suitable small services, each running as independent process and intercommunicating via open protocols

# Definitions from the experts

Developing a single application as a suite of small services, each running in its own and communicating with lightweight mechanisms, often an HTTP resource API. 
```
- Martin Fowler
```


Fine Grained SOA
```
- Adrian Cockcroft - Netflix
```

# Microservices - Working Definition 

* Composing a single application using a suite of small services
(rather than a single monolithic application) 

* Each running as independent process
(not merely modules/components with a single executable)

* Inter communicate via open protocols
(Like HTTP/REST or messaging)

* Separately Written deployed scale and maintained
(potentially in different languages)

* Services encapsulate business Capability
(rather than language constructs (classes, packages) as primary way to encapsulate

* Services are independently replaceable and up gradable 

# Microservices are _**not**_ the same as SOA

* SOA is about integrating various enterprise applications.
* Microservices are mainly about decoupling single applications. 
* A Silver bullet 

The microservices approach involves drawbacks and risks.
NEW ! you may be using microservices now and not Know it !! 

# Module Outline
Defining Microservices

* Microservices Explanation
* Understand the Monolith
* Understand Microservices

Practical Considerations 

# Microservices example

* Consider a monolithic shopping cart application
  * Web Mobile Interfaces
  * Functions for: 
    * Searching for products
    * Product Catalog
    * Inventory Management
    * Shopping Cart
    * Checkout
    * Fulfillment

* How would this look with microservices ? 

![](https://github.com/Vykuntarao-n/microServices/blob/master/wiki/monolithicApplictaion.PNG)

When we look monolithic application details, here is how it look like  

![](https://github.com/Vykuntarao-n/microServices/blob/master/wiki/monolithicApplictaion_Details.PNG)

