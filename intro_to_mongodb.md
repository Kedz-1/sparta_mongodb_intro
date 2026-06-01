# Intro to MongoDB
mongoDB is a document database that stores JSON-like documents, which allows you to store data with flexible schema and provides querying and aggregation tools for access and analysis.

## MongoDB Use Cases

## Advantages
- Document-oriented storage
- Easy scaling(horizontal)
- Fast/Efficient
- Open Source
    - Publically available
    - Source code can be edited/changed at will
    - Free to use, at scale > no license fees etc.
    - Code can be distributed at will
- Flexible


## Disadvantages:
- High memory usage and data redundancy
- Can be inconsistent
- Unsupported transcations 

## Use Cases:
- Social Media posts/data
- API data (JSON)
- Mobile App Backend
- Caching
    - E.g. shopping cart
- Product info
- Media files/data
- CRM systems
    - Heavy text aspects
- IoT and Sensor data
- Logs and monitoring data
- Gaming data 
- Chat systems/apps 


## MongoShell
By default mongosh will open with `test` 

We can create and switch to a new database with the `use` command

`use db_health_check`


Once we run this command, the test> database indicator should change to the specified collection.


## Commands
- mongosh 
    - to start the client
- db.createCollection('example')
    - to create a collection
- db.example.insertOne({name: 'Khadar})
    - to insert JSON into a collection, will also create a collection if not already created
    - .insertMany([]) to insert multiple 
- db.example.find() 
    - to see all content in example collection
    - .pretty() for pretty version
- show collection
    - to see all collections