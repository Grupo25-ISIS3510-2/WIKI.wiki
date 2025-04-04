# Eventual Connectivity Strategies

| **Id connectivity scenario** |  |
|-----------------------------|---|
| **Event description**       | |
| **System response**         |  |
| **Possible Antipatterns**   ||
| **Caching + Retrieving strategy** |  |
| **Storage Type**            |  |
| **Stored data type**        | |

| **Id connectivity scenario**     | 2 |
|----------------------------------|---|
| **Event description**            | The user is filling out the form to post a product for sale and clicks submit, but no response is received from the server due to lost connection. |
| **System response**              | Queue the data submission until connectivity is restored and inform the user that the product will be published once the connection is reestablished. |
| **Possible Antipatterns**        | 3, 5, 7 |
| **Caching + Retrieving strategy**| Cache, falling back to network |
| **Storage Type**                 | 2.c |
| **Stored data type**             | Key-value `<string, string>` |


---
