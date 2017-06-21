# Overview of Playback Issue
Seamless Switching is typically used to switch Tracks in one Switching Set. The expectation is that the WAVE device switches such that the switch is perceived seamless by the user, as long as the content conforms to the WAVE specification and the content is authored properly.

# References and Background
## Definition of Seamless Switching in other organizations
* MPEG-DASH specification: Assume two Representations A and B. A switch from Representations A to Representation B at media time t is considered seamless, if the result of the presentation after this switch is applied is identical as if Representation A is decoded from the beginning and presented up to time t and Representation B is decoded from the beginning and presented from time t onwards.
* CMAF specification: switching between CMAF Tracks without interrupting presentation of the media content i.e. decoding media samples at the same time and quality as though their containing CMAF Track was decoded without Switching
* DASH-IF IOP: A key functionality is the ability that the DASH client can seamlessly switch across different Representations of the same media component. DASH clients should use the common timeline across different Representation representing the same media component to present one Representation up to a certain time t and continue presentation of another Representation from time t onwards. However, in practical implementations, this operation may be complex, as switching at time t may require parallel download and decoding of two Representations. Therefore, providing suitable switching opportunities in regular time intervals simplifies client implementations.
* DVB-DASH:
* * The video presentation shall be considered seamless if the following conditions are met: 
* * * Temporal alignment with other media streams (e.g. audio) is maintained. 
* * * There is no delay between the end of the last frame presented from a first Representation (as indicated by the presentation time and presentation duration of that frame) and the presentation of the first frame from a new Representation.
* * * There are no missing frames or black frames. 
* * * There is no visible pixel shift during or as a result of a Representation switch. 
* * * There are no visible changes in colour or luminance introduced by the Player. 
* * For audio presentation to be considered seamless the following conditions shall be met: 
* * * There are no audible clicks, glitches or discontinuities. 
* * * Audio presentation is continuous, with no pauses, missing or extra audio. 
* * * Temporal alignment with other media streams (e.g. video, additional 



# Definitions

## Required Capabilities

## Action/Stimulus
* provide a definition of the playback action

## Expected Observation

## Testable Requirements

 



