*Initializations
**Cross-browser Compatibility checks
These checks ensure that the client code works across different browser environments.
`````````window.MediaSource = window.MediaSource || window.WebKitMediaSource;`````````

It is still possible that MediaSource is not available in the browser, such condition should be checked and flagged.

if (!!!window.MediaSource) {
  alert('MediaSource API is not available');
}

1.1.2	Create MediaSource

mediaSource = new MediaSource();

1.1.3	Linking MediaSource to HTML5 Video src

video.src = window.URL.createObjectURL(mediaSource);

1.1.4	Assigning Event Listeners
One basic event that requires a listener is the 'sourceopen' event, here an example method “sourceOpen” will handle that event. This event notifies the application that the MediaSource is actually open.

MediaSource.addEventListener('sourceopen', sourceOpen);

1.1.5	Adding Source Buffers
For each media track, e.g. Audio and Video track, a source buffer is added. An example below is for two specific tracks: video (MIME Type video/mp4, codec avc1.640028), and audio (MIME Type audio/mp4, codec mp4a.40.2).

  var videoSourceBuffer = mediaSource.addSourceBuffer('video/mp4; codecs="avc1.640028"');
  var audioSourceBuffer = mediaSource.addSourceBuffer('audio/mp4; codecs="mp4a.40.2"');

1.1.5.11.1.1.1	Issues
Even with known codecs and MIME types, its well-known that Media Source Extensions API does not provide a clear way to determine if a given codec is “really” supported or will be able to played back.
1.	API of Section 1.1.6 is documented to check based exclusively on MIME type, documentation does not refer to codec-specific checking.
2.1.	A return true does not guarantee that there will be playback.

1.1.6	Check if Type Supported
Returns a Boolean if the provided MIME type is supported.

var isItSupported = mediaSource.isTypeSupported('video/mp4; codecs="avc1.640028"');

1.2	Playback
1.2.1	Append Source Data
Compressed media track data is appended to Source Buffer, here an element “videoBuffer” of the type Uint8Array is appended to the videoSourceBuffer in Section 1.1.5. Similarly, track data of other types is appended. 

videoSourceBuffer.appendBuffer(videoBuffer);

1.2.2	Seeking

The writable currentTime attribute of video element can be used to seek. Here, as an example, we seek to the earliest presentation time found in the data already appended to the buffer.

if (sourceBuffer.buffered.length > 0) //Check if there is some data already appended
{
    presentationTimeOffset = sourceBuffer.buffered.start(0);  //Find the earliest time in the  
                                                              //buffer     
    video.currentTime = presentationTimeOffset;               //Seek to the point
}

1.2.3	Start/Stop Playback

The play() and pause() methods of the video element play and pause the video, respectively.

	
1.3	Playback: Switching
	Provided some conditions are fulfilled (complete documentation needed), i.e.
1.	the codec family remains the same (a codec family here would be, for example, H.264/AVC. Differing encoding variations of H.264/AVC will belong to the same codec family), and
2.	media timeline is monotonically increasing,
	
	media data with differing quality (differing bitrate and/or resolution) can be appended to the source buffer if it follows its corresponding initialization data (e.g. moov box before a moof box for ISO BMFF media), and the resulting playback would be uninterrupted.
	
1.31.4	Teardown/Cleanup
1.3.11.4.1	Remove Source Buffer
SourceBuffer.remove()
