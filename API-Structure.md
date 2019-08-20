### What is Node.js?

* Node.js is an open source server environment
* Node.js is free
* Node.js runs on various platforms (Windows, Linux, Unix, Mac OS X, etc.)
* Node.js uses JavaScript on the server

### REST intro

Let’s just make a quick intro to REST, to better understand the 4 actions we have on our disposal to interact with a database. They are called CRUD. Standing for **C**reate, **R**ead, **U**pdate and **D**elete. Using HTTP requests, we can use the respective action to trigger every of these four CRUD operations.

* POST is used to send data to a server — Create
* GET is used to fetch data from a server — Read
* PUT is used to send and update data — Update
* DELETE is used to delete data — Delete

### Our API's models

![Screenshot from 2019-08-20 23-02-13](https://user-images.githubusercontent.com/36296848/63384269-c80c2900-c39e-11e9-9540-266f495beaa3.png)

I implemented the API with three main models:

* **helpless** composed by: completeName, birthyear, lifeHistory, need, schedule, location and city.

For this model, we can make calls to the API in order to:

```
  #Create and save a new Helpless
  app.post('/helpless', helpless.create);

  #Retrieve a single Helpless with helplessId
  app.get('/helpless/:helplessId', helpless.findOne);

  #Retrieve all Helpless
  app.get('/allhelpless', helpless.findAll);

  #Retrieve all Helpless by city
  app.get('/allhelpless/:city', helpless.findAllByCity);

  #Delete a Helpless with helplessId
  app.delete('/helpless/:helplessId', helpless.delete);

  #Update a Helpless with helplessId
  app.put('/helpless/:helplessId', helpless.update);
```

* **donor** composed by: completeName, email,donationType, helpType,location and city.

For this model, we can make calls to the API in order to:

```
  #Create and save a new Donor
  app.post('/donor', donor.create);


  #Retrieve a single Donor with donorId
  app.get('/donor/:donorId', donor.findOne);

  #Retrieve all Donors by city
  app.get('/donors/:city', donor.findAllByCity);

  #Retrieve all Donors
  app.get('/donors', donor.findAll);

  #Delete a Donor with donorId
  app.delete('/donor/:donorId', donor.delete);

  #Update a Donor with donorId
  app.put('/donor/:donorId', donor.update);
```

* **volunteer** composed by: completeName, email,birthyear,location and city.

For this model, we can make calls to the API in order to:

```
  #Create and save a new Volunteer
  app.post('/volunteer', volunteer.create);

  #Retrieve a single Volunteer with volunteerId
  app.get('/volunteer/:volunteerId', volunteer.findOne);

  #Retrieve all Volunteer
  app.get('/volunteers', volunteer.findAll);

  #Retrieve all Volunteers by city
  app.get('/volunteers/:city', volunteer.findAllByCity);

  #Delete a Volunteer with volunteerId
  app.delete('/volunteer/:volunteerId', volunteer.delete);

  #Update a Volunteer with volunteerId
  app.put('/volunteer/:volunteerId', volunteer.update);
```





