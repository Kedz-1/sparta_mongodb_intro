# MongoDB Tasks

## Validation

1. Create a new collection called "students" and Find out how to implement Validation on the documents we want to create.


`db.createCollection('students')` - creates a student collection with no validation

db.createCollection("students", {
   validator: {
      $jsonSchema: {
         bsonType: "object",
         title: "Student Object Validation",
         required: ["name", "degree", "year"],
         properties: {
            name: {
               bsonType: "string",
               description: "'name' must be a string and is required"
            },
            year: {
               bsonType: "int",
               minimum: 1,
               maximum: 10,
               description: "'year' must be an integer in [ 1, 10 ] and is required"
            },
         }
      }
   }
} )

2. Showcase an invalid entry after setting up Validation and then a valid entry.
    - What output do you get each time?



`db.students.insertOne({name: 'Khadar', degree: 'Software Engineering', year: '3'})`

>>> Uncaught:
MongoServerError: Document failed validation
Additional information: {
  failingDocumentId: ObjectId('6a1da61b4faf7d07e89df8ac'),
  details: {
    operatorName: '$jsonSchema',
    title: 'Student Object Validation',
    schemaRulesNotSatisfied: [
      {
        operatorName: 'properties',
        propertiesNotSatisfied: [
          {
            propertyName: 'year',
            description: "'year' must be an integer in [ 1, 10 ] and is required",
            details: [
              {
                operatorName: 'bsonType',
                specifiedAs: { bsonType: 'int' },
                reason: 'type did not match',
                consideredValue: '3',
                consideredType: 'string'
              }
            ]
          }
        ]
      }
    ]
  }
}
test> 


`db.students.insertOne({name: 'Khadar', degree: 'Software Engineering', year: 3})`

>>>{acknowledged: true, insertedId: ObjectId('6a1da64d4faf7d07e89df8ad')}



## Searching for Documents


1. Find out how to search a collection for documents

`db.documents.find()`

2. Create a collection to store data on your favourite films with appropriate validation rules

db.createCollection("films", {
   validator: {
      $jsonSchema: {
         bsonType: "object",
         title: "Film Object Validation",
         required: ["title", "genre", "main_character", "release_year"],
         properties: {
            title: {
               bsonType: "string",
               description: "'title' must be a string and is required"
            },
            genre: {
               bsonType: "array",
               description: "'genre' must be a list and is required"
            },
            main_character: {
               bsonType: "string",
               description: "'main_character' must be a string and is required"
            },
            release_year: {
               bsonType: "int",
               minimum: 1800,
               maximum: 3000,
               description: "'year' must be an integer in [1800, 3000 ] and is required"
            },
         }
      }
   }
} )


3. Insert at least 5 documents into the collection. Practise using insertOne and insertMany

`db.films.insertMany([{title: 'Scream', genre: ['horror', 'mystery', 'thriller'], main_character: 'Sydney Sweeney', release_year: 1997}, {title: 'World War Z', genre: ['horror', 'action', 'thriller'], main_character: 'Gerry Lane', release_year: 2013}, {title: 'Shrek', genre: ['action', 'fantasy', 'comedy'], main_character: 'Shrek', release_year: 2001}])`

`db.films.insertOne({title: 'Iron Man 1', genre: ['Action', 'Superhero', 'Drama'], main_character: 'Tony Stark', release_year: 2008})`

`db.films.insertOne({title: 'Aladdin', genre: ['Animation', 'Comedy', 'Mystery'], main_character: 'Aladdin', release_year: 1993})`

Bonus: What about insert on it's own?

1. Find out how to update an existing document.

`db.films.updateOne({title: 'Aladdin' },{$set: {genre.2: 'Action'}});`


2. Update multiple documents at once?

`db.films.updateMany({ release_year: { $lt: 2000 } },{$set: { 'release_year': 1999}})`

3. Find out how to delete a document

`db.films.deleteOne({title: 'Aladdin'})`



## Research Embedding vs Referencing in MongoDB

1.  What is embedding in MongoDB? Why use it or implement it? Find an image to showcase embedding if possible

2. What is referencing in MongoDB? Why use or implement it? Find an image to showcase referencing in MongoDB