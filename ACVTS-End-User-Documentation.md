# ACVTS End-User Documentation

## Terminology

**Test Session**

A collection of one or more vector set objects.  Contains all the testing associated with a single certification request and contains a “passed” field.  A test session is one of the three requirements of a certification request

**Vector Set**

A collection of the tests required for a particular algorithm within a particular test session.  Each test is called a “test case”.

Available vector set statuses:
* **fail** - indicates at least one test case has failed.
* **unreceived** - indicates the server has not received responses from the client for all the test cases.
* **incomplete** - indicates not all tests have been processed by the server.
* **expired** - indicates not all the test case responses were received from the client prior to expiry.
* **passed** - indicates all test cases have been processed by the server and have passed.
* **error**- indicates an error has occurred in processing the test session.

**Metadata Object**

A wrapper object which represents one of the following: an Implementation, an Organization, a Person, an Operating Environment, a dependency, or an Address (only accessible through other object types).

**Registration**

JSON representation of a “request for testing” used to initiate the ACVTS testing process.  Contains each algorithm for which the user wishes to perform testing and any relevant parameters to that testing.

# Basic Process (Narrative Walkthrough)

The ACVTS system requires three parts to produce a certificate:
* A test session in “PASSED” status
* An implementation object
* An operating environment (metadata) object

## Step 1: Registration
To begin testing, a user must assemble a registration object, which contains the various algorithms for which the user wishes to test the implementation under test (IUT).  For example, a simple registration might look like:

<div align="center" style="text-align:center;">
<img src="https://user-images.githubusercontent.com/70036163/91083630-9a446a80-e618-11ea-9409-c2de46d83049.png"><br />
Figure 1: Sample AES-CBC Registration
</div>