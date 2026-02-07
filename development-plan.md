# Development Plan
Ordered list of steps to follow for developing the application
1. ### Infrastructure Setup
    - Setup for simple Hello World message
    - Create MongoDB instance and Lookup Data table
        - { "test": { "message": "Hello World" }} entry
    - Create Goals lambda that retrieves test message
    - Setup API Gateway
    - Protect with Cognito Auth
    - Create React Native app to display test message
        - Sideload to phone
1. ### Develop Goals Page
    - Add Lookup data needs to table
    - Setup and connect to Goals table
    - Modify Goals lambda to facilitate page needs
    - Create Goals page to add, and view goals
1. ### Develop Notes Page
    - Add necessary data in Lookup table
    - Create Notes table and connect
    - Create Notes lambda for page needs
    - Create Notes page to add and view notes
1. ### Develop Reference Guidelines Page
    - Add necessary data in Lookup table
    - Create Reference Guidelines table
    - Create Reference Guidelines lambda for page data needs
    - Setup connection to NOAA weather data API
    - Create Reference Guideline page
1. ### Develop Trip Plan Page
    - Add necessary data in Lookup table
    - Create Catches table and connect
    - Create Setup/Combo table and connect
    - Setup Catch Photo S3 bucket for associating photos to Catches in table
    - Create Trip Plan lambda for all Trip Plan Page needs
    - Create Trip Plan Page in React app
1. ### Finalize
    - Test the app as an entire unit
    - Wipe unneeded data from all stores
    - Start adding guidelines/goals or any other data that is currently unfinished