Spacetime communicates with the Store through a RESTful API. This page describes the protocols for each service.

P.S.: For sanity, use this webpage to generate tables [http://www.tablesgenerator.com/markdown_tables](http://www.tablesgenerator.com/markdown_tables#)

## Registration (PUT /updated)

Registrations takes a single argument: _sim_typemap_, which is a dictionary with the following arguments:

### sim_typemap arguments

| Argument         | Example               | Required | Description                                                             |
|------------------|-----------------------|----------|-------------------------------------------------------------------------|
| getting        | ['Car', 'Pedestrian'] | No       | List of pcc types (as string) that the simulation is a getter for       |
| gettingsetting | ['Car', 'Pedestrian'] | No       | List of pcc types (as string) that the simulation is a gettersetter for |
| deleting       | ['Car', 'Pedestrian'] | No       | List of pcc types (as string) that the simulation is a deleter for      |
| setting        | ['Car', 'Pedestrian'] | No       | List of pcc types (as string) that the simulation is a setter for       |
| tracking       | ['Car', 'Pedestrian'] | No       | List of pcc types (as string) that the simulation is a tracker for      |

**Example (Nodesim):** 
`
{'sim_typemap': 
{'deleting': ['RouteRequest', 'Route'], 'gettingsetting': ['RouteRequest', 'Route'], 'tracking': ['Waypoint', BusinessNode', 'ResidentialNode', 'Route'], 'producing': ['RouteRequest']} }
`

## Push (POST /updated)

Push takes a single dictionary called _update_dict_ that has 3 arguments: _new_, _mod_, and _deleted_. _new_ is a dictionary of object ids to encoded JSON object. _mod_ is a dictionary of object ids to encoded JSON updates (dimension string as keys). _deleted_ is a list of object ids that were deleted.

### update_dict arguments

| Argument                                                                                       | Example                                          | Required | Description                                                                  |
|------------------------------------------------------------------------------------------------|--------------------------------------------------|----------|------------------------------------------------------------------------------|
| type : { 'new' : { obj_id : objjson }, 'mod' : { obj_id : updatejson }, 'deleted' : [ ids ]  } | 'Car' : { 'new' : {}, 'mod' : {}, 'deleted' : [] } | Yes      | Lists all objects that were created, modified, and deleted by this simulation on the current tick. |

**type:** Type of a pcc object as a string.

**obj_id:** Primary key of a tracked spacetime pcc object.

**objjson:** Encoded object as JSON: key-value pair of dimension and values.

**updatejson:** Encoded object updates as JSON. Example: 'mod' : { '1' : { 'Name' : 'YellowCar' } }

**ids:** List of primary keys of tracked spacetime pcc objects. Example: 'deleted' : [ '1', '2']


## Pull (GET /updated)

Pull takes a dictionary with one argument: _get_types_. In turn, _get_types_ has two arguments:

| Argument      | Example               | Required | Description                                                      |
|---------------|-----------------------|----------|------------------------------------------------------------------|
| types_tracked | ['Car', 'Pedestrian'] | Yes      | Types the simulation is a tracker for (i.e. new and deleted)     |
| types_updated | ['Car', 'Pedestrian'] | Yes      | Types the simulation is a getter/gettersetter for (i.e. updates) |


**Example:** { 'get_types' : { 'types_tracked' : ['Car'], 'types_updated' : ['Pedestrian'] } } }