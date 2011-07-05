# RTC API Proposal

The [WhatWG proposal](http://www.whatwg.org/spec/web-apps/current-work/webrtc.html) for real time media streams presents many fine ideas, as does [an extension](https://hg.mozilla.org/users/rocallahan_mozilla.com/specs/raw-file/tip/StreamProcessing/StreamProcessing.html) to the Streams API presented in that document (as proposed to the W3C audio working group). This proposal builds on those two documents to present an API for media capture and transmission in web browsers.

The primary motivations for this document are:

1. Some use-cases are not satisfied with either of the earlier proposals.
2. Some aspects of earlier proposals are amenable to simplification, and others may present unique implementation challenges, which this proposal takes into account.
3. Firefox already supports a rich Audio API for manipulating streams and we would like to ensure that subsequent work on video and real time communication plays well with other media APIs.

# Use cases

For purposes of designing this API, we present the following use-cases. We omit the use-cases that do not pertain to the RTC working group (such as local-only media capture or audio processing), but it suffices to state that from an implementation perspective, it is important to consider all media-related APIs for coherence, and that the API proposed in this document does take those use-cases into account, even though they are not presented here.

* Simple video and voice calling site
* Broadcasting real time video & audio streams
* Browser based MMORPG that enables player voice communication (push to talk)
* Video conferencing between 3 or more users (potentially on different sites)
* [Fill in more use cases from IETF document]

# API Specification

The API proposed in this section is intended to be the baseline that should be provided by the browser and to give web applications the maximum amount of flexibility. Some use-cases (such as a simple video chat application) may be fulfilled by a simpler API more intuitive to web developers; however, it is hoped that such an API may be built on top of the proposed baseline. We do not preclude that a simpler API be specified by the working group, but suggest that it be mandatory for browsers to implement the following specification to ensure that all targeted use-cases are satisfied.

We split the specification into three distinct portions for clarity: definition of media streams, obtaining device access, and establishing peer connections. Implementation of all three sections are required for an end-to-end solution satisfying all the use-cases targeted.

## Media streams

A media stream is an abstraction over a particular window of time-coded audio or video data (or both). The time-codes are in the stream's own internal timeline. The internal timeline can have any base offset but always advances at the same rate as real time. Media streams are not seekable in any direction.

    interface MediaStream {
        readonly attribute DOMString label;
        readonly attribute double currentTime;

        MediaStreamConfig config;
        MediaStreamRecorder record();

        const unsigned short LIVE = 1;
        const unsigned short BLOCKED = 2;
        const unsigned short ENDED = 3;
        readonly attribute unsigned short readyState;

        attribute Function onReadyStateChange;   
        StreamProcessor createProcessor(in Worker optional DOMWorker);
    }

When the readyState of a media stream is LIVE, the window is advancing in real-time. When the state is BLOCKED, the stream does not advance (the user-agent may replace this with silence until the stream is LIVE again); and ENDED implies no further data will be received on the stream. Every stream has an associated configuration:

     interface MediaStreamConfig {
         readonly attribute boolean audio;
         readonly attribute boolean video;
         readonly attribute MediaBuffer buffer;

         readonly attribute double volume;
         void setVolume(in double volume, in double optional startTime, in double optional duration);
     }

The audio attribute is set if the stream carries audio data, and the video attribute is set if it carries video data (if both are set, audio & video are both included in the video buffer, depending on the encapsulation format). MediaBuffer allows web applications to access the underlying media data:

    interface MediaBuffer {
        readonly attribute DOMString type; // "ogg/vorbis" (audio only), "webm/vp8" (video only) or "ogg/vorbis/theora" (both audio & video)
        Object getBufferData(args); // codec specific (may return the next Ogg packet in the stream, for example)
    }

Streams can be associated with existing HTML media elements such as &lt;video&gt; and &lt;audio&gt;, and video streams with &lt;canvas&gt;. Each of these tags may serve as either the input or output for a media stream, by setting or getting the stream attribute as appropriate.
 
    partial interface HTMLMediaElement {
        attribute MediaStream stream;
    };
    partial interface HTMLCanvasElement {
        attribute MediaStream stream;
    };

Streams can be recorded to files, which can then be accessed via the DOM File APIs:

    interface MediaStreamRecorder {
        void getRecordedData(in BlobCallback callback);
    };
    interface BlobCallback {
        void handleEvent(in DOMString type, in Blob blob);
    };

The type argument passed to the BlobCallback is of the format "&lt;container&gt;/&lt;audio_codec&gt;[/&lt;video_codec&gt;]", for example "ogg/vorbis", "webm/vp8/vorbis", or "raw//i420". (This is the same format for the type attribute in MediaBuffer).

## Device access

MediaStreams can be obtained from &lt;video&gt;, &lt;audio&gt; and &lt;canvas&gt; elements; but they can also be obtained from a user's local media devices such a webcam or microphone:

    interface NavigatorMedia {
        void getMediaStream(in DOMString options, in NavigatorMediaSuccessCallback successCB, in NavigatorMediaErrorCallback optional errorCB);
    };
    Navigator implements NavigatorMedia;
    
    interface NavigatorMediaSuccessCallback {
        void handleEvent(in MediaStream stream);
    };
    
    interface NavigatorMediaErrorCallback {
        const unsigned short PERMISSION_DENIED = 1;
        const unsigned short RESOURCE_BUSY = 2;
        const unsigned short RESOURCE_UNAVAILABLE = 3;
        void handleEvent(in error);
    };

The options argument is a string of comma-separated values, each of which is itself a list of tokens separated by '/', the first token of which is from the following list:

* "audio": The provided media needs to include audio data.
* "video": The provided media needs to include video data. The token can be followed by either "front" or "back" to indicate preference for which camera to use.

For example "audio" requests only an audio stream from the user's microphone, and "audio,video/front" requests a video stream from the user's front facing camera. The user-agent must return a MediaStream, with a label and a MediaStreamConfig set to the appropriate values.

## Peer connections

A peer connection provides a UDP channel of communication between two user-agents.

    interface PeerConnection {
        const unsigned short NEW = 0;
        const unsigned short NEGOTIATING = 1;
        const unsigned short ACTIVE = 2;
        const unsigned short CLOSED = 3;
        readonly attribute unsigned short readyState;

        void addLocalStream(in MediaStream stream);
        void removeLocalStream(in MediaStream stream);
        readonly attribute MediaStream[] localStreams;
        readonly attribute MediaStream[] remoteStreams;

        void close();
        void connect();
        void send(in DOMString text);

        attribute Function onMessage;
        attribute Function onRemoteStreamAdded;
        attribute Function onRemoteStreamRemoved;
        attribute Function onReadyStateChange;
    };
    
    interface NavigatorPeerConnection {
        PeerConnection createPeerConnection(in DOMString configuration);
    };
    Navigator implements NavigatorPeerConnection;

The configuration string gives the address of a STUN or TURN server used to establish the connection.

# Examples

Simple video calling between two users A and B:

    // User-agent A & B both execute:
    <video id="localPreview"/><video id="remoteView"/>
    <script>
    navigator.getMediaStream("audio,video/back", function(stream) {
        document.getElementById("localPreview").stream = stream;
        var conn = navigator.createPeerConnection("STUN foobar.net:3476");
        conn.addLocalStream(stream);
        conn.onRemoteStreamAdded = function(remoteStream) {
            document.getElementById("remoteView").stream = remoteStream;
        };
        conn.connect();
    });
    </script>

Broadcasting real-time video & audio streams:

    // This code runs on the "server". Some other part of the web page magically paints the game to the canvas
    <canvas id="hockeyGame"/>
    <script>
    var conn = navigator.createPeerConnection("TURNS example.org");
    conn.addLocalStream(document.getElementById("hockeyGame").stream);
    conn.connect(); 
    </script>

    // All clients subscribing to the broadcast run this code.
    // TURN server does the job of initiating onRemoteStreamAdded for every client?
    <video id="gameStream"/>
    <script>
        var conn = navigator.createPeerConnection("TURNS example.org");
        conn.onRemoteStreamAdded = function(stream) {
            document.getElementById("gameStream").stream = stream;
        };
        conn.connect();
    </script>

Browser based MMORPG that enables player voice communication (push to talk):

    // All players
    <button id="ptt"/>
    <audio id="otherPlayers"/>
    <script>
    var mixer;
    var worker = new Worker("muxer.js");
    navigator.getMediaStream("audio", function(stream) {
        var conn = navigator.createPeerConnection("STUNS game-server.net:3345");
        conn.addStream(stream);

        conn.onRemotetreamAdded = function(remoteStream) {
            if (!mixer) mixer = remoteStream.createProcessor(worker); // StreamProcessor API TBD
            else mixer.addInput(remoteStream);
        };
        conn.connect();

        var streaming = false;
        document.getElementById("ptt").onclick = {
            if (!streaming) {
                streaming = true;
                stream.readyState = stream.LIVE;
            } else {
                streaming = false;
                stream.readyState = stream.BLOCKED;
            }
        };
    });
    document.getElementById("otherPlayers").stream = mixer.outputStream;


