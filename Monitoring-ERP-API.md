## Monitoring

We want to guarantee stable software and a fast error notification if some ERP service or functionality is suddenly not available for our customers:

+ We develop some basic tests for the ERP API:
  + _Create a new ERP Item with default values_
  + _Search ERP items by the number, description, or similar properties_
  + _Update an existing ERP item_
  + _Other tests depending on the ERP System and complexity_
+ These tests are **executed daily** at 6 am on the test environment
  + This ensures that the responsible people are notified a maximum of 24 hours later about a broken ERP API service
  + Important information: These tests are creating a lot of new items in the database


## Access

## Emails



## Configuration

### During the project

### After Go-Live