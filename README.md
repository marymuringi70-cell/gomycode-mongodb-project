MongoDB CRUD Operations - Contact List
Project Overview

This project demonstrates how to perform basic MongoDB CRUD (Create, Read, Update, Delete) operations using a database called contact and a collection called contactlist.

The project includes:

Creating a database and collection
Inserting documents
Reading and filtering data
Updating documents
Deleting documents
Displaying results after modifications
Technologies Used
MongoDB
MongoDB Shell (mongosh)
Database Setup
Step 1: Create the Database
use contact
Step 2: Create the Collection
db.createCollection("contactlist")
Insert Documents
db.contactlist.insertMany([
  {
    lastName: "Ben",
    firstName: "Moris",
    email: "ben@gmail.com",
    age: 26
  },
  {
    lastName: "Kefi",
    firstName: "Seif",
    email: "kefi@gmail.com",
    age: 15
  },
  {
    lastName: "Emilie",
    firstName: "brouge",
    email: "emilie.b@gmail.com",
    age: 40
  },
  {
    lastName: "Alex",
    firstName: "brown",
    age: 4
  },
  {
    lastName: "Denzel",
    firstName: "Washington",
    age: 3
  }
])
CRUD Operations
1. Display All Contacts
db.contactlist.find()
2. Display One Contact Using ID

Replace "YOUR_ID_HERE" with the actual ObjectId.

db.contactlist.findOne({ _id: ObjectId("YOUR_ID_HERE") })
3. Display Contacts With Age Greater Than 18
db.contactlist.find({ age: { $gt: 18 } })
4. Display Contacts With Age > 18 and Name Containing "ah"
db.contactlist.find({
  age: { $gt: 18 },
  firstName: { $regex: "ah", $options: "i" }
})
5. Update Contact Name From "Kefi Seif" to "Kefi Anis"
db.contactlist.updateOne(
  { lastName: "Kefi", firstName: "Seif" },
  { $set: { firstName: "Anis" } }
)
6. Delete Contacts With Age Less Than 5
db.contactlist.deleteMany({
  age: { $lt: 5 }
})
7. Display All Contacts After Deletion
db.contactlist.find()
Expected Learning Outcomes

By completing this checkpoint, you will learn how to:

Create MongoDB databases and collections
Insert documents into collections
Query and filter data
Update existing documents
Delete documents from collections
Use MongoDB CRUD operations effectively
Screenshots

Make sure to take screenshots of:

Database creation
Collection creation
Insert operations
Query results
Update operation
Delete operation
Final contact list

Save all screenshots in a folder named:

/screenshots

Author

Created as part of a MongoDB CRUD Operations checkpoint project.