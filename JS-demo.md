## create connection

in peer A (first browser):

``` js
const localConnection = new RTCPeerConnection()
 
// an event handler which specifies a function to be called when the icecandidate 
// event occurs on an RTCPeerConnection instance
localConnection.onicecandidate = e =>  {
console.log(" NEW ice candidnat!! on localconnection reprinting SDP " )
 console.log(JSON.stringify(localConnection.localDescription))
}

// Initiates the creation a new channel linked with the remote peer
const sendChannel = localConnection.createDataChannel("sendChannel");
 sendChannel.onmessage =e =>  console.log("messsage received!!!"  + e.data )
   sendChannel.onopen = e => console.log("open!!!!");
     sendChannel.onclose =e => console.log("closed!!!!!!");

// Initiates the creation of an SDP offer for the purpose of starting a 
// new WebRTC connection to a remote peer
localConnection.createOffer().then(o => localConnection.setLocalDescription(o) )
```

in peer B:

``` js
const offer = // sdp offer from peer A

const remoteConnection = new RTCPeerConnection()

remoteConnection.onicecandidate = e =>  {
console.log(" NEW ice candidnat!! on localconnection reprinting SDP " )
 console.log(JSON.stringify(remoteConnection.localDescription) )
}

 
remoteConnection.ondatachannel= e => {
      const receiveChannel = e.channel;
      receiveChannel.onmessage =e =>  console.log("messsage received!!!"  + e.data )
      receiveChannel.onopen = e => console.log("open!!!!");
      receiveChannel.onclose =e => console.log("closed!!!!!!");
      remoteConnection.channel = receiveChannel;
}


remoteConnection.setRemoteDescription(offer).then(a=>console.log("done"))

// create answer and send the answer to the client
// Initiates the creation an SDP answer to an offer received from a remote peer during 
// the offer/answer negotiation of a WebRTC connection
await remoteConnection.createAnswer().then(a => remoteConnection.setLocalDescription(a)).then(a=>
console.log(JSON.stringify(remoteConnection.localDescription)))
```

in peer A:

``` js
const answer = // sdp offer from peer B

localConnection.setRemoteDescription(answer)
```

## sending message

- from A:

    ``` js
    sendChannel.send("hi peer B")
    ```

- from B:

    ``` js
    remoteConnection.channel.send("hi peer A")
    ```