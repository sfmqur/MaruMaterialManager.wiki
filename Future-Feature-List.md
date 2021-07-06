Goal: create sap clone

# Fields

Docdata:
* doc num
* doc type
* version
* description
* mayerial
* mat status
* doc status and id no
* user
* change num
* create date
* edit date
* Dependent docs
* linked objects
* versions
* originals
* external refrences
* where referenced
* classified in
* change numbers
* image


Materialdata:
* Matstatus
* bom - boms are csv files
* Linked objects
* revisions
* where used
* classified in
* change numbers
* routing - csv file
* stock
* warehouse location
* image taken from document. 

# Features
* Transaction based backend to interact with a mysql database. Scripted in Python 3
* Wildcards with * and + 
* Django or other python web backend. 
* Can create new documents and upload files to be new documents
* saves all interactions with the database in a log file. With backups. 
* can create new materials with above properties. 
