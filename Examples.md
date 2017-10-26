In this file you will found some examples to create your own endpoints.

Endpoint written as little as possible:

**YAML:**

    GET /ping:
        response:
            status: 200

    endpoint1:
        method: GET
        path: /ping
        response:
            status: 200

**JSON:**

    {
        "GET /ping" : {
            "response" : {
                "status" : 200
            }
        }
    }

    {
        "endpoint1" : {
            "method" : "GET"
            "path" : "/ping"
            "response" : {
                "status" : 200
            }
        }
    }
