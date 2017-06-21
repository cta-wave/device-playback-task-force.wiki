# Overview of Playback Issue
Seamless Switching is typically used to switch Tracks in one Switching Set. The expectation is that the WAVE device switches such that the switch is perceived seamless by the user, as long as the content conforms to the WAVE specification and the content is authored properly.

# References and Background
## Definition of Seamless Switching in other organizations
* MPEG-DASH specification: Assume two Representations A and B. A switch from Representations A to Representation B at media time t is considered seamless, if the result of the presentation after this switch is applied is identical as if Representation A is decoded from the beginning and presented up to time t and Representation B is decoded from the beginning and presented from time t onwards.
* CMAF specification: switching between CMAF Tracks without interrupting presentation of the media content i.e. decoding media samples at the same time and quality as though their containing CMAF Track was decoded without Switching
* DASH-IF IOP: A key functionality is the ability that the DASH client can seamlessly switch across different Representations of the same media component. DASH clients should use the common timeline across different Representation representing the same media component to present one Representation up to a certain time t and continue presentation of another Representation from time t onwards. However, in practical implementations, this operation may be complex, as switching at time t may require parallel download and decoding of two Representations. Therefore, providing suitable switching opportunities in regular time intervals simplifies client implementations.


# Definitions

## Required Capabilities

## Action/Stimulus
* provide a definition of the playback action

## Expected Observation

## Testable Requirements

 



