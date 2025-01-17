# Database
For this project we are using Mongo Database, which is a no sql database ideal for Vr applications. At the current time, the database is running on the server, but is not connected (no remote access). Unlike traditional relational databases like MySQL, MongoDB is document-oriented and uses JSON-like documents to store data. This structure makes it suitable for modern applications requiring high performance, dynamic schemas, and horizontal scalability.
## Documents
MongoDB documents are analogous to tables, and use JSON format to organize their data.
![image](https://github.com/user-attachments/assets/d7baa8d0-98ef-4912-8727-5c27b8584ae4)

Each document is treated similarly to an instance of an object, and documents with different of different fields and values can all be stored within the same collection. This allows mongoDB to be extremely flexible when it comes to accepting new data, if later in the development timeline new data needs to be added, it is not necessary to redefine the schema. MongoDB also accept direct JSON input for easy development and communication.

##  Tools
* MongoDB Shell - devkit
* MongoDB Compass - GUI
* MongoDB Community Server - hosts the database

## How to use

After downloading MongoDB community Server, you must give the application a data storage location, specify the path in the Mongod.cfg configuration file default location C:\Program Files\MongoDB\Server\8.0\bin. Additionally, add the path the the bin ot the system environment path. Once the path is added run the server:
* mongod "C:\Program Files\MongoDB\Server\8.0\bin"


