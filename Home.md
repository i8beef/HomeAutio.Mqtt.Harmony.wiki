# Docker command

The command below will run a container with the following configuration:

1. Allow Docker to manage restarting the container on exit.
2. Run container as user with ID 1000.
3. Run in interactive mode (-it).
4. Mount config file appsettings.json in readonly mode. Note, you might want to run this initially without the ro to get a default settings file generated.
5. Mount a directory for log files.
6. Pass the local timezone as an environment variable

`docker run --restart=always --name homeautio.mqtt.harmony --user=1000 -it -v /srv/homeautio.mqtt.harmony/appsettings.json:/app/appsettings.json:ro -v /srv/homeautio.mqtt.harmony/logs:/app/logs -e TZ=America/New_York i8beef/homeautio.mqtt.harmony:latest`