# TDD-PingPong Database Architecture
Currently, our project utilizes Hibernate (in-memory database). In development the db is initialized with example data each time at the startup by executing a service `DataImporter.java`. Example data resides in the [src/main/resources/exampledata/dummychallenges.json](https://github.com/tdd-pingis/tdd-pingpong/blob/master/src/main/resources/exampledata/dummychallenges.json)-file. See our latest database schema: 


![](https://github.com/tdd-pingis/tdd-pingpong/blob/master/docs/database_schema.png)

## Terminology / main entities__:
### 1. Blueprint/Base-types 
### __Task__
#### Description:
`Task` is the most basic entity of the TDD-pingpong. It describes a single assignment that the user is supposed to implement at one time. In the beginner levels each task is constrained to represent a single method. For example `Test 
    
#### Attributes:
`String name`

`String desc` - description of assignment

`ImplementationType type` - determines if the given assignment is of type `IMPLEMENTATION` (implement given tests) or `TEST` (create tests for a given assignment)

`String codeStub` - template-code for the assignment

`int level` - difficulty level of the assignment

`float rating` - rating of the assignment based on user reviews

---

#### Relation to other Objects:
`Challenge challenge`

`User author` - describes the original author of the assignment (model solutions are all authored by "admin")

`List<TaskInstance> instances` - list of all instances/solutions that users have submitted to this assignment 

### __Challenge__
#### Description
Challenge represents a given sequence of tasks. This sequence forms a coherent set of tasks/assignments that can build upon one another and hence lead to better the engagement by the users. Challenges also help users to see their own progress and incentivices them to complete a given sequence. Tasks inside a given challenge are designed to be implemented in ascending difficulty order. There are two different types of challenges defined by enum `ChallengeType`: MIXED (tasks are not related to one another) and PROJECT (tasks build upon one another in order to form a totality)

Random mumbling:
*For example Challenges could represent a given skill: __ Recursion Mastery Challenge__, __Halting Problem Challenge__, __String-Handling mastery Challenge__, __Multible variable handling Challenge__, Exception-Handling Challenge etc

#### 2. Actual instances
__ChallengeInstance__: Instance of Challenge
__TaskInstance__: 
