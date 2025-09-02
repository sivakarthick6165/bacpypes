BACNET Documentation  - SIVAKARTHICK B


The BACNET stands for (Building Automation and Control Network) is an communication protocol that enables the device to communicate with each other.
It is simply means communication with different device at same time .,for  example let consider a room in a room there are different kinds of devices like (fan,ac,light,etc) if we connect all the device under the same network then it is simple to communicate with it that is made easy with the BACNET.


--->What is inside the BACNET?

  The BACnet consist of (Devices,object,property)

1.Device:
                     The device is nothing but (AC,motor,light,door,etc)

2.Object:
                     The object is nothing but the parts of the Device(AC--->Temperature,
Fan--->speed)   

3.Property :
It consist of present value ,on/off status etc,.


Real time examples :
.Shopping mall
.Office Building
.Hospitals 
.Airports
.Industries

Sensors:
      The sensor play a major roll in the BACnet because the sensor will give some meaningful message from the device for some BACnet communication , the sensor simply means the one that sense something from the environment .

Sensors example---> Temperature sensor,monitor sensor(For finding movements)





Reading BACnet Data:
 
.To read the data from bacnet we need to use the python modules in my work I have use the BAC0
.To use the BAC0 first we need to import the BAC0 module (import BAC0)
.Then we need to connect with BAC0 as (bacnet=BAC0.connect())
.After the connection we need to discover the available device to work on it we can discover the device as (device=bacnet.whois())),then by using the printing statements we can easily print and see the device available

  Reading:

We can read the value from the device easily by using the read() function in the BAC0 , like (value = bacnet.read(‘1234 analogInput 1  presentvalue’) )  , if we print that value that particular object and it present values will be displayed ,like this we can print all the values of the device 



Different  types  of  data  values  in  the  bacnet:
 
.Analog Data(continuous value)---> Temperature,humidity,pressure
.Binary Data(on/off,true/false)
.Multi-stateData(low,medium,high/Auto,cool,heat) etc.,,

SSE(Server Sent Events)

The SSE is the Server Sent Event that allows the browser to get the live data without asking the browser again and again , in normal method we used to call the 






live values by the API for every 2 second or 1 second which takes too much time and ask again and again for the browser but if we use the SSE we can make it simple ,if 
we are using this we don’t want to save large amount of data in the data base because it occupies too much memory


Eg: 
      @app.route('/events')
def events():
    def generate():
        while True:
            yield f"data: {time.ctime()}\n\n"
            time.sleep(2)
return Response(generate(), mimetype='text/event-stream')

It will publish the End-point data

Browser side event data:  
<script>
  const source = new EventSource('/events');

  source.onmessage = function(event) {
    document.getElementById('live').innerText = event.data;
  };
</script>

<div id="live">Waiting for live data...</div>


              




MQTT(Message Queuing Telemetry transport):
    
The MQTT is the lightweight protocol which is used to communication
The MQTT revolves around the concepts of the publish,subscribe and broker.
The value can be publish to one topic the the subscriber can be subscribe to that topic by using the broker.
The real time example of the MQTT is post office, the letter will be published and that is subscribe by the one particular person then the delivery is made by the broker.
The broker that I used Mosquitto.

Publisher---->Broker---->Subscriber




Writing values:

For reading the values we have read() ad like that for writing the values we have write()
Example:
bacnet.write('192.168.0.10', 'analogOutput', 1, 'presentValue', 23.5)


Where,
  Write()--> method
192.168.0.10--->IP
analogOutput---> object
presentValue---> It tells the present state of values 
23.5----> The value to be change that is to write.

