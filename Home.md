![ShakespearesStratford,WarwickCastle,OxfordtheCotswoldsTour](https://github.com/user-attachments/assets/077b06a7-355d-4ea3-937e-e8b5093c801d)

***
***

# Prerequisite:

* [backend_system](https://github.com/muhamed-hassan/system_integration_poc/tree/master/backend_system) with fresh-data-state during each button-trigger to avoid undesirable data mutation AKA reset the fucken data state after each run from the web-frontend UI.

Reset the fucken data state means **SHUTDOWN** the app, then **START** it.

***

This [**`file`**](https://github.com/muhamed-hassan/js-web-client/blob/master/integration/HttpClient.js) can be embedded into any web-frontend-app to handle crud operations with the backend.

Check this [**`example`**](https://github.com/muhamed-hassan/js-web-client/blob/master/integration/clients/EmployeeResourceClient.js) as a usage in one client during integration with the backend. In reality, you shall have N clients.

***
***

## Output of tests:

![](https://github.com/muhamed-hassan/js-web-client/blob/master/kb/Output%20of%20tests.png)
