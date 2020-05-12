# Welcome to the HouseGuard-FaultHandler wiki!

## Behaviour

Determines if a fault message sent from internal components is worth alerting the Operator. 
Generates the overall list of fault report objects for use by Operator. 
If any faults seem to be linked to component performance it can request a shutdown or restart in request power topic.

## Requirements

This component must follow this below:

| Error Topics      | Email | Whatsapp | Action if NN  | 
|:-----------------:|:-----:|---------:|:-------------:|
| Failure Network   |   Y   |    N     |               |
| Failure Database  |   Y   |    N     |               |  
| Failure Component |   Y   |    N     | Request Power | 
| Motion  Detected  |   Y   |    Y     |               |  
| Failure Access    |   Y   |    N     |               |
| Failure Camera    |   N   |    N     | Request Power |   

1. If multiple topics above level 3 are received within one minute then the component must publish an event of excessive faults occurring.
1. The sms and email address will be provided in installation files detailed in the installation requirements.
1. If the servers are unavailable for up to 10 seconds the component must publish an event topic then wait for up to 30 seconds for a Failure Network topic, if none is received it must retry the server. This must be repeated 3 times.
1. If a monitor state topic is received then the component must not deal with monitoring and reporting motion detected faults to the operator if the state is OFF, if the state was already off then delete received topic. If the state is ON, switch back on motion reporting if motion detected is received.
1. If a device.discovered is received the node must publish a email to the user of the issue.

## Interface

| Subscribe Topics  | Publish Topics     |
| ------------------|:------------------:|
| Failure (*)       | Power Request      |
| Motion Detected   | Event (FH)         |
| Monitor State     |                    |
| Device Discovered |                    |

## Events

* Email server inaccessible
* Motion state changed
