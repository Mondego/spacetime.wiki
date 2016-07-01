Spacetime communicates with the Store through a RESTful API. Here are the protocols for each service. 

P.S.: For sanity, use this webpage to generate tables [http://www.tablesgenerator.com/markdown_tables](http://www.tablesgenerator.com/markdown_tables#)

## Registration (/updated)

| Argument         | Example               | Required | Description                                                             |
|------------------|-----------------------|----------|-------------------------------------------------------------------------|
| getting        | ['Car', 'Pedestrian'] | No       | List of pcc types (as string) that the simulation is a getter for       |
| gettingsetting | ['Car', 'Pedestrian'] | No       | List of pcc types (as string) that the simulation is a gettersetter for |
| deleting       | ['Car', 'Pedestrian'] | No       | List of pcc types (as string) that the simulation is a deleter for      |
| setting        | ['Car', 'Pedestrian'] | No       | List of pcc types (as string) that the simulation is a setter for       |
| tracking       | ['Car', 'Pedestrian'] | No       | List of pcc types (as string) that the simulation is a tracker for      |

## Push

## Pull