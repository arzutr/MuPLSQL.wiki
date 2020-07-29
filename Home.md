# Overview 

muPLSQL is a toolset for mutation testing for PL/SQL programs.In the following figure depicts the main components of the toolset and their ordered steps of interaction with databases. 

image::https://github.com/arzutr/oracle_plsql_sample/blob/master/images/MutationTestingforPLSQL.jpg[muPLSQL]


-- Mutant Generation--

1. Configuration is read 
1. Object list are read to generate mutant
1. Mutants are generated and their name are kept in the database
1. Generated Mutants are saved into physical path in working operating system

--- Test Case Execution ---

5.  Configuration is read 
6.  List of mutants are read  in order to deploy from database

From 7 to 10 is processed until all of the generated mutants are deployed and executed.

7.  Mutant is  read from physical path and deploy to Working  database 
8. Test cases are executed and results are stored in Working database
9. Test case execution result is saved into Mutants database
10. Status of Executed Mutant  is updated in Mutants database

** Working Database**  and  **Mutants, Mutation Testing Configuration ** could be same schema in the database or implemented as different schema in Oracle database. **Mutants** database corresponds the generated and saved source code files in physical  path. Their names also are kept in the ** Mutants, Mutation Testing Configuration**  database. **Configuration**  corresponds to the initial properties of project which contains physical path info, working character set and database connection information. 


## Prerequisite
*  JDK > Java 8. 
*  Oracle Database instance  > Oracle 9i

## Installation and SetUp For Mutant Generation

* Configuration for database objects
  - Specify schema name and execute create objects in Oracle database.(MuPLSQL/DB/create_objects.sql)
  - Add definition about database objects will be applied on mutation testing
     **TMUTATION** table keeps a list of objects
 
* Configuration for Java Executable(muPLSQL)
  - properties file (muPLSQL.properties)

  - necessary jar files
  - database user for mutation
  - physical path of source codes should be matched on the list at the table TMUTATION




## For Windows:

* startMutantGen.cmd

## For Unix:

* startMutantGen.sh

## Installation and SetUp For Test Case Execution

When mutant generation is completed, the next step is testing mutants with existing test cases.
Test cases are defined in the **TMUTATION_TESTCASE** table. 

Two important step exist:

* **PKG_MUTATION** should be deployed in the database
* Database connections and mutants file paths should be defined in muPLSQL.properties file.

## For Windows:

startTestCaseExecutor.cmd file is used to executing of test cases. 

Required jars are listed below:
* ora18i.jar
* ojdbc6.jar

