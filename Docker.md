Clarifications: 
1. Why we set a user: setting a user does not allow for pseudo commands within the docker container
2. Why we add req.txt before copying app and setting it to working directory: adding requirements.txt and installing it (don’t have to reinstall requirements.txt everytime we change code by putting it above app directory)
3. Why 0.0.0.0:5000 when running gunicorn: routes all incoming traffic into the container on port 5000 where flask is running
