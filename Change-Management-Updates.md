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
These specifications are updated to enable communication of updates, adds, or deletes. If one of these messages has previously been sent and information changes, the message can be sent again. Use of the attributes ____ enable the sender to indicate which data objects have changed, and what has changed. Examples: 
* A previously scheduled Court Event is continued. Courts would send a Court Event message. Set the attribute ..MessageUpdate.. to Update to indicate that the CourtEventDateTime has changed. CourtEventDateTime would have the new date and time of the event.
* After a delay, the State AFIS system has sent an Arrest Tracking Number (ATN) and ATN Sequence Number for a booked charge. In the original Booking message, ArrestTrackingNumber and ATNSequence were Null. A new message should be sent with the same Folder#, and a ...MessaGeUpdate.. attribute set to Update to for the ATN and each ATNSequence element. 

