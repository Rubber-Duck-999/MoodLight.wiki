# Welcome to the HouseGuard-FaultHandler wiki!

## Behaviour

Determines if a fault message sent from internal components is worth alerting the Operator. 
Generates the overall list of fault report objects for use by Operator. 

## Requirements

This component must follow this below:

| Error Topics      | Email |
|:-----------------:|:-----:|
| Failure Network   |   Y   |
| Failure Database  |   Y   |  
| Failure Component |   Y   |
| Motion  Detected  |   Y   | 
| Failure Access    |   Y   |
| Failure Camera    |   Y   |
| Device Found      |   Y   |

1. If multiple topics above level 3 are received within one minute then the component must publish an event of excessive faults occurring.
1. If the servers are unavailable for up to 10 seconds the component must publish an event topic then wait for up to 30 seconds for a Failure Network topic, if none is received it must retry the server. This must be repeated 3 times.
1. If a monitor state topic is received then the component must not deal with monitoring and reporting motion detected faults to the operator if the state is OFF, if the state was already off then delete received topic. If the state is ON, switch back on motion reporting if motion detected is received.
1. FH will publish a Email Request topic identifying whether guest and admin or admin emails are required to send out server starting messages. It must wait for a email response topic containing emails, if topic is empty it must publish a email to the main account explaining the issue.

## Interface

| Subscribe Topics  | Publish Topics     |
| ------------------|:------------------:|
| Failure (*)       | Status (FH)        |
| Motion Detected   | Event (FH)         |
| Monitor State     | Email Request      |
| Device Found      |                    |
| GUID.Update       |                    |
| Email Response    |                    |

## Events

* Email server inaccessible - FH1
* Motion state changed - FH2

## Status FH

* Daily Faults
* Most common fault
