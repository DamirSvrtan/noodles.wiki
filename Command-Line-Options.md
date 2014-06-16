If you're coming from the Rails world, commands run in the terminal for starting the server and similar should be familiar.

Noodles comes with three commands:

### Create a new application:

```bash
noodles new [APP_NAME]
```

With the <code>noodles new</code> command one can create the boilerplate folder structure of a Noodles application. 

The command takes one argument, the name of the new application. After generating the boilerplate code for the application, just navigate to the root application (i.e. <code>cd [APP_NAME]</code>) folder and start developing the application.

For more information on how a basic noodles folder structure looks like, take a look at:

### Start the server

```bash
noodles start
```

The noodles start command is used for starting the server at port 3000. 
It takes an additional parameter <code>port</code> on which you can specify a different port to run the application.

Example usage with a different port:
```bash
noodles start -port 3030
```

### Fire off the console!
```bash
noodles console
```

Noodles comes with a built in console for running application code in the terminal. Instead of IRB, it uses the powerful PRY command line behind the curtains and loads all the files required inside of the <code>config/init.rb</code> file. Since it uses PRY, there is the ability to do everything in the console as it would be when using regular PRY, such as browsing through various classes and looking at the source code as well as the documentation.

