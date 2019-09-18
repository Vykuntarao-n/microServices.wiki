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
```
Developing a single application as a suite of small services, each running in its own and communicating with lightweight mechanisms, often an HTTP resource API. 
_- Martin Fowler_
```

```
Fine Grained SOA
_- Adrian Cockcroft - Netflix_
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
    * Inventor Management
    * Shopping Cart
    * Checkout
    * Fulfillment

* How would this look with microservices ? 

![](https://github.com/Vykuntarao-n/microServices/blob/master/wiki/monolithicApplictaion.PNG)

When we look monolithic application details, here is how it look like  

![](https://github.com/Vykuntarao-n/microServices/blob/master/wiki/monolithicApplictaion_Details.PNG)

# Monolithic Challenges 

The monolithic architecture is looking great and works fine as well, then why we need the microservices application ? 

![](https://github.com/Vykuntarao-n/microServices/blob/master/wiki/monolithicApplictaion_challenges.PNG)


In last 15 years we have smartphones, tablets, smart TV's watches and watches. The controller we have in the monolithic is not designed for the web interfaces are not designed for the other channels. Also we have to think about the mobile networks they are sensitive to chatty interfaces !!  We also have to think about the different type of persistence and backed technologies. 10 years ago we have only the relational databases. One size fits all solutions for us for many years. But no we have lot of specialized technologies that offer really super performance for specific use case. 

For example think about the our product search our product search is going to be much faster and much more robust if we can get it out of a RDBMS and use something like Elastic Search. 

Product reviews are stored more flexibly in a document store like MongoDB and plus with the something like MongoDB we donot have to worry about the things like schema changes. 

Shopping cart will be lot faster if we can use the simple key value store like Redis. 

Plus we still have needs to access legacy back end technologies like let;s say SAP for orders and shipping. 

We might decided it;s much easier to let PayPal handle all the payments for us. 

Now please don't think from this diagram here that relational databases are going away !! They are still the Swill Army Knife of storage technology. The point here is that we ate more likely to embrace a plethora of back end technologies in our single application written in a single language we have to streach a bit to accommodate all the various needs for one thing I will have to have all of the jars and supporting libraries for all of these technologies in single executable. 

![](https://github.com/Vykuntarao-n/microServices/blob/master/wiki/monolithicApplictaion_challenges_1.PNG)

Here is another thing to think about our monolithic code base is a single application. Its a single code base. Now if its small enough it;s pretty easy for a single team to implement feature say from a list of features here a backlog and relatively easy to manage source using the source code management and it is fairly easy to test and deploy hopefully using some type of techniques like Continuous Integration and Delivery(CICD) pipeline. What if the system is large and complex and what if there are large number of features need to to be implemented reasonably quickly. Well we are going to need a large teams and inevitably will have a large codebase and large teams are. Large teams are hard to manage and so our codebase. So the predictable response here from a management perspective is perhaps what we will we do is will back our big team down into little teams each one working a subset of features and each one dedicated to maintaining their separate code base for a single modules of a large application something like a jar. This approach might mean that we need to have a separate team in charge of assembling our separate modules into the completed application and then subjecting  the entire thing to our CICD pipeline. 

Here is the problem, actually there are several problems here !! the big problem for all of this is what happens when a flaw is discovered late in the pipeline such as User Acceptance testing. Now we cant deploy the application until we fix the problem or at last back it out. 

Then the problem is that the assembly team us continuously working out to try to find out the bets Version of the each tema;s components to deploy to get the optimal deliver delivery of features versus the quality that we need. And then they will be putting pressure on the original teams to spit to fix specific issues in specific versions of specific modules. 
