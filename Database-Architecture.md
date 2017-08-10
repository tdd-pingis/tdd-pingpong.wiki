# TDD-PingPong Database Architecture
Currently, our project utilizes H2 (in-memory database written in Java). In development the db is initialized with example data each time at the startup by executing a service `DataImporter.java`. Example data resides in the [src/main/resources/exampledata/dummychallenges.json](https://github.com/tdd-pingis/tdd-pingpong/blob/master/src/main/resources/exampledata/dummychallenges.json)-file. See our latest database schema: 


![](https://github.com/tdd-pingis/tdd-pingpong/blob/master/docs/database_schema.png)

---

## Terminology / main entities__:

## 1. Blueprints/Base-types 
## __Task__
#### Description:
`Task` is the most basic entity of the TDD-pingpong. It describes a single assignment that the user is supposed to implement at one time. In the beginner levels each task is constrained to represent a single method. For example `Test 
    
#### Attributes:
`long id`

`String name`

`String desc` - description of assignment

`ImplementationType type` - determines if the given assignment is of type `IMPLEMENTATION` (implement given tests) or `TEST` (create tests for a given assignment)

`String codeStub` - template-code for the assignment

`int level` - difficulty level of the assignment

`float rating` - rating of the assignment based on user reviews

#### Relation to other Objects:
`Challenge challenge`

`User author` - describes the original author of the assignment (model solutions are all authored by "admin")

`List<TaskInstance> instances` - list of all instances/solutions that users have submitted to this assignment 

---

## __Challenge__
#### Description
Challenge represents a given sequence of tasks. This sequence forms a coherent set of tasks/assignments that can build upon one another. Challenges help users to see their own progress and incentivices them to complete a given sequence. Tasks inside a given challenge are designed to be implemented in ascending difficulty order. 

#### Attributes:
`long id` 

`String name` 

`String description` - high-level description of the challenge

`int level` - determines the difficulty-level which the user needs to reach begore this challenge becomes available to begin. Is usually determined by the difficulty level of the first Task

`float rating` - rating of the challenge based on user reviews

`ChallengeType type` - There are two different types of challenges defined by enum `ChallengeType`: MIXED (tasks are not related to one another) and PROJECT (tasks are related to one another and build upon one another in order to form a totality)

#### Relation to other Objects:
`List<Task> tasks` - sequence of task (order is determined by taskId)

`List<ChallengeInstances> instances` - instances of challenges, involves information about Challenge

`User author`- describes the original author of the Challenge (model solutions are all authored by "admin")

Random mumbling:
* Challenges could represent a given skill: __ Recursion Mastery Challenge__, __Halting Problem Challenge__, __String-Handling mastery Challenge__, __Multible variable handling Challenge__, __Exception-Handling Challenge__, CHECKmySTYLE Challenge__ etc

---

## 2. Actual instances
## __ChallengeInstance__: 
#### Description: 
Instance of a given Challenge, will be deprecated

## __TaskInstance__: 
#### Description: 
Instance of a given Task, includes code that the user has written to the editor. TaskInstance is saved to the database when the solution is submitted by the user. 

`long id` 

`String code` - actual code/solution submitted by the user 

`float rating` - rating based on peer-review. 

`CodeStatus status` - is used in order to determine the state of the instance. Default value `IN_PROGRESS`, is changed to `DONE` after receiving confirmation and approval from the TMC Server. Available states: `DONE`, `IN_PROGRESS`

`boolean isExample` - based on database schema v0.5: after the user has successfully completed all the tasks in a given challenge, user's solutions can then be updated as __example__-solutions that can then be used as counterparts to other users' solutions.  This ensures that after starting any available challenge user can advance through its tasks as rapidly as he/she is able to without loosing his "simulated counterpart" (simulated: solutions are actually fetched up from the database therefore creating an illusion of playing against someone). This is possible only because example-solutions become available for usage complete challenge at a time ("buffering" of solutions).

#### Relation to other Objects
`Task task` - each TaskInstance needs to know to which assignment it is a solution to

`User user` - author of the solution

`ChallengeInstance challengeInstance` - to be deprecated

--- 

## __TmcSubmission__
#### Description
TmcSubmission includes necessary information for the submission of completed assignment to the TMC server, and later on retrieval of acquired feedback from the server. It also has a direct OneToOne relation to the TaskImplementation containing the actual code.

#### Attributes:
`UUID id`

`Integer exitCode` - includes information about the exit-status of the given TMC-server run, not relevant

`String stderr`- not relevant

`String stdout` - not relevant

`TmcSubmissionStatus status` - is used in tracking of the submissions' state in relation to the tests that are executed at the TMC server. Available states: PENDING, FINISHED, TIMEOUT, FAILED. Is set to finished when tests are executed, data has been received and stored in the client-side.

`String testOutput` - includes all the necessary information needed to form the user feedback and determine if the solution to the assignment was valid.

`String validations` - not relevant

`String vmLog` - not relevant

#### Relation to other Objects:
`TaskInstance taskInstance` - Each TmcSubmission knows which TaskInstance (solution submitted by user) it is related to.

`User user` - author of the solution

---

## __User__
#### Description
Objects of class `User` represent both admins of the system and players of the game. Difference in privileges between the two is determined by the `boolean administrator`

#### Attributes:
`long id`

`String name`

`String email`

`boolean administrator` - determines the role

`int level` - determines current level of mastery and also determines which new tasks and challenges become available

#### Relation to other Objects:
`List<TaskImplementation> taskImplementations`

`List<ChallengeImplementation> testedChallenges`

`List<ChallengeImplementation> implementedChallenges`

`List<Challenge> authoredChallenges`

`List<Task> authoredTasks`