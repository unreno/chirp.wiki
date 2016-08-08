### SSIS Import Birth Data v1.2


This WILL be very similar to v1.0.
The differences will be related to column mappings and dealing with fixed width files.
All other details will likely be the same.

Creating the field mappings for a fixed width text file using SSIS/BIDS is a royal pain.
And I am now experiencing the inability to add or remove field breaks.
I have requested that the Birth and Death data be provided in tab separated variable files with header.
They have offered either comma or pipe separated.
I have opted for pipe separated given that commas in the data is problematic.
BULK INSERT doesn't care if a comma in the data is quoted properly and SSIS/BIDS seems to be the same.



Expecting a v1.3 version.

