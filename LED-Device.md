
## Introduction

In this topic we'll walk through the steps to create a very basic Zetta device. 

A Zetta device is software that models state and behavior for a physical device, such as an LED, a photocell, a robot arm, a car, or anything else you want to be able to control with a web API. 

##About the device programming interface

Zetta device drivers are written in Node.js (JavaScript). For many device platforms, such as Beaglebone Black and Edison, Node.js modules are easy to obtain and allow you to program your Zetta device directly and intuitively. For example, the BoneScript module provides a Node.js interface to Beagle devices, such as BeagleBone Black. 

<Talk about this more -- what if the device doesn't have a JavaScript interface. What if it's C and the device maker is a C programmer? Is there a list of existing device interfaces for Node?>

### Use a REST client

You'll have the best experience with this tutorial if you have a REST client like Postman or Advanced REST Client to try out the Zetta-generated REST APIs. These kinds of REST clients render responses with links you can click, making it easy to exercise a REST API. If you want to use cURL, you can try a utility, like the python JSON formatter that allow you to output readable results. For example:

`curl http://localhost:3000 | python -m json.tool`

### Start from the beginning

Let's start with a new Zetta project. The best thing to do is follow the simple instructions in the first tutorial topic: Hello, Zetta!

Here's a shorthand list of the steps:

1. mkdir myproject

2. cd myproject

3. npm init (and press return several times to create a default project)

4. npm install zetta --save

5. Create a file called server.js and add this code to it and save it:

  ```js
    var zetta = require("zetta");
    var led = require("zetta-led-mock-driver");

    zetta()
     .name("Device Tutorial")   
     .listen(3000, function(err) {
       console.log("Zetta server is running on port 3000");
     });
  ```

6. node server.js

7. If you see this output in the terminal, you're good to go:

  ```
  Sep-10-2015 15:20:12 [server] Server (Device Tutorial) Device Tutorial listening on http://127.0.0.1:3000
  Zetta server is running on port 3000
  ```


### Create the simplest device

Now that we have a functioning Zetta server, let's create the simplest possible device possible and configure the Zetta server to find the device. As you'll see, this basic pattern requires only a few lines of code. From this starting point, we can build a more interesting device. 

1. cd to the Zetta project you created, as explained above.

2. Create a new file called `device.js`.

3. Copy this code into the file and save it: 

  ```
  var util = require('util');
  var Device = require('zetta').Device;

  var Dev = module.exports = function DeviceDriver() {
    Device.call(this);
  }

  util.inherits(Dev, Device);

  Dev.prototype.init = function(config) {
    config
      .type(fake-device)
  };
  ```
  
4. Open the `server.js` file and add this line at the top: 
  
  `var DEVICE = require("./device.js");`

5. Now, use the fake device by calling `.use(DEVICE)` on the `zetta()` object. Your server code should look like this: 

  ```
  var zetta = require("zetta");
  var DEVICE = require("./device.js");

  zetta()
     .name("Device Tutorial")
     .use(DEVICE)
     .listen(3000, function(err) {
       console.log("Zetta server is running on port 3000");
     });
  ```


6. Start the server: node server.js. You will see this output in the terminal: 

  ```
  Sep-10-2015 15:27:10 [scout] Device (fake-device) 1d93c7b1-aa00-488f-b738-a9116f33efb7 was discovered
  Sep-10-2015 15:27:10 [server] Server (Device Tutorial) Device Tutorial listening on http://127.0.0.1:3000
  ```


#### Summary

With just a few lines of code, you have a running Zetta server that has discovered the simple device you wrote. The file `device.js` illustrates the basic pattern you'll see for all Zetta devices:

* Require the util and zetta npm modules.

* Export a function that inherits from zetta().Device

* Write an init() function that takes a DeviceConfig object. As you'll see, there are many more methods you can call on the DeviceConfig object for setting device state, configuring state transitions, mapping state transitions to functions, streaming data, and more.

So far, our device doesn't do anything, but we'll add code fix that next. We'll configure a mock device that blinks a mock LED. Once you understand how the mock device operates, wiring up a real device, such as an LED that blinks via Beaglebone Black hardware, is fairly easy. We'll show you how to do that in another tutorial. 

## Configure the device

1. In a text editor, open device.js:

  ```js
  var util = require('util');
  var Device = require('zetta').Device;


  var Dev = module.exports = function DeviceDriver() {
    Device.call(this);
  }

  util.inherits(Dev, Device);

  Dev.prototype.init = function(config) {
    config
      .type(fake-device)
  };
  ```

2. Let's make a few changes and call some new methods on the DeviceConfig object:

    1. Change the type from fake-device to led.

    2. Set the initial state of the device to off: .state('off')

    3. Give the device a name: .name(led)

    4. Tell the device what transitions it allows for a particular state. In the case of an LED, when the state is "off", allow it to transistion to "on", and vice versa. We express these transitions as follows:

      ```js
      .when('off', { allow: ['turn-on'] }) 
      .when('on', { allow: ['turn-off'] }) 
      ```

      As we'll see, these transitions will show up as "actions" in the device API. 

    5. Now, we map these allowable transitions to functions that control the device. For now, we'll set these to null and take a quick look at how the API has changed. We'll write the function code in the next section. 

        Note: All of the methods for the DeviceConfig class are documented in the "Device refererence". 

    6. Make sure your code looks like this:

      ```js
      var util = require('util');
      var Device = require('zetta-device');

      var LED = module.exports = function(led) {
        Device.call(this);
      };
      util.inherits(LED, Device);

      LED.prototype.init = function(config) {
        config
          .type('led')
          .state('off')
          .name('led')
          .when('off', { allow: ['turn-on'] })
          .when('on', { allow: ['turn-off'] })
          .map('turn-on', null)
          .map('turn-off', null);
      };
      ```

3. Save the file. 

4. Start the server: `node server.js` 

5. In a REST client tool such as Postman or Advanced REST Client, hit the server URL: `http://localhost:3000`

6. Find the servers link and hit it: `http://localhost:3000/servers/Device%20Tutorial` 

7. Now, find the href link in the led device entity. Follow this link. It takes you to the API for the device, which will include the available actions the device can take. It should look something like this: `http://localhost:3000/servers/Device%20Tutorial/devices/6fe9f109-9778-41be-9de9-c6e46b652cce`

    Notice the properties attribute indicates the current state is "off". And the available action that can be performed on this device is "turn-on". 
    ```js
      {
        "class": [
            "device",
            "led"
        ],
        "properties": {
            "id": "6fe9f109-9778-41be-9de9-c6e46b652cce",
            "name": "led",
            "type": "led",
            "state": "off"
        },
        "actions": [
            {
                "class": [
                    "transition"
                ],
                "name": "turn-on",
                "method": "POST",
                "href": "http://localhost:3000/servers/Device%20Tutorial/devices/6fe9f109-9778-41be-9de9-c6e46b652cce",
                "fields": [
                    {
                        "name": "action",
                        "type": "hidden",
                        "value": "turn-on"
                    }
                ]
            }
        ]
    ```


Next, we'll implement the methods for turning the LED on and off. Then, we can use the API to execute those methods. 

## Implement the transition functions

1. Open `device.js` in an editor. 

2. At the bottom of the file, add these two methods:

    ```js
    Dev.prototype.turnOn = function(cb) {
      this.state = 'on';
      cb();
    };

    Dev.prototype.turnOff = function(cb) {
      this.state = 'off';
      cb();
    };
    ```

3. Now, edit the map() methods, replacing null with these method names: .

    ```js
    map('turn-on', this.turnOn)
    .map('turn-off', this.turnOff)
    ```

4. Go back to your REST client and walk back through the links, starting with http://localhost:3000, then the servers link http://localhost:3000/servers/Device%20Tutorial, and then the link for the device, http://localhost:3000/servers/Device%20Tutorial/devices/6fe9f109-9778-41be-9de9-c6e46b652cce. 

5. You can see in the response, that the current state is "off", and the transition action "turn-on" is available. To execute this action, you need to form a POST request. Here's how you can make the request in cURL (although your actual device ID will be different):

    `curl -i -X POST http://127.0.0.1:1337/servers/Hello%20Zetta/devices/e6f5b480-e96e-4fdc-8718-91aeb0234c99 -d ‘action=turn-on’`

6. Check out the response. Notice that the transition has changed from turn-on to turn-off:

  ```js
  "actions": [
          {
              "class": [
                  "transition"
              ],
              "name": "turn-off",
              "method": "POST",
              "href": "http://localhost:3000/servers/Device%20Tutorial/devices/6fe9f109-9778-41be-9de9-c6e46b652cce",
              "fields": [
                  {
                      "name": "action",
                      "type": "hidden",
                      "value": "turn-off"
                  }
              ]
          }
      ]
  ```


####Summary

In this part, we walked through the steps for wiring up a mock device that switches state on and off. We saw how you can interact with the divice through it's RESTful Web API. Client app developers can code apps that call this API to control the device. Next, we'll look at how a "real" device might look. 

## Wiring up an LED blinker for a Beaglebone Black

The mock device we just wired up shows you most of what you need to know to code Zetta devices. The basic pattern will be the same no matter what kind of device you wish to control. It helps if the device you want to control happens to have a Node.js API that you can write to. This is the case with BeagleBoard devices, like the BeagleBone Black. 

![alt text](./images/bb.png)
![](https://github.com/WWitman/zetta/wiki/images/bb.png)

BeagleBoard has a Node.js module called BoneScript that you can install and use directly in your Zetta device code. BoneScript is a JavaScript API that interacts with the BeagleBone platform. Let's take a look at a basic implementation. 


>To actually try the code in this section of the tutorial, you need a Beaglebone Black device. BoneScript is designed to be installed and run on the BeagleBone. 

Here's the source code for a basic device that uses BoneScript to control an LED through a Beaglebone Black controller. You can see it is similar to the mock device. The same patterns are used. The main difference is that BoneScript methods are used in the turnOn/turnOff functions to specify pin numbers and modes and to turn the voltage up or down, causing the LED to turn on or off. You can read the documentation for the two main BoneScript methods used in this sample: digitalWrite() and pinMode() on the BeagleBone website. 

```js
var Device = require('zetta').Device;
var util = require('util');
var bone = require('bonescript');

var LED = module.exports = function(pin) {
  Device.call(this);
  this.pin = pin;
};
util.inherits(LED, Device);

LED.prototype.init = function(config) {
  config
    .type('led')
    .name('LED ' + this.pin)
    .state('off')
    .when('off', { allow: ['turn-on']})
    .when('on', { allow: ['turn-off'] })
    .map('turn-on', this.turnOn)
    .map('turn-off', this.turnOff);
    
  //Everything is off to start
  bone.pinMode(this.pin, bone.OUTPUT);
  bone.digitalWrite(this.pin, 0);
};

LED.prototype.turnOn = function(cb) {
  bone.digitalWrite(self.pin, 1);
  this.state = 'on';
  cb();
};

LED.prototype.turnOff = function(cb) {  
  bone.digitalWrite(this.pin, 0);
  this.state = 'off';
  cb();
};
```


## Next steps

Talk about where to go next... 
