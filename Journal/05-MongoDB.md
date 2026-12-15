# MongoDB – Installation and Introduction

## 1. Introduction

MongoDB is an open-source NoSQL database management system. It stores data in flexible, JSON-like documents instead of traditional rows and columns.

MongoDB uses BSON (Binary JSON) format to store documents.

## 2. Features of MongoDB

- **Document-Oriented:** Stores data in documents.
- **Flexible Schema:** Documents can have different structures.
- **Scalability:** Supports horizontal scaling.
- **High Performance:** Provides efficient data storage and retrieval.
- **CRUD Operations:** Supports Create, Read, Update and Delete operations.

## 3. Installation of MongoDB

### Step 1: Visit the MongoDB Website

Open:

https://www.mongodb.com/try/download/community

### Step 2: Download MongoDB Community Server

- Select Windows as the operating system.
- Select MSI as the package.
- Download the installer.

### Step 3: Install MongoDB

1. Run the downloaded installer.
2. Accept the license agreement.
3. Select Complete installation.
4. Configure MongoDB as a Windows Service.
5. Complete the installation.

### Step 4: Install MongoDB Compass

MongoDB Compass is a graphical user interface used to view and manage databases.

Download from:

https://www.mongodb.com/products/tools/compass

Install and open MongoDB Compass.

### Step 5: Connect to MongoDB

Use the following connection string in MongoDB Compass:

```text
mongodb://localhost:27017
```

Click Connect to access the local MongoDB server.

## 4. Basic MongoDB Commands

### Display Databases

```javascript
show dbs
```

Displays the available databases.

### Create or Switch Database

```javascript
use college
```

Creates or switches to the college database.

### Insert a Document

```javascript
db.students.insertOne({
    name: "John",
    age: 20
})
```

Inserts a student document into the collection.

### Display Documents

```javascript
db.students.find()
```

Displays all documents in the students collection.

### Update a Document

```javascript
db.students.updateOne(
    {name: "John"},
    {$set: {age: 21}}
)
```

Updates John's age to 21.

### Delete a Document

```javascript
db.students.deleteOne({name: "John"})
```

Deletes John's document.

## 5. Important MongoDB Concepts

### Database
A database stores collections of related data.

### Collection
A collection stores multiple documents.

### Document
A document is a record containing data in key-value pairs.

### BSON
BSON stands for Binary JSON. It is the format MongoDB uses to store documents.

## 6. Applications of MongoDB

- Web application development.
- E-commerce applications.
- Content management systems.
- Real-time applications.
- Big data applications.

## 7. Result

Successfully installed MongoDB Community Server, connected to the local database using MongoDB Compass and learned basic MongoDB commands.
