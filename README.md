# Downstream API Client Starter

Reusable Spring Boot starter for ARR, CIS, PIS downstream APIs.


````text
I need a spring boot api-client where I will setup all my downstream apis call, so that my micro services can integrate the client as dependency and use it.
each micro service may not use all the endpoint, so if any microservice want to use only cis api, it should bind the property in its properties,
so that only cis call will be configured.

As all the apis like arr or css use actual downstream api call using oauth in rest template, so all the require configuration may be change based on the different micro-service based on different ClientID. 

We need a proper design structure for this, so that our code will be reuseable and later [oint of time we can integrate any new api in our api-client, so that any microservice can easily use it without any extra repeated effort like implementing cis in both microservice1 and microservice2. they will use the api-client as dependency and call the api directly.

Also suggest best design should we publish separate artifact for each downstream api like arr or css, or only one artifact so that we can use only the required api from all available? 



I will have implementation of below endpoints in my api-client.
- arr (account arrangement)
   requestBody: accountId, productCode
   response: lifecycleCode, status
- cis (customer information summary)
   request: accountId
   response: fname, lname, eci, email
- pis (product information summary)
   request: productId
   response: productName, price etc...
````

````text
create a spring boot project with all of this
````