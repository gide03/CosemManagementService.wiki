# 1. UI STATE
UI state refer to workspace condition from user workspace. The UI state in backend refer to class WorkItem in `./backend/lib/WorkItem.py`. The WorkItem instance represents an object of COSEM, it has class id, logical name, and attribute and method structures. In database, the WorkItem is stored in JSON string, and the frontend (client side) will render that json string into GUI as HTML. It makes us easily to develop the frontend rather split the informations from the backend because we need to merge the information again. In this case, we sacrificed backend storage. 

> The basic principle: user will saw rendered JSON as GUI in their screen. What we design is: how to save their screen to our database. So then in backend will render the UI STATE to a database used for the meter.

## 1.1. WorkItem
``` .json
{
   "title": self.title,
   "classId": self.classId,
   "objectName": self.objectName,
   "logicalName": self.logicalName,
   "templates": self.templates,
   "selectedVersion": self.selectedVersion,
   "captureObject": self.captureObject,
   "accessRight": self.accessRight,
   "attribute": temp_attribute,
   "method": temp_method,
   "comment": self.comment
}
```

# 2. Database Management
> Because we using mongoDB as database server. We require pymongo package for python

The UI state is stored in mongodb database. So far a single UI state takes about 4.13kB in average, which is aceptable, Right (?). In the system, each project is represent as the database, and the collection will defined as the version of contents

## 2.1 Terms
In mongodb there is term of Database and Collection. Mongodb has book rack analogy. A book rack will store books which is contain pages, it is the same with, mongodb is databases (book rack) that keep bunch of collections (books) which store documents (pages).

I designed the database as follows:
- Database is the firmware project. Example: `Dev#1`, `Dev#2`, `Dev#3`, and so on.  
- Collection is the version of cosem list. Example: `1.0`, `1.1`, `1.2`, and so on.
- Document is the UI state, render able data represents COSEM object.

Refer to firmware framework, I design the collections each database project as following:
- `ui_state wrapper`. The container of all COSEM object of firmware version.
- `enumsection`. This collection stores all the source of enumerations. If there is update from new COSEM list and the the object name is already registered, we do not need to create new enum section.  The data will updated by importing json file. [Note]
- `counter`. Every COSEM object has it reference id, it is incremental based on COSEM class id and version. Example `e_ic1_v0_0`, `e_ic1_v0_1`, `e_ic1_v0_2`, ...  [Note]
- `changelogs`. This collection keeps all user activity related to database changes. It is `created automatically` by backend service, when creating a new project. It will create a default document about `version_list` and `is_published`. When user get information about version list of a project it's data will be returned.

***Note*** The document is shared to other document. Sometime we don't want to change COSEM attribute when update the version, such as reference id and 
the counter that is need to incremental.

Read further about <a href='## 3. Collections'>Collections</a>

## 2.2. Collections
### 2.2.1. enumsection
This collection keeps the pair of modifier and the source of the enumeration. The source devided by 3: `NLR`, `NLR2`, `LR`. This data will inform firmware developers where the data is stored. `NLR` is realted to application, `LR` is metrology, `NLR2` is power quality.

### 2.2.2. counter
This collection keeps the `reference id`, which is incremental for the same COSEM class id and version. This information is static in developers point of view. When backend receive new registration object that has the same name, reference id will reused. There also a `counter` document that store last state of the counter, it will increment if backend need to store new object.

