Clarifications:
 
(q1) Why do we set a user?

(a1) Setting a user does not allow for pseudo commands within the docker container


(q2) Why we add req.txt before copying app and setting it to working directory?

(a2) Adding requirements.txt and installing it (don’t have to reinstall requirements.txt everytime we change code by putting it above app directory)


(q3) Why 0.0.0.0:5000 when running gunicorn? 

(a3) Routes all incoming traffic into the container on port 5000 where flask is running
