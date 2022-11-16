Here's how to install and run Poll Buddy on your computer:

## How to run the app
## Docker method
### Prerequisites
You will want to install both `Docker` and `Docker-Compose` [by following these instructions](https://docs.docker.com/get-docker/) for your operating system. Additionally, on Linux you may want to follow [these](https://docs.docker.com/engine/install/linux-postinstall/) steps if you don't want to use `sudo` every time you run a Docker command (recommended).

Important Note: Before running the app (before the `docker compose`, after the `git clone`), you also will want to duplicate (copy and paste) the `.env.example` files in `PollBuddy-Server/frontend` and `PollBuddy-Server/backend`. Name the duplicate files `.env`. (It is important to duplicate and rename them instead of *just* renaming these files so Git doesn't consider the files removed). If you need to make changes to these files to suit your environment, you can do that now, but for most people the defaults are likely sufficient. If you create a `.env` file, the app will fail to start. 

### Linux:
To run in a terminal:
```
git clone https://github.com/PollBuddy/PollBuddy
cd PollBuddy
docker compose -f docker-compose.dev.yml up -d --build
```

Note about `-d`: this option starts the Docker containers in the background, meaning that you can do other things on the terminal or even close it and the app will keep running. You can omit this if you want, but you will need to keep that terminal open for the app to remain running. This also shows the application logs in the terminal, which can be useful for development or debugging. See the [Contribution (Development) Guide](https://github.com/PollBuddy/PollBuddy/wiki/Contribution-(Development)-Guide) for more details. 

### Windows:
Clone repo in Github Desktop (or similar) or download the .zip file from the [repo web page](https://github.com/PollBuddy/PollBuddy/tree/master) by clicking the button that says `Code` and selecting the `Download ZIP` option.

Open the command prompt to the downloaded repo folder (hint: open in file explorer and then type `cmd` in the URL/Path bar at the top).

Run: `docker-compose up -d --build`.

Note about `-d`: this option starts the Docker containers in the background, meaning that you can do other things on the terminal or even close it and the app will keep running. You can omit this if you want, but you will need to keep that terminal open for the app to remain running. This also shows the application logs in the terminal, which can be useful for development or debugging. See the [Contribution (Development) Guide](https://github.com/PollBuddy/PollBuddy/wiki/Contribution-(Development)-Guide) for more details. 

### macOS:
Likely you'll want to follow the Linux directions, but this is an untested configuration and feedback is requested. Please open a PR or issue with changes if you'd like to see better directions here.

## Accessing the app
The Frontend is available at [http://localhost:7655](http://localhost:7655).

The Backend is available at [http://localhost:7655/api](http://localhost:7655/api).

The Reporting interface is available at [http://localhost:7655/reporting](http://localhost:7655/reporting).

The Database can be made available at `localhost:27017`. To do this, please use the development mode docker-compose file. See the [Contribution (Development) Guide](https://github.com/PollBuddy/PollBuddy/wiki/Contribution-(Development)-Guide) for more details. 

## Shutting down the app
If you used `-d` when running the app then run `docker-compose down`.

Otherwise, then hit `Ctrl-C` or simply close the terminal that the app is running in. 