
## Prerequisites

Before you start, ensure you have the following:

1. **Node.js and npm**: Neuroglancer requires Node.js (which includes npm, the Node package manager). You can download and install Node.js from [nodejs.org](https://nodejs.org/).

## Starting Neuroglancer locally

### 1. Clone the Neuroglancer Repository

Open a terminal or command prompt and run the following command to clone the Neuroglancer repository from GitHub:

```bash
git clone https://github.com/google/neuroglancer.git
```

Navigate to the Neuroglancer directory:

```bash
cd neuroglancer
```

### 2. Install Dependencies

Run the following command to install the necessary dependencies using npm:

```bash
npm install
```

This command installs all required packages specified in `package.json`.

### 3. Build Neuroglancer

Neuroglancer needs to be built before you can run it. Use the following npm command to build the project:

```bash
npm run build
```

This command compiles the source code and prepares the application for local execution.

### 4. Start the Neuroglancer Server

After building Neuroglancer, you can start the local server with the following command:

```bash
npm run dev-server
```

By default, this will start the server on port 8080.

Open your web browser and go to `http://localhost:8080`. You should see the Neuroglancer interface, and you can start using it to visualize your datasets.

For more advanced usage and configuration options, refer to the [Neuroglancer documentation](https://github.com/google/neuroglancer).


## Starting Python file server

> Neuroglancer relies on [cross-origin requests](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) to retrieve data from third-party servers. As a security measure, if an appropriate Access-Control-Allow-Origin response header is not sent by the server, browsers prevent webpages from accessing any information about the response from a cross-origin request. In order to make the data accessible to Neuroglancer, you may need to change the cross-origin request sharing (CORS) configuration of the HTTP server.

The neuroglancer library has a [utility script](https://github.com/google/neuroglancer/blob/3efc90465e702453916d2b03d472c16378848132/cors_webserver.py) to help handle the CORS issue for local environment. 

```bash
python cors_webserver.py 
```
This should start up the server on port 9000 by default. You can reference any file in the directory with the url prefix http://127.0.0.1:9000/ .

The port can be updated using `-p` or `--port`. To start the server on port 5000, the following can be used.

```bash
python cors_webserver.py -p 5000
```

Similarly, you can specify the local directory where your image volumes and annotation are available using `-d` or `--directory`. 

```bash
python cors_webserver.py --directory ~/test_data
```

## Alternative Python file server

A generic CORS webserver as above works well for most purposes, but can fail to correctly serve some data types at times. If the data isn't showing, but you expect it should, try using a different local server. For example, `cloudvolume` provides one:

```
from cloudvolume import CloudVolume

FILEPATH = (
    r"file://path-to-precomputed-data"
) # The one that contains the info file

cv = CloudVolume(FILEPATH)
cv.viewer(port=1031)
```

And then `precomputed://http://localhost:1031` would be an accessible source in neuroglancer.
