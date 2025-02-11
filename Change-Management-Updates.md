Welcome to the JTMP-Data-Exchange-Specs wiki!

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
 Based on conversations with i3 Verticals and courts stakeholders on 2/6, a Change Request was submitted to add the date-time and the location of the offense and the arrest to the Booking and Release message specification. This will allow the jail system to convey those details, to the extent they are captured in the JMS at the time of booking. Data and Location of the Offense are important to DA attorney assignments and charging decisions. Arrest date and time is crucial to the Courts in determining the 48- hour window for a First Appearance when the alleged Defendant is being held in custody. 
At the same time, it was discovered that Case Initiation did not return the ATN and ATN Sequence number when a criminal case is created. This will be important to track the progression at the charge level from arrest to filing to disposition. Adding those elements now will improve the certainty and accuracy of disposition-reporting to the Louisiana Supreme Court. 
Both changes were approved utilizing JTMP's prescribed Change Request process. Updates to those schemas are in progress and will be posted to GitHub and communicated to all stakeholders. 