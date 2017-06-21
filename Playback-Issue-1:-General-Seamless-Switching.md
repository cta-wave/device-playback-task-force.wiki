# Overview of Playback Issue
Seamless Switching is typically used to switch Tracks in one Switching Set. The expectation is that the WAVE device switches such that the switch is perceived seamless by the user, as long as the content conforms to the WAVE specification and the content is authored properly. This issue addresses general requirements for seamless switching. Specific aspects for media profiles beyond the requirements here should be submitted as separate issues.

# References and Background
## Definition of Seamless Switching in other organizations
* MPEG-DASH specification: Assume two Representations A and B. A switch from Representations A to Representation B at media time t is considered seamless, if the result of the presentation after this switch is applied is identical as if Representation A is decoded from the beginning and presented up to time t and Representation B is decoded from the beginning and presented from time t onwards.
* CMAF specification: switching between CMAF Tracks without interrupting presentation of the media content i.e. decoding media samples at the same time and quality as though their containing CMAF Track was decoded without Switching
* DASH-IF IOP: A key functionality is the ability that the DASH client can seamlessly switch across different Representations of the same media component. DASH clients should use the common timeline across different Representation representing the same media component to present one Representation up to a certain time t and continue presentation of another Representation from time t onwards. However, in practical implementations, this operation may be complex, as switching at time t may require parallel download and decoding of two Representations. Therefore, providing suitable switching opportunities in regular time intervals simplifies client implementations.
* DVB-DASH:
  * The video presentation shall be considered seamless if the following conditions are met: 
    * Temporal alignment with other media streams (e.g. audio) is maintained. 
    * There is no delay between the end of the last frame presented from a first Representation (as indicated by the presentation time and presentation duration of that frame) and the presentation of the first frame from a new Representation.
    * There are no missing frames or black frames. 
    * There is no visible pixel shift during or as a result of a Representation switch. 
    * There are no visible changes in colour or luminance introduced by the Player. 
  * For audio presentation to be considered seamless the following conditions shall be met: 
    * There are no audible clicks, glitches or discontinuities. 
    * Audio presentation is continuous, with no pauses, missing or extra audio. 
    * Temporal alignment with other media streams (e.g. video, additional 

# Definitions

## Required Capabilities
The support for a media profile, signaled by the compatibility brand, indicates that the content within a Switching Set can be seamlessly switched at fragment boundaries.

## Action/Stimulus
For a track buffer that supports a media profile and for which the track buffer is initialized with a CMAF header from any CMAF Track k in the CMAF switching set and for which CMAF Fragment number i is currently in the buffer and decoded and played, **Switching** at start time of the next CMAF Fragment i+1 refers to the following action:
* if the switching set is non single initialization 
  * appending a CMAF header from a different CMAF track k’ to the track buffer 
* Appending the next fragment i+1 from CMAF track k’ to the track buffer
The switch is carried out at presentation time t which is the start time of the next CMAF fragment i+1 

## Expected Observation
The switch is expected to be seamless.

For video:
* There is no visible pixel shift during or as a result of a Representation switch. 
  * No visible shifts of objects in the video
  * No visible spatial offset of pixels in the video 
* There are no visible changes in colour or luminance introduced by the device.

For audio:
*  _no discussion yet_


## Testable Requirements
### General
* If the last sample of fragment i in track k is presented with presentation time tl[k, i] is presented at wall-clock time T, then the first sample of fragment i+1 in track k' with presentation time tf[k', i+1] shall be presented at wall-clock time T + tf[k', i+1] - tl[k, i] (_QUESTION: Do we need margins?_).

### Video
* No other sample shall be presented between the last sample of fragment i in track k and the first sample of fragment i' in track k', i.e. no black frames, etc.

### Audio
tbd

Media Profiles may add additional requirements for seamless switching. 

## Comments and Guidelines
### How other bodies and groups have approached such testing. 
* Mention was also made of the automation of testing.
* such testing on televisions is possibly the most challenging. 
* TVs may not have any external video output and are unlikely to support any form of screen capture, so "direct" capture approaches cannot be relied upon. Indirect capture methods can be used by pointing a camera at the display, or attaching sensors to the screen, aided by insertion of "markers" into the video to improve machine-readability. However, such methods obviously become expensive and require more and more sophisticated equipment as the precision of the testing requirements increases.
* In practice such testing often falls back on manual observation by a tester.
This can be mitigated to some extent by the design of the test environment. For example in HbbTV, all compliant receivers must support a specific JavaScript testing API defined by HbbTV. This allows the running of tests to have a certain guaranteed level of automation. In addition some API "examination" functions exist that allow test harnesses to use automation equipment if it is connected, or if it is not then to display a dialog to the tester for manual collection of the result. Even with this, a degree of manual testing is still necessary.



