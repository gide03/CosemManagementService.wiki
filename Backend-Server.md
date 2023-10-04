# UI STATE
UI state refer to workspace condition from user workspace. The UI state in backend refer to class WorkItem, refer to script `./backend/lib/WorkItem.py`. The instance of WorkItem represent an object of COSEM. The data is in JSON file, and it is ready to be rendered by the frontend. The state is not parsed into a pieces of information, it makes a single object have very long string data in `JSON format`. But, inside mongodb, average of a document size is about `4.13kB` which is accaptable. Right (?)

With storing UI state of frontend directly (frontend application just jsonify the workitem value), it make easier for frontend to just re-render the state after get a specified data from database.

# 1. Database Management
> Using mongoDB as database server. Require pymongo package for python

## 1.1 Terms
In mongodb there is term of Database and Collection. We can think with analogy, like a book rack. A book rack will store the book which is contain pages. If relate it, we can say that the database will keeps collections that store documents.

I designed the database as follows:
- Database is the firmware project. Example: `Dev#1`, `Dev#2`, `Dev#3`, and so on.  
- Collection is the version of cosem list. Example: `1.0`, `1.1`, `1.2`, and so on.
- Document is the UI state. It is the COSEM object.

To support new firmware framework I create the collections in a database as following:
- `ui_state wrapper`. The container of all COSEM object of firmware version.
- `enumsection`. This collection stores all the source of enumerations. If there is update from new COSEM list and the the object name is already registered, we do not need to create new enum section.  The data will updated by importing json file. [Note]
- `counter`. Every COSEM object has it reference id, it is incremental based on COSEM class id and version. Example `e_ic1_v0_0`, `e_ic1_v0_1`, `e_ic1_v0_2`, ...  [Note]
- `changelogs`. This collection keeps all user activity related to database changes. It is `created automatically` by backend service, when creating a new project. It will create a default document about `version_list` and `is_published`. When user get information about version list of a project it's data will be returned.

***Note*** The document is shared to other document. Sometime we don't want to change COSEM attribute when update the version, such as reference id and 
the counter that is need to incremental.

Read further about <a href='## 3. Collections'>Collections</a>

## 2. Database

## 3. Collections
### 3.1. enumsection
This collection keeps the pair of modifier and the source of the enumeration. The source devided by 3: "NLR", "NLR2", "LR". The source is actually where the data is stored inside microcontroller. In my case "NLR" is related to device application, "NLR2" is signal processing data, "LR" is low layer application.

### 3.2. counter
This collection keeps the reference id, which is incremental for the same COSEM class id and version. When backend receive new registration object that has the same name, reference id will reused. There also a `counter` document that store last state of the counter, it will increment if backend ask to store new object that doesn't exist.

> modifier is just like an enumerator that represented in string instead of numerical data
