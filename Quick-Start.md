

## Introduction

In this topic, we'll:

* create a basic Zetta project, 
* start the Zetta server, and 
* call the Zetta device API. 

It's the Zetta version of "Hello, World!". Later, we'll build out our basic Zetta project with more functionality. 

## Install Node.js and npm

You need to have Node.js and NPM (Node Package Manager) installed on your system. If you do not have this software, follow these steps:

Go to the Node.js download site and follow the installation instructions for your system. The download installs both Node.js and npm.

Verify that the node and npm commands are in your path. For example, the `-v` flag prints the current software version: 

```bash
  node -v
    <version number>
      
  npm -v
    <version number>
```


## Create a Zetta project

1. Create a new directory called hello-link.

2. cd to the directory.

3. Execute this command to create a new Node.js project: 

    `npm init`

4. Hit return several times to accept all the defaults.

5. Install the zetta Node.js module.  

    `npm install zetta --save`


You now have a bare-bones Zetta project containing a node_modules directory and a package.json file. Next, we'll configure the Zetta server.

## Configure the Zetta server

Zetta is installed with an HTTP server that you can run locally as a Zetta hub or deploy to the Cloud. Hub servers and Cloud servers can be linked, providing world-wide internet access to devices configured with Zetta. For now, we'll set up a simple server file and run it locally. 

1. Be sure you're in the hello-link directory.

2. In a text editor, create a new file called server.js, and copy this code into it:

  ```js
  var zetta = require('zetta');

  zetta()
    .name('FirstName LastName')
    .listen(1337, function(){
       console.log('Zetta is running at http://127.0.0.1:1337');
  });
  ```


3. Replace `'FirstName LastName'` with `'Hello Zetta'`. This string is the name of the server, and you can call it whatever you wish. 

  ```js
  var zetta = require('zetta');

  zetta()
    .name('Hello, Zetta!')
    .listen(1337, function(){
       console.log('Zetta is running at http://127.0.0.1:1337');
  });
  ```


4. Save the file.

You now have the most basic Zetta server hub possible! Let's test it.

## Start the server

In the `hello-link` directory, enter this command: 

`node server.js`

You'll see output like the following, indicating that the server is running:

```
Aug-26-2015 09:05:53 [server] Server (Hello Zetta) Hello Zetta listening on http://127.0.0.1:1337
Zetta is running at http://127.0.0.1:1337
```


## Call the Zetta API

Now that the server is running, let's hit it's root URL in a browser. The server responds with a JSON object that describes the current state of the Zetta API: its links and the actions that it can perform. The primary consumers of Zetta APIs are IoT app developers, the folks who build web and mobile apps. At this point, our API doesn't do much, but as we start adding devices to the server, it will expand to support those devices. 

**Key point:** The Zetta API is a built-in, out-of-the-box feature of Zetta. It automatically generates APIs for devices that you add. These APIs can be deployed in the Cloud allowing any authorized user to interact with the devices from anywhere in the world. 

In a separate terminal window, enter the following cURL command. If you don't have cURL installed, it's a good idea to obtain it. Or, you can use a REST client like Postman or Advanced REST Client to call the API.

`curl http://127.0.0.1:1337`

The server returns a JSON object for the root class of the API:
The Zetta API conforms to the Siren hypermedia specification. We'll discuss this API in more detail in the topic "Understanding the Zetta REST API".

```json
{
  "class": [
    "root"
  ],
  "links": [
    {
      "rel": [
        "self"
      ],
      "href": "http://localhost:1337/"
    },
    {
      "title": "Hello, Zetta!",
      "rel": [
        "http://rels.zettajs.io/server"
      ],
      "href": "http://localhost:1337/servers/Hello%20Zetta"
    },
    {
      "rel": [
        "http://rels.zettajs.io/peer-management"
      ],
      "href": "http://localhost:1337/peer-management"
    }
  ],
  "actions": [
    {
      "name": "query-devices",
      "method": "GET",
      "href": "http://localhost:1337/",
      "type": "application/x-www-form-urlencoded",
      "fields": [
        {
          "name": "server",
          "type": "text"
        },
        {
          "name": "ql",
          "type": "text"
        }
      ]
    }
  ]
}
```


## Follow the /servers link

If you follow the `/servers` link (in the links part of the JSON), it returns the API for the "Hello World" server. That is, it's the API for whatever entities and actions are attached to the named server. This is the link an app developer would follow to discover what this instance of Zetta can do. Try hitting this link:


`http://localhost:1337/servers/Hello%20Zetta`


At this time, no devices are attached to the server; therefore, the entities array is empty. Note, for now, that the API has a query-devices action. In the next part of the tutorial, we'll see what happen when we add a device driver to the server and then query for it. 

```json
{
  "class": [
    "server"
  ],
  "properties": {
    "name": "Hello Zetta"
  },
  "entities": [],
  "actions": [
    {
      "name": "query-devices",
      "method": "GET",
      "href": "http://localhost:1337/servers/Hello%20Zetta",
      "type": "application/x-www-form-urlencoded",
      "fields": [
        {
          "name": "ql",
          "type": "text"
        }
      ]
    }
  ],
  "links": [
    {
      "rel": [
        "self"
      ],
      "href": "http://localhost:1337/servers/Hello,%20Zetta!"
    },
    {
      "rel": [
        "http://rels.zettajs.io/metadata"
      ],
      "href": "http://localhost:1337/servers/Hello%20Zetta/meta"
    },
    {
      "rel": [
        "monitor"
      ],
      "href": "ws://localhost:1337/servers/Hello%20Zetta/events?topic=logs"
    }
  ]
}
```


## Summary

Congratulations! You've built a functioning Zetta hub. In the next part of the tutorial, we'll wire up a mock device driver that implements a simple state device (on/off switch). Then, we'll take a look at the API for that device, which lets a client app turn the device on and off.

