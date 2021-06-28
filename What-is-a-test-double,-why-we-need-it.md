### *`Test double is like a stunt double, it stands in the actual place of a real object`*

## Defining the need for a double in unit testing
* We face many scenarios where our program is dependent on an external service.
* The service can be a Twitter service or a Facebook service or any other service.
* We want to check scenarios like the conditions where the service is down.
* Now we can't ask Twitter or Facebook to turn off their service and also our program scope is just client-side and not the server part. It's not our concern how the backend works.

## Solution 
* Using the test doubles we can solve this problem of mimicking the service and adding various conditions on how the service is being run.

## Types of test doubles
* Mocks
* Fakes
* Stubs