## Sample Walkthrough

>**Required Tools**
>64-bit Windows PC (8.1 or later)
>Visual Studio 2015
>Unity 5.2 or later
>Git

### Slicing
>Slicing is the process of preparing our data for use in the Pyrite system.  We use the Pyrite command line interface to partition our mesh data and textures into smaller chunks for streaming.  A pre-requisite to slicing is having our mesh data available at various quality levels, which is easily done with the free Meshlab tool.  For this walkthrough however, we have provided license-free data for you to work with.

>Note: We will be using a sandbox folder located at d:\pyrite for all of these instructions.  Alter the commands as appropriate for your environment.

#####Get PyriteCLI binaries
Download the latest release build from https://github.com/PyriteServer/PyriteCli/releases and decompress.

##### Get the sample mesh data
Download and decompress the mesh data from our repository https://github.com/PyriteServer/PyriteCli/tree/master/SampleModel.

>The mesh data is provided as three quality levels of the same mesh file.  These files are all extremely small meshes by Pyrite standards, but their smaller sizes will dramatically reduce processing time, allowing you to test the process more quickly.



##### Process the meshes
Each of the three meshes must be processed into a different level of detail for the server.  Use the three provided processing commands as reasonable settings for the sample data.

>Tip: Each of the slicing commands specifies the number of divisions with -x (y and z are optional, since we specify cubical slicing with -c which forces equal slicing in all dimensions).  The texture is partitioned based on the -u and -v parameters, and all data is output into folders named L1, L2, and L3 respectively.  These represent three quality levels available to the server.  As the quality of input data increases, the density of our slicing increases accordingly.

>The -t parameter tells the slicer which texture to use, and the -p parameter specifies our output format, OpenCTM.

>For more details, try --help, or better yet, see the [wiki page on Usage](https://github.com/PyriteServer/PyriteCli/wiki/Usage).

```bat
cd d:\pyrite\PyriteCli

pyritecli -x 12 -u 6 -v 6 -p -c -t d:\pyrite\sample\model.jpg d:\pyrite\output\L1 d:\pyrite\sample\model_high.obj

pyritecli -x 6 -u 6 -v 3 -p -c -s 0.5 -t d:\pyrite\sample\model.jpg d:\pyrite\output\L2 d:\pyrite\sample\model_medium.obj

pyritecli -x 3 -u 3 -v 3 -p -c -s 0.25 -t d:\pyrite\sample\model.jpg d:\pyrite\output\L3 d:\pyrite\sample\model_low.obj
```
 On a modern desktop machine, this slicing may take 20 to 30 minutes.
 
### Server
##### Prepare the set configuration data
To serve this data in the Pyrite server, we must provide configuration about our specific data set, as well as a server configuration that specifies which sets should be loaded.

In the root of your output folder (d:\pyrite\output) create a file named index.json with the following contents:
```json
{
  "MinimumLod" : 1,
  "MaximumLod" : 3
}
```
This index.json tells the server how many levels of detail to expect.  We created levels 1, 2 and 3.

Next to your index.json, create another file named demosets.json with the following contents:
```json
[
    {
        "name": "sample",
        "versions": [
            {
                "name": "V1",
                "url": "file://D:/pyrite/output/index.json"
            }
        ]
    }
]

```
Be sure to update the URL appropriately to point to your index.json.  Note that this is an array of sets, which contain an array of versions.  A single server instance can serve any number of versions of any number of sets.

##### Clone the server

Clone the PyriteServer repo
```bat
mkdir d:\pyrite\PyriteServer
cd d:\pyrite\PyriteServer
git clone https://github.com/PyriteServer/PyriteServer.git
```

##### Configure the server
After cloning open PyriteServer.sln with Visual Studio 2015.

We'll need to enter the location of our demosets.json in the **web.config**.  Open the web.config and enter the correct path for the SetRootUrl.

```xml
    <add key="SetRootUrl" value="file://D:/pyrite/output/demosets.json" />
```
>Tip: This can point to a local file, as in the example, or to a blob in Azure.  If you provide an Azure URL we look at the "Storage" App Setting for an Azure Storage connection string and dynamically handle authentication for all URL's if we find it.

##### Run and test the server

Ensure PyriteServer is your default project, and **run the server** from Visual Studio.  It should launch your default browser to our basic server UI.

![enter image description here](https://raw.githubusercontent.com/stefangordon/case-studies/gh-pages/images/2015-09-10-Pyrite3D-Overview_images/discover_sets.png)

>This server browser UI demonstrates some of the basic RESTful API calls and lets you navigate your dataset.  Press "Send Request" to enumerate loaded sets, and your Sample set should be returned.  You can then drill into the set's versions and metadata.

### Client
##### Stream your mesh to Unity

Clone the Unity demo application repo and open in Unity3D.
```bat
mkdir d:\pyrite\client
cd d:\pyrite\client
git clone https://github.com/PyriteServer/PyriteDemoClient.git
```

Configure the provided "Sample" scene
1. Double click Scenes->Sample in the Project explorer
2. Click "CubeContainer" in the scene hierarchy to expose the properties inspector for the Pyrite Loader script
3. Set Server Options->Pyrite Server to local url http://localhost:29567/
4. Set Set Options->Model Version - V1
5. Set Set Options->Set Name - Sample
6. Run!

Here it is in pictures -

![enter image description here](https://raw.githubusercontent.com/stefangordon/case-studies/gh-pages/images/2015-09-10-Pyrite3D-Overview_images/find_scene.png)
![enter image description here](https://raw.githubusercontent.com/stefangordon/case-studies/gh-pages/images/2015-09-10-Pyrite3D-Overview_images/find_container.png)
![enter image description here](https://raw.githubusercontent.com/stefangordon/case-studies/gh-pages/images/2015-09-10-Pyrite3D-Overview_images/set_props.png)
![enter image description here](https://raw.githubusercontent.com/stefangordon/case-studies/gh-pages/images/2015-09-10-Pyrite3D-Overview_images/what_you_get.png)
