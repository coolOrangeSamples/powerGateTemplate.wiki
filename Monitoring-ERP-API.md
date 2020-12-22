## Monitoring

We want to guarantee stable software and a fast error notification if some service or functionality is suddenly not available for our customers:
+ In the powerGate Server Plugin, we as coolOrange communicate to the ERP system by its API
+ We develop some basic tests for the ERP API:
  + Create a new ERP Item with default values
  + Search ERP items by the number, description or similar properties
  + Update an existing ERP item
  + Other tests depending on the ERP System and complexity
+ These tests are **executed daily** at 6 am on the test eviornment
  + This ensures that the responsible people are notified a maximum of 24 hours later about a broken ERP API service
  + Important information: These tests are creating a lot of new items in the database


## Access

## Emails



## Configuration

### During the project

### After Go-Live