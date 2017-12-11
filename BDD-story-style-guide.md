# General usage

Stories are written in a BDD language called Gherkin.

## Describing the Feature

BDD isn't just about the Given When Then, we all need to understand why this is needed, what is the value to the organisation.

***“any stakeholder should understand the story”***

### Feature Title
Feature titles are the starting point and should represent a brief summary of the feature.

For example:
```
Feature: No sensitive data in user data
```

Always remember this brief summary may be used as a reference point when reading through many features, so make it clear and understandable.

### Feature Narrative
Using the word narrative, instead of description, emphasises that this should tell a story and therefore be very similar to a User Story commonly written in Agile Backlogs.

All of the feature narratives must follow the *In Order to……As a……I want* pattern.  This is preferred style as the overall value is highlighted first.

Example:
```
In order to prevent an information disclosure attack
As a Privacy Officer
I want user data to not contain sensitive information, mitigating against OCST-1.1.1
```

When writing the In Order To, always try to think of the value the feature will deliver and not focus on the solution, save that for the I Want.

When writing the As A, refer to one of the personas defined on the [BDD personas](https://github.com/owasp-cloud-security/owasp-cloud-security/wiki/BDD-personas) Wiki page. This will help to keep things consistent in terms of assumptions and expectations. For example, you use Developer and I use SysAdmin, when really we're both considering the same sort of person described by the Engineer persona.

Additionally and although not often used, given the complexities of security (and the need to make this project accessible to all) we can also have multiple narratives per feature, explaining the value to different roles within security or stakeholders within entire organisations.
 
So, expanding on the example:

```
Feature: No sensitive data in user data.
In order to prevent an information disclosure attack
As a Privacy Officer
I want user data to not contain sensitive information, mitigating against OCST-1.1.1

In order to reduce the chances of infrastructure being overloaded by repeated attacks
As an Infrastructure Engineer
I want user data to not contain sensitive information
```

## Background

Background is used to add context to all of the scenarios for the feature. This is done by writing Given statements that are automatically prepended to each scenario when parsed by a tool, so these should be used sparingly and only when truly common to all scenarios. See the threat and control story sections below for specific  usage examples. 

## Getting the Scenarios right

### Scenario Title

A Scenario should always begin with a title and as with the feature title is a key part of the living documentation BDD can become.  Also for complex scenarios the title acts as a quick reference and unique identifier, especially when describing similar edge cases.

Examples:
```
Scenario: Authorized change to user data is successful

Scenario: Unauthorized change to user data fails
```

Style: Always indent your Scenarios within a Feature.

Example:
```
Feature: User data is protected by restricted access permissions
  In order to prevent an information disclosure attack
  As a Privacy Officer
  I want user data to not contain sensitive information, mitigating against OCST-1.1.1

    Scenario: Verifying permissions on user data source
      Given a user data source
      When we look at the user data source permissions
      Then they will only allow authorized entities to make changes to user data

    Scenario: Authorized change to user data is successful
      Given a user data source
      When an authorized enitiy tries to change the content
      Then the user data should be updated

    Scenario: Unauthorized change to user data fails
      Given a user data source
      When an unauthorized entity tries to change the content
      Then the user data is not updated and a permission error occurs
```


### The Given
The Given is the set-up for the scenario and should be used to set the pre-conditions.  Always think of the Given as the things you would have in place before running an automatic test.  For example, I would have a user datasource in place with a record called Fred before testing if the record could be retrieved.

### The When
The When is the action(s) carried out or the actions under test.  The When should usually be the shortest of the three steps.  If your When is looking too long, consider what you should bring back into the Given as a pre-condition.

### The Then
The results / expected outcomes, try to summarise but if needed use a table (see below) to make the results readable.  Always remember that BDD is about defining requirements in plain English, so avoid over complexity. 


### Use tables
For any part of the scenario always consider using tables instead of excessive AND...AND...AND, when there are only subtle differences.  This makes scenarios much easier to read and understand.

For example instead of:
```
Given a user datasource 
and user Fred is part of group admin
And user Wilma is part of group users
And user Betty is part of group reporters
When users access datasource
Then Fred can delete data
And Fred can create data
And Fred can update data
And Fred can read data
And Wilma can create data
And Wilma can read data
And Betty can create data
```
You should use:

```
Given a user datasource and users are part of these Security groups:
|User  |Group    |
|Fred  |admin    |
|Wilma |users    |
|Betty |reporters|
When users access datasource
Then permissions/functions are:
|User  |Function|
|Fred  |delete  |
|Fred  |create  |
|Fred  |modify  |
|Fred  |read    |
|Wilma |create  |
|Wilma |read    |
|Betty |read    |
```

## Tagging

Tagging can be used to add even more context in a way that is outside of the body of the story. You can add arbitrary @tags above the Feaure definition and above each scenario definitions. However, tags should also be used sparingly and you must only used the tags defined below to ensure consistency:

### Maturity of the feature or scenario

* @deprecated - The feature or scenario is no longer considered relevant but is being kept for reference purposes
* @disabled - The feature or scenario should not be processed by a implementation tool. This is used by default on all scenarios to all the user to choose which scenario is relevant to them with causing a parsing errors.

For all other available tags see the Tagging section for the threat and control stories below.

## Language and style

### Indentation

Two (2) spaces are used to indent blocks within the feature files.

### Writing style

* Assume the user is non-technical and either define or avoid acronyms. Technical jargon is ok if it is generally understood in context. For example, a security project manager probably knows what a Web Application Firewall is and why it is used, even if they may not be able to build or operate one
* Sentences should not end in a full stop (.)

# Metadata

Gherkin is great for sharing information between people. It's simple, creates a consistent structure, and can be used in automation by writing steps for each Given When Then statement. However, we sometimes want to provide additional information that doesn't necessarily fit naturally into a story. For example an identifier, references, or some sort of categorisation. This information can then be used by tools outside of BDD to provide a richer ecosystem such as allowing the integration with external tools.

This section documents how this additional data, or metadata, is represented in the threat and control stories.

## General

First, here's an example.

```
# Id: OCST-1.1.1
# Status: Confirmed
# Service: AWS EC2
# Components:
#   - User Data
# STRIDE:
#   - Elevation of privilege
#   - Information disclosure
# References:
#   - https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html


Feature: User Data contains sensitive information
  In order to obtain sensitive information about the target
  As an attacker
  I want the target to have inappropriately placed sensitive information in User Data that I can access
```

The following formatting rules apply:

* All comments from the start of the file up until the **Feature:** line are parsed for metadata
* Each line contains a **Key: value** pair
* Lists begin with an indented **-** on a new line and continue until the next **Key:**
* Keys should begin with an capital letter for readability except for acronyms which call be all capitals 
* In actual fact, the metadata is just lines of YAML prefixed with the comment **#** symbol
* Any comments after the **Feature:** line are ignored

## Threats

The exact rules for threats are themselves express as a testable Gherkin feature file here: https://github.com/owasp-cloud-security/owasp-cloud-security/blob/master/features/threat_feature_file.feature

## Controls

## Validating feature file metadata

Feature file metadata can be validated using the **scripts/test_threat_metadata.sh** tool.

```
$ ./scripts/test_threat_metadata.sh --all
*** Testing ./features/aws/s3/threats/ocst_1_2_1_burying_in_object_version_history.feature
Feature: Threat feature files # features/threat_feature_file.feature:1
  In order to improve collaboration
  As an OWASP Cloud Security project contributor
  I want the threat feature files to contain the necessary metadata
  Background: Locating and loading the threat feature file  # features/threat_feature_file.feature:6

  Scenario: Threat files live inside a threats directory for each service  # features/threat_feature_file.feature:10
    Given the filename in the "OCST_FILE" environment variable             # features/steps/steps.py:4 0.000s
    And the threat feature file has been loaded                            # features/steps/steps.py:9 0.003s
    Then the parent directory must be "threats"                            # features/steps/steps.py:32 0.000s
...
  Scenario: Documentation, standards and credit must be referenced  # features/threat_feature_file.feature:63
    Given the filename in the "OCST_FILE" environment variable      # features/steps/steps.py:4 0.000s
    And the threat feature file has been loaded                     # features/steps/steps.py:9 0.002s
    Then the "References" field must exist                          # features/steps/steps.py:46 0.000s
    And the "References" field must be a "list"                     # features/steps/steps.py:50 0.000s

1 feature passed, 0 failed, 0 skipped
10 scenarios passed, 0 failed, 0 skipped
46 steps passed, 0 failed, 0 skipped, 0 undefined
Took 0m0.031s

*** Total test summary
14 files tested, 0 failed
```