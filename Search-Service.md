# Overview


# Search API

Amundsen Search currently exposes one API to search tables

* **URL**

  /api/search/v0

* **Method**

  GET
* *URL Params*

  **Required:**

  `query_term=[string]` - The user input search text

  `page_index=[integer]` - Pagination index (starts at 0)

  **Optional:**
  
  `field` - TODO

* **Response:**

  * **status_code**

  * **total_results**: Integer - Count of total search results

  * **results**: List(Table Results)

    * **Table Result**
    * name: String
    * key: String
    * description: String - description can be empty, if no description is present in DB
    * database: String
    * schema_name: String
    * column_names: List(String)    
    * tags: List(String) - tags can be empty list
    * last_updated: Integer - last etl timestamp as epoch

In the future we plan to expand this to support multiple resource types. A separate API for each resource type will be exposed using the pattern **/search/[resource]**.