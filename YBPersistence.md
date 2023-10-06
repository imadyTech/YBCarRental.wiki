# YBPersistence 

YBPersistence is the low-level data storage mechanism as a local file database.

This project consisted of several abstrct base classes: 

**YB_DataBasis**- the very base of all data type classes if local persistence is needed. The YB_ViewBasis or application level data models such as user, car, order, are derived to this base and thereby obtained the ability of serialize/deserialize. Unlike other serialization tools e.g. json, you need define the serialize code for each data model. Such a mechnism is because I am not familia with C++'s scheme of reflection (similar to the C#), if any. You may help to improve this.

**YB_PersistorBasis**- The persistor dealing with local file data storage. The serialized string of any data model, will be save/read/updated to a designated local file. C++ template (generic) is used, so it's a connector of data objects and serialized string.

**YB_Repository** - dealing with file read/write.