# Development

Development for IB.ai can be relatively complicated, hence this page was created. It is presumed that the person reading this has sufficient experience in Java, Maven, Docker, etc. and that the programming aspects do not need to be elaborated upon.

# Modules

IB.ai is currently split up into three modules. The way the communication between the three works is simple. The root directory's Docker Compose will start the `bot` module, alongside with the required Redis database. It will load the configuration from the `env` folder. In there, the `api` module's endpoint can be specified. This makes it possible for both the `api` and `web` module to be hosted separately. Please note that while the `api` module has its own Docker Compose, the `web` module does not.

Listed is an overview of what each module does:

### api\*

This is the Node.js internal HTTP API. It was created so that we have the ability to take advantage of web technologies and Node libraries, thus broadening our future horizons. 

### bot

This is the main bot module for IB.ai. It is where all the code for the bot as well as a precompiled binary lies. Moreover, it is the only module (aside from root files) that is meant to be opened in IntelliJ after cloning the project (if you wish to use IntelliJ for JS and/or Python, you will need to manually add the other modules as well).

### web\*\*

This is the web interface for IB.ai, and is written in Python.

*\* Indicates that the module is production ready, but still in early development*.
*\*\* Indicates that the module is not production ready*.

# Local Development
Local development can be a little tricky with Docker and IntelliJ. Here's an example of how development could look like:
* Running the bot through IntelliJ's run system (injecting the config as environment variables in the configuration)
* Running a Docker container that serves as a database
* Running the Docker Compose for the API, if required

# Workflow
Here are the steps of local development to the service being in production:
### Locally ###
1) Write code and commit changes
2) Compile using Maven, and overwrite the binary
3) Pushing everything
4) If applicable, merging new changes into master

### On the server ###
5) `git pull` The new updates, or `git clone` the repository
6) `docker-compose --build -d up` To start the application
