# How to create a tutorial

## HTML documentation pages
### Setting up your environment
1. Install [NodeJS](http://nodejs.org/download)
2. Install [Git](http://git-scm.com/downloads)
3. Open a command window and run the following command:  
`> npm install -g harp`

### Create a fork
1. Create your own fork of the [ot4i.tutorials](https://github.com/ot4i/ot4i.tutorials) repository to work from. This contains the src directory where the Harp templates live.
2. Clone the fork to your local machine.

### Run Harp
1. Open a command window within the src directory and type the following (you can change the port by specifying `-port xxxx`):  
`> harp server`  
You should see the following text:  
    `------------`    
    `Harp v0.14.0 – Chloi Inc. 2012–2014`   
    `Your server is listening at http://localhost:9000/`    
    `Press Ctl+C to stop the server`   

2. Point your browser at [http://localhost:9000/tutorialExample/en/details](http://localhost:9000/tutorialExample/en/details)    
This corresponds to the details.ejs template file in the tutorialExample directory, and [http://localhost:9000/tutorialExample/en/steps](http://localhost:9000/tutorialExample/en/steps) corresponds to steps.ejs.  
In general, you can point your browser at a URL that corresponds to a .ejs file beneath that point. Harp compiles the HTML on the fly for rendering without restarting the server.

### Start creating your tutorial
1. Create a copy of the tutorialExample directory and change the name.
2. Edit the first line of details.ejs and steps.ejs to replace tutorialExample with your directory name  
`<% var thisTutorial = public.tutorialExample.en._data %>`
3. Edit _data.json with all the text content for your tutorial.
4. You can check the rendering of your tutorial pages on the Harp server http://localhost:9000/\<yourTutorial\>/en/steps

### Generate the HTML pages
1. From the command line, run  
`> harp compile [src-dir] [out-dir]`  
For example:  
`> harp compile . ../static20150327`

## PI file
[Draft - advice, required structure?]  
1. Export a PI file with your message flow, resources, and BAR file.

## Next steps
[Draft]  
1. [Create new repository - or get someone with access to do so - on ot4i with your tutorial HTML pages and PI file.]  
2. Update repo_metadata.json by creating a fork of ot4i.github.io, making your changes to include your tutorial, and then issuing a pull request.

#### Notes

In the `section`, `steps`, and `substeps` text, you can insert images that are hosted on ot4i. For example:
* Start Flow exerciser icon: ![Start Flow exerciser](http://ot4i.github.io/ot4i.tutorials/dist/images/icons/iib/startFlowExerciser.png)  
`<img src='http://ot4i.github.io/ot4i.tutorials/dist/images/icons/iib/startFlowExerciser.png' alt='Start Flow exerciser' />`  
* Return flow to edit mode icon: ![Return flow to edit mode](http://ot4i.github.io/ot4i.tutorials/dist/images/icons/iib/stopFlowExerciser.png)  
`<img src='http://ot4i.github.io/ot4i.tutorials/dist/images/icons/iib/stopFlowExerciser.png' alt='Return flow to edit mode' />`
* Send Message icon: ![Send message](http://ot4i.github.io/ot4i.tutorials/dist/images/icons/iib/sendMessage.png)  
`<img src='http://ot4i.github.io/ot4i.tutorials/dist/images/icons/iib/sendMessage.png' alt='Send message' />`
* View path icon: ![View path](http://ot4i.github.io/ot4i.tutorials/dist/images/icons/iib/viewPath.png)  
`<img src='http://ot4i.github.io/ot4i.tutorials/dist/images/icons/iib/viewPath.png' alt='View path' />`
* Change perspective icon: ![Change perspective](http://ot4i.github.io/ot4i.tutorials/dist/images/icons/iib/changePerspective.png)  
`<img src='http://ot4i.github.io/ot4i.tutorials/dist/images/icons/iib/changePerspective.png' alt='Change perspective' />`
* DFDL test 'play' icon: ![DFDL test play](http://ot4i.github.io/ot4i.tutorials/dist/images/icons/iib/dfdlTestPlay.png)  
`<img src='http://ot4i.github.io/ot4i.tutorials/dist/images/icons/iib/dfdlTestPlay.png' alt='DFDL test play' />`
* DFDL inherited property icon: ![DFDL test play](http://ot4i.github.io/ot4i.tutorials/dist/images/icons/iib/dfdlInheritedProperty.png)  
`<img src='http://ot4i.github.io/ot4i.tutorials/dist/images/icons/iib/dfdlInheritedProperty.png' alt='DFDL inherited property' />`