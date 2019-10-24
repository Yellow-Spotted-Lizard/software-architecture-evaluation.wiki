# Introduction and Evaluation Process (Group)

## Evaluation Process

### Preparation:

- A2: Evaluation team (5 minutes)

    + Oleg
    + Siyu(Chris)
    + Stone
    + Pelvin

- A3: First meeting (10 minutes)
  
    On the first meeting, we figure out the detailed steps and checklist of our evaluation process

### Evaluation

- B2-3: Drivers and architecture presentation (10 mins)
  + present business drivers
  + present architecture 

- C1: Identifying Architectural Decisions (15 mins)

- C2: Generating Utility tree with Scenarios (30 mins)

- C4: Analyzing scenarios (1 hour).
  We are going to evaluate the following aspects:
  + sufficiency of architecture
  + risks
  + sensitivity
  + trade-off

### Follow Up
- Present findings as assessment 2 report (? Hours)

## Utility Trees

### Knowledge Assistant (Stone)

#### Tree

- Maintainability

  + Modularity

    - Decomposition & Decoupling
      - decomposition between UI and service
      - decoupling between AI extractors and knowledge base
    
    - Abstraction
      - abstraction of knowledge representation from physical storage

  + Modifiability

    - modification of AI extraction algorithms does not affect other system parts
    - adding a new scheme of knowledge representation can co-exists with existing ones 

- Scalability

  + Scale the database for larger amount of data with adding more storage nodes only
  + Scale the service for number of requests with adding more service nodes only

- Performance

  + Resource Utilization
    - minimize the resource required by system when performing its function normally

#### Scenarios

| # | Scenario |
| - | -------- |
| 1 | user searches by keywords |
| 2 | user explores the knowledge base |
| 3 | user modifies the records in knowledge base |
| 4 | user select different visualization method |
| 5 | developer modify or add new AI extraction |
| 6 | developer modify or add new knowledge representation scheme |
| 7 | developer modify or add new knowledge visualization algorithm |
| 8 | handle more data as the AI extractor extracts more records |
| 9 | handle more requests when number of users increases |
| 10 | minimize the resource while keep the function |  

### Equipment integration system (Oleg) 

#### Concerns

| Concern | Point of view | QA |
| ------- | ------------- | -- |
| The created by me program sounds cause different influence on settings of different target devices | Designer | Functional completeness |
| The created by me program is accessible to the musician that hasn’t got permission on it | Designer | Confidentiality |
| I can’t load the created by me project vie wireless network from my mobile device | Musician | Availability |
| The loaded project has a different sound set compare the latest saving | Musician | Integrity |
| Uploading the project into stage equipment set takes more than 30 seconds | Engineer | Time behaviour |
| While recording session, setting the real-time parameters takes more than 20 millisecond | Producer | Time behaviour |

#### Tree

- Functional suitability  

  + Functional completeness  
  
    - Uploading the parameter set to the device

- Security   

  + Confidentiality  

    - Authorized opening the program  
    - Authorized opening the project  

  + Integrity  

    - Immutable uploading the project to equipment  
    - Immutable uploading the program to equipment  

- Reliability  

  + Availability  

    - Getting access to the program  
    - Getting access to the project  

- Performance efficiency  

  + Time behaviour  

    - On-time uploading the set programs to the equipment  
    - Setting parameters while recording  
    - Changing parameters while live a performance  

#### Scenarios

| # | Scenario |
| - | -------- |
| 1 | Uploading the parameter set to the device |
| 2 | Authorized opening the program |
| 3 | Authorized opening the project |
| 4 | Immutable uploading the project to equipment |
| 5 | Immutable uploading the program to equipment |
| 6 | Getting access to the program |
| 7 | Getting access to the project |
| 8 | On-time uploading the set programs to the equipment |
| 9 | Setting parameters while recording |
| 10 | Changing parameters while live a performance |

### Mobile security system (Chris)  

#### Utility Tree

- Security  

  + Confidentiality  

    - Applications can only be accessed by authorized persons  

- Maintainability  

  + Modifiability  

    - The default SIM card information can be changed at any time  

- Performance  

  + Time behaviour  

    - After receiving the alert ringing command, execute it within 1 second  
    - After receiving the data cleaning command, execute it within 1 minute  

- Accuracy  

  + Locate the longitude and latitude of the device every 10 minutes, and constantly update the real-time location  

#### Scenarios

| # | Scenario |
| - | -------- |
| 1 | Authorized access to the system |
| 2 | Setting security phone number and password |
| 3 | Setting system default SIM card number |
| 4 | Changing the system default SIM card information |
| 5 | Receiving and identifying command SMS |
| 6 | On-time executing alarm ringing command |
| 7 | Executing location tracking command |
| 8 | On-time executing data cleaning command |
| 9 | Automatic detection of SIM card status |
| 10 | On-time updating the real-time position |

### Face Recognition System (Pelvin) 

#### Concerns

| Concern | Point of view | QA |
| ------- | ------------- | -- |
| The photos captured will be accurate and process the attendance without failure with accurate results | Faculty | Functional completeness |
| I can’t retrieve the spread sheet from the database  | Student | Availability |
| I can’t load the created by me project vie wireless network from my mobile device | Student | Integrity |

#### Tree

- Functional suitability  

  + Functional completeness  
  
    - Active and accurate camera 

- Security   

  + Confidentiality  

    - Authorized accessing the program 
    - Authorized accessing for each individual student  

  + Integrity  

    - The data must not be misplaced. 
    - Uploading the data to the system without errors

- Reliability  

  + Availability  

    - The accurate attendance in order to proceed with the marking scheme 
    - Rendered excel sheet with precise data 

- Performance efficiency  

  + Time behavior  

    - Matching the image with the database on time  
    - The attendance marking must be produced on time after every sign in and sign out  
    - Marked excel sheet must be displayed after the class is dispersed 

#### Scenarios

| # | Scenario |
| - | -------- |
| 1 | Active and accurate camera |
| 2 | Authorized accessing the program |
| 3 | Authorized accessing for each individual student |
| 4 | The data must not be misplaced |
| 5 | Uploading the data to the system without errors |
| 6 | The accurate attendance in order to proceed with the marking scheme |
| 7 | Rendered excel sheet with precise data |
| 8 | Matching the image with the database on time |
| 9 | The attendance marking must be produced on time after every sign in and sign out |
| 10 | Marked excel sheet must be displayed after the class is dispersed |



# Group member 1 (Total 10 scenarios)

## Architecture 1
### Scenario 1
### Scenario 2
### Recommendations (Optional)

## Architecture 2
### Scenario 1
### Scenario 2


# Group member 2
## Architecture 1
### Scenario 1
### Scenario 2

## Architecture 2
### Scenario 1
### Scenario 2


# Group member 3

## Architecture 1

### Scenario 1

### Scenario 2

## Architecture 2
### Scenario 1
### Scenario 2


# Group member 4

## Architecture 1
### Scenario 1
### Scenario 2

## Architecture 2
### Scenario 1
### Scenario 2


# Group member 4 (Stone Fang)

## Architecture 1: Mobile security system (Chris) 

### Scenario 6

- Scenario: On-time executing alarm ringing command
- Attribute: Performance - Time behaviour
- Stimulus: receiving an alarm ringing command
- Response: execution of alarm ringing command within 1 second after receiving it.

Architectural decisions:

Architectural decision | Sensitivity | Trade-off | Risk | Non-risk
-----------------------|-------------|-----------|-----|----------
SMS receive server | the processing delay will increase as the number of users grows. | | Temporarily unavailable of SMS server| 
Security number database |


### Scenario 7

- Scenario: locating device
- Attribute: Accuracy
- Stimulus: End user wish to locate the device
- Response: return the longitude and latitude of the device with error less than five meters.

Architectural decisions:

Architectural decision | Sensitivity | Trade-off | Risk | Non-risk
-----------------------|-------------|-----------|-----|----------
GPS service | | | GPS signal weak or lost |

### Scenario 8

- Scenario: On-time executing data cleaning command
- Attribute: Performance - Time behavior
- Stimulus: user's request of cleaning data
- Response: wipe all user data and factory reset within 1 minutes 

Architectural decisions:

Architectural decision | Sensitivity | Trade-off | Risk | Non-risk
-----------------------|-------------|-----------|-----|----------

### Scenario 9

Scenario: Automatic detection of SIM card status |
- Scenario: Executing location tracking command
- Attribute: 
- Stimulus: 
- Response: 

Architectural decisions:

Architectural decision | Sensitivity | Trade-off | Risk | Non-risk
-----------------------|-------------|-----------|-----|----------

### Scenario 10

Scenario: On-time updating the real-time position |
- Scenario: Executing location tracking command
- Attribute: 
- Stimulus: 
- Response: 

Architectural decisions:

Architectural decision | Sensitivity | Trade-off | Risk | Non-risk
-----------------------|-------------|-----------|-----|----------


## Architecture 2: Face Recognition System (Pelvin)


### Scenario 6:

- scenario: The accurate attendance in order to proceed with the marking scheme
- Attribute: 
- Stimulus: 
- Response: 

Architectural decisions:

Architectural decision | Sensitivity | Trade-off | Risk | Non-risk
-----------------------|-------------|-----------|-----|----------

### Scenario 7:

- scenario: Rendered excel sheet with precise data
- Attribute: 
- Stimulus: 
- Response: 

Architectural decisions:

Architectural decision | Sensitivity | Trade-off | Risk | Non-risk
-----------------------|-------------|-----------|-----|----------

### Scenario 8:

- scenario: Matching the image with the database on time
- Attribute: 
- Stimulus: 
- Response: 

Architectural decisions:

Architectural decision | Sensitivity | Trade-off | Risk | Non-risk
-----------------------|-------------|-----------|-----|----------

### Scenario 9:

- scenario: The attendance marking must be produced on time after every sign in and sign out
- Attribute: 
- Stimulus: 
- Response: 

Architectural decisions:

Architectural decision | Sensitivity | Trade-off | Risk | Non-risk
-----------------------|-------------|-----------|-----|----------

### Scenario 10:

- scenario: Marked excel sheet must be displayed after the class is dispersed
- Attribute: 
- Stimulus: 
- Response: 

Architectural decisions:

Architectural decision | Sensitivity | Trade-off | Risk | Non-risk
-----------------------|-------------|-----------|-----|----------
