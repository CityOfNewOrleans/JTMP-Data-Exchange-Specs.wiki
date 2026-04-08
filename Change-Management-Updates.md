Welcome to the JTMP-Data-Exchange-Specs wiki!

# March 18, 2026: 
## CaseUpdates schema changes - Release Conditions sent in an EntityUpdate message.
ReleaseConditions is a new element under Person - https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/commit/a979d25bc1b2b29a8c332c3df2f7c194f89bca5c

Bail/Bond condition at the Charge level is deprecated (available in case court practices change in the future) - https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/commit/923fe5d0aa20fb8a58ae3c269054a829aced1763

# Thursday, February 26: CourtEvent schema changes will be promoted to production 
Completed Friday morning: The Court Event schema deployment has been successfully completed.
As of 07:35 CT, the ESB has resumed message transmission and normal message flow is now restored across all endpoints.
## CourtEvent udpates 
The following schema updates have been tested by all vendors:  
* Added CourtEventSequenceID element to the JXDM domain schema as a string type with documentation. 
This is an Integer, and is Mandatory
* Added CourtEventTypeText element to the NOLA extension schema as a string type with documentation. 

All vendor partners have tested. 
MCP will coordinate schema updates on the ESB and in all vendor partners' endpoint services/systems after close of business on Thursday, February 26, 2026. 

# Updates to Case Initiation and CaseUpdates. 
## Feb 6, 2026
This schema change was posted to [CaseUpdates](https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/tree/main/schemas/CaseUpdates_iepd) and [Case Initiation](https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/tree/main/schemas/CaseInitiation_iepd) on February 4, 2026
## Feb 3, 2026
This schema change is in process. 
Adding three additional pieces of information that will be passed along from Charge Filing messages, when a Criminal case is created:
* Item#
* Magistrate Number 
* ChargeDispositionCode from the ChargeFiling IEPD - j:Arrest/j:ArrestCharge/nola-ext:ChargeAugmentation/nola-ext:ChargeDispositionCode

We will post again when the versioned specifications are available. 

# CourtEvent schema changes to better process hearing updates - 12/2/2025. 
## CourtEvent udpates have been posted. 
https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/tree/main/schemas/CourtEvent_iepd.
Summary of updates: 
* Added CourtEventSequenceID element to the JXDM domain schema as a string type with documentation. 
This is an Integer, and is Mandatory
* Added CourtEventTypeText element to the NOLA extension schema as a string type with documentation. 
This is a String, and is Mandatory
* Updated example XML to demonstrate usage of both new elements
* Modified wantlist.xml to include the new CourtEventSequenceID element
* Updated binary artifacts (Excel mapping spreadsheet and ZIP subset)

Our partners have communicated the need for additional court event data, to help manage updates when dates, locations, or hearing types are changed in the court CMS.  JTMP’s Change Management process has approved two additions to the [CourtEvent](https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/tree/main/schemas/CourtEvent_iepd) schemas, and data exchange specification: 

1)	Add EventID, your unique identifier for the hearing
2)	Add HearingTypeID, the code that corresponds to a HearingName in the [court event lookup table](https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/tree/main/shared%20code%20lists).

Check back here for details as the implementation proceeds. 

# Multiple Minor Updates - 10/22/2025
## Booking and Release
* The Booking XML from the AS400 now includes the Telephone number. It has been in the schema specification, we had not been mapping it from the source data to the XML. That was corrected on ____ so your inbound Booking XML will now include the telephone number, when available. 
* Booking XML also now includes both StreetAddressFullText and AddressFullText. StreetAddressFullText is now the street address line. AddressFullText includes Street address as well as city, state and zip. 
## Case-Case Updates Schema - data added to the ChargeUpdate message type
* All of the CaseUpdate message schema messages are based on the Case Initiation message schemas - the only difference is that certain extension elements are commented out in certain messages.  Nola-ext:PersonAugmentation was previously allowed only in the BondUpdate and EntityUpdate messages
This change adds it to the CaseActivityUpdate and ChargeUpdate messages. 
* As a result, when a charge or case status is updated, the Court can also send any relevant updates to person information on the defendant or other parties. 
* See https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/commit/92d55da2e0933d8172d804cf2fc00af081c392bb for details. 

# Schema Update - 9/25/2025
## Charge Filing - Item# and Charge Number at the Charge Level. 
Item# needs to be represented at the Charge level. This schema change moves the element j:Arrest/nola-ext:ArrestAugmentation/nola-ext:ArrestIncident/nc:ActivityIdentification/nc:IdentificationID under the </j:ArrestCharge> node so that each filed charge will reflect the Item# that was originally associated with that charge at Booking. 

It also clarifies how the DA communicates to the Court the preferred order of filed charges, to be listed on the case. JMSChargeNumber has been replaced in the specification with ChargeSequenceID

Here is a snippet from the updated [example](https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/blob/main/schemas/ChargeFiling_iepd/examples/ChargeFiling.xml) , illustrating how the charge number, per the DA's order of charges, will look:
<img width="562" height="238" alt="image" src="https://github.com/user-attachments/assets/73265e84-8db7-47a8-8b91-262a7feef829" />

And a snippet illustrating Item# properly communicated at the Charge level (it was previously at the overall Case level):
<img width="574" height="155" alt="image" src="https://github.com/user-attachments/assets/57c12d6d-6bc6-4878-a843-eb6ab365f53d" />


# Schema Updates - 9/5/2025
## Case Initiation and Case Update
Added CourtDispositionCode, CourtDispositionText, and CourtDispositionDate to both Case Initiation and Case Updates
Any time a charge on an existing case is disposed or amended, a CaseUpdate message will include Disposition details. 
See https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/pull/54 for details. 

## Booking and Release
Added a MessageOperationCode tag to Booking and Release, to support scenarios where it is necessary to update a Booking after it is sent, and before First Appearance.
This is not a schema change. Similar to [Case Updates](https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/blob/main/schemas/CaseUpdates_iepd/CaseUpdates.md), this code is a metadata tag that communicates specifically information that is added, deleted or updated in a Booking update. See [Implementation Guidance](https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/blob/main/schemas/CaseUpdates_iepd/artifacts/Implementation%20Guidance.md) for a detailed discussion and examples. 


# Schema Revisions - 6/11/2025
## Arrest Report
Mark43 discovered several changes need to properly publish an Arrest Report. A summary of the changes requested by Mark43 and incorporated in the current version of the [Arrest Report](https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/tree/main/schemas/ArrestReport_iepd) Message Specification: 

1. Supports codefendants and complainant People using InvolvedPersons and ArrestSubjects nodes
1. Captures the level of involvement of the different arrest subjects
1. Accepts multiple documents/attachments
1. Supports multiple external offenses/incidents

# Schema Revisions - 5/14/2025
## Booking and Release
See Commit [5354344](https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/commit/5354344c3f2157eeb05044aa6303e0f33663366d)

Municipal Court is a subscriber to Booking and Release messages. It was determined that schema updates were necessary to correctly identify Court of Jurisdiction at the Charge level. In addition, MCTNO needs Affidavit# (local term for a Citation# or Ticket# - the instrument for alleging a local ordinance or traffic violation). 

At the time of Booking, OPSO deputies will add CourtType (MCTNO or CDC), Item Number, and Affidavit Number (if applicable) to each Charge in the Beacon JMS.

The following updates were published on 5/14/2025:
* Moved Incident Item Number to the Charge level (j:ChargeIdentification). 
* Added Citation number (nola-ext:ChargeAffidavit) to Booking exchange
* Added MessageOperationCode to facilitate Booking updates (i.e., for situations when SID/ATN are added after booking is complete)
See [Implementation Guidance for Case Update Exchanges](https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/blob/main/schemas/CaseUpdates_iepd/artifacts/Implementation%20Guidance.md) for an explanation of the use of those codes. 

## CaseUpdates
See Commit [3e5aca4](https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/commit/3e5aca4fe51a81992096e081f84086b1ed1018d4)

*  Relaxed cardinality of CaseJudge and CaseProsecutingAttorney to allow add and delete in the same message
* Added ChargeKey to Bond Update message type<hr>


# Schema Revisions - 5/1/2025
## Court Event
Two changes have been identified to facilitate implementation: 
1. Add Defendent Class to Court Event, to distinguish hearing attendee on multiple defendant cases. 
The CaseDefendantParty will be reused from the Case Initiation exchange. See https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/blob/main/schemas/CaseInitiation_iepd/examples/CaseInitiation_Annotated.xml#L67 for the exmaple. 
1. Add MessageOperationsCodes to Court Event to clearly communicate added, updated (moved, rescheduled, continuance), or deleted (cancelled) hearing events. 


### Example XML Snippets:
The MessageOperationsCodes from the CaseUpdates exchanges will be added to the schema:

	<nola-ext:MessageOperationCode structures:id="add">add</nola-ext:MessageOperationCode>

	<nola-ext:MessageOperationCode structures:id="delete">delete</nola-ext:MessageOperationCode>

	<nola-ext:MessageOperationCode structures:id="update">update</nola-ext:MessageOperationCode>

See https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/blob/main/schemas/CaseUpdates_iepd/examples/EntityUpdate_example.xml for an example. 

### Actions Required:
* Update your schemas to the most recent version on GitHub
* Publisher (JMS) reuse mapping to same Person elements from the Case Initiation exchange
* Publishers use the MessageOperationsCode values at the <j:CourtEventSchedule> node to indicate Add, Update, or Delete of the event. This can also be used at the <OrganizationLocation> node to communicate a change in courtroom. 
* Subscribers update schemas and ingest Defendant details, especially for multi-defendant cases. 

# Schema Revisions - 4/28/25
## Booking and Release
See Commit [8278133](https://github.com/CityOfNewOrleans/JTMP-Data-Exchange-Specs/commit/8278133d81918ec098b53fb33c8d52b17590bd73)

A new element, CourtType has been added at the charge level of the booking message to identify which court will hear each charge. This addition will support improved sorting and routing of booking messages to the appropriate courts. This will or will not be a mandatory field. 

Courts included:
* Criminal District Court (CDC)
* Municipal and Traffic Court of New Orleans (MTCNO) (pending confirmation)
* Juvenile Court (Juv)

**Rationale**:
This change was initiated to make it easier for booking messages to be pulled and processed by the specific court that will ultimately hear the case. Rather than relying on external assumptions or manual sorting, the court assignment will be designated by charge within the new Jail Management System.

**Example XML Snippet:**

                <nola-ext:ChargeAugmentation>
                    <nola-ext:ChargeLIBRSCode>String</nola-ext:ChargeLIBRSCode>
                    <nola-ext:ChargeKey>String</nola-ext:ChargeKey>
                    <nola-ext:StatewideArrestTrackingNumber>String</nola-ext:StatewideArrestTrackingNumber>
                    <nola-ext:StatewideATNChargeSequenceID>String</nola-ext:StatewideATNChargeSequenceID>
                    <nola-ext:JMSChargeNumber>String</nola-ext:JMSChargeNumber>
                    <nola-ext:CourtType>JUV</nola-ext:CourtType>
                </nola-ext:ChargeAugmentation>
Action Required:
* Update your schemas to the most recent version on GitHub
* Publisher (JMS) add mapping to the CourtType element, using the field that indicates "Court" at the time of booking
* Subscribers review and update integrations and validation schemas that parse booking messages. Add to processing of charge data as necessary, to present relevant charges to your users. 
* Update documentation and workflows accordingly.
* Questions and Support: Please reach out to Jim, Nicole or AB for any technical guidance or assistance with testing

## Arrest Report
Development work on publishing Arrest information has revealed a need for the following changes to the specification:
1.	Added two more types of Person information - Incidentparticipant and OtherInvlovedPerson - 0 .. Infinity Cardinatility
2.	Changed the cardinality of ArrestSubject to 0..Infinity
3.	Added a field for Type of person



# Schema Revisions - 2/13/25
The following changes have been requested by developers or stakeholders and have been merged into the JTMP Message Exchange specifications. Please pull down the latest versions of these schemas an incorporate them into your projects. 
## Booking and Release
The Date-Time and Location for the Offense and the Arrest have been added to the specification. 
The extension schema has been updated to include the below changes.
 
a.	Lines 31 –  42, 150 – 154: IncidentAugmentation to include Offense

b.	Lines 43 – 54,  155 – 159: LocationAugmentation to include CrossStreetIntersectionCode

Mapping spreadsheet and sample XML file have been updated accordingly. 

## Booking and Release, Charge Filing, and Court Event
These specifications are updated to enable communication of updates, adds, or deletes. If one of these messages has previously been sent and information changes, the message can be sent again. Use of MessageOperationCode attributes (add, update, delete) enable the sender to indicate which data objects have changed, and what has changed. 
The attributes are declared in each relevant schema set and look like this: 
![image](https://github.com/user-attachments/assets/15d5f6ac-5c80-403c-a964-62022a2e7b6a)

Examples: 
* A previously scheduled Court Event is rescheduled. Courts would send a Court Event message. Set the attribute ..MessageUpdate.. to Update to indicate that the CourtEventDateTime has changed. CourtEventDateTime would have the new date and time of the event.
* After a delay, the State AFIS system has sent an Arrest Tracking Number (ATN) and ATN Sequence Number for a booked charge. In the original Booking message, ArrestTrackingNumber and ATNSequence were Null. A new message should be sent with the same Folder#, and a MessageOperationCode attribute set to Update to for the ATN and each ATNSequence element. 

An updated XML node would be preceded by the appropriate Attribute. For example, an added charge would indicated as follows: 

![image](https://github.com/user-attachments/assets/232d465e-73e7-4c42-be7b-c3eb554c20ca)
 

# 2/7/25 - Schema Revisions Approved via JTMP Change Management Process
 Based on conversations with i3 Verticals and courts stakeholders on 2/6, a Change Request was submitted to add the date-time and the location of the offense and the arrest to the Booking and Release message specification. This will allow the jail system to convey those details, to the extent they are captured in the JMS at the time of booking. Data and Location of the Offense are important to DA attorney assignments and charging decisions. Arrest date and time is crucial to the Courts in determining the 48- hour window for a First Appearance when the Defendant is being held in custody. 
At the same time, it was discovered that Case Initiation did not return the ATN and ATN Sequence number when a criminal case is created. This will be important to track the progression at the charge level from arrest to filing to disposition. Adding those elements now will improve the certainty and accuracy of disposition-reporting to the Louisiana Supreme Court. 
Both changes were approved utilizing JTMP's prescribed Change Request process. Updates to those schemas are in progress and will be posted to GitHub and communicated to all stakeholders. 