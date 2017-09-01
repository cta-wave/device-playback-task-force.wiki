# Overview of Playback Issue
Playback of tracks is the regular operation. However, as content may be chunked, playback of chunked content is necessary as well.

# References and Background
See CMAF clause 7.3.2.3
_to be added_

# Definitions
CMAF Header:see CMAF specification
CMAF Initial Chunk: A chunk containing the first sample of a CMAF Fragment, may contain compatibility brand cmfl and cmff
CMAF non-initial chunk: A chunk not containing the first sample of a CMAF Fragment, may contain compatibility brand cmfl, but shall not contain cmff.



## Required Capabilities
The support for a media profile, signaled by the compatibility brand, indicates that the track of a media profile can be played back in chunked mode if the chunks are sequentially provided to the track buffer before the decode time of the track.

## Action/Stimulus
For a track buffer that supports a media profile, **Sequential Chunk Playback" of a CMAF Track k, consisting of a sequence if CMAF Header and CMAF Chunks refers to the following action:
* The track buffer is _initialized_ with the CMAF header of the track k
* The first CMAF Chunk of the first CMAF Fragment of the CMAF track is _appended_ to the track buffer
* The playback is _initialized_ at wall-clock time Ti and the first sample of the first fragment with presentation time tf[k,i=1]=0 is played back at wall-clock time Tp
* The next chunk c=2 with decode time tf[k,i=2] is _appended_ to the track buffer prior to Ti + tf[k,i=2] - tf[k,i=1]
* The following fragments i with presentation time tf[k,i] are _appended_ sequentially to the track buffer prior to Ti + tf[k,i] - tf[k,i-1]     

## Expected Observation
The playback shall be continuous and time-accurate.

## Testable Requirements
### General
* Each sample j in fragment i in the track k shall be played back the presentation time, i.e. at time Tp + t[k,i,j] (_We likely need some margins_)

### Video
tbd

### Audio
tbd

Media Profiles may add additional requirements for seamless switching. 

## Comments and Guidelines
tbd


