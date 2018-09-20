The datanode features an advance web-service that facilitates a number of functions using http(s)

## Features

The service is specifically developed to perform REGEX evaluation for strongly defined endpoints. The default endpoint is to serve a page - Alternatively, you can evolve the platform through the creation of "Controllers" that provide new or enhanced functionality

### Controllers

Controllers are split into 2 groups - System wide and site specific

System Controllers are located in the `modules/http/controllers` directory - Alternatively, under the www directory (and then site), a separate 'controllers' folder may be specified for site specific code

Controllers feature the ability to specify endpoints that respond to http path directives (using standard regex format)

The REGEX expression MUST be matched for the function to execute otherwise a page 404 (page does not exist) is returned

### Endpoint Definition

An endpoint is explicitly defined using the following structure

@endpoint(PRIORITY, HIDDEN, TRACK, AUTH, METHOD, REGEX, DESCRIPTION)

Priority = 0,99 (the lower the earlier the regex expression is evaluated)
Hidden = Hides the function from the `/api/info/search/all` facility
Track = Defines whether the session-id is relevant (ie security etc) or not
Auth = For future use (defines the required authorisation for a function)
Method = get, post, put, delete (http methods defined in config/config_http.py)
RegEx = The regular expression to be evaluated
Description = An optional description presented by the API

#### Example 1 (Simple)

`@endpoint(99, True, True, None, "get", "(?P<pagename>/[^ ]*)", "Fetch page by name")`

`def page(self, postData=None, appVars=None, pagename=None):`

Enables a low priority (99) endpoint that matches any path - the path is directed to the variable "pagename" which is then propagated to the calling function. Effectively this is the wildcard case

#### Example 2 (Advanced)

`@endpoint(1, True, True, None, "get", "^/api/datanode/(?P<chainid>[0-9a-f][^-&*/\%]*)/transactions/(?P<mode>(hash|id))/(?P<arg>[0-9a-f][^-&*/\%]*)", "Get transactions for block in chain")`

`def transactionsForChainInBlock(self, postData=None, appVars=None, chainid=None, mode="hash", arg=None):`

The path must begin "/api/datanode" followed by a chain-id (alphanumeric 0-9a-f) (chainid variable) then the word "transactions" followed by either "hash" or "id" (the "mode" variable) and then an argument "arg" again alphanumeric ("arg" variable)

### Output

A functionresponse variable is returned with the result of the method

`return FunctionResponse(HTTP_OK, TYPE_JSON, transactions_)`

Return codes can be numeric or as defined in the config/config_http.py file 

## In-line Python

The web-service allows for python code to be explicity accessible whilst in the process of being rendered - The module "PARSER" (found in the modules/http/modules directory) performs a number of functions for the following tag definitions

`<py></py>`

Execute python code block

`<pyif condition="*"><pyelse></pyif>`

Execute boolean expression and direct output depending upon result

`<pyinclude>filename</pyinclude>`

Include file held in the site/views folder

### Advanced

Modifying any controller (found under /modules/http/controllers) enables additional functionality to be available during the in-line rendering of a page