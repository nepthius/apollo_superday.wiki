ECR (elastic container registry) is typically used to store and deploy docker images

In order to do so, typically you have to follow these steps:

1. Download AWS CLI

2. Run AWS configure

3. Set up variables that are prompted

4. Click view push commands on your ECR (the exact lines to be pasted are located in the ECR)

5. Retrieve the auth token and authenticate Docker client to registry

6. Build the docker image (this is a bit unique since you should include the --platform linux/ad64 to ensure platform compatibility)
```
docker buildx build --platform linux/amd64 -t apollo_superday \
  --build-arg AWS_ACCESS_KEY_ID="{val}" \
  --build-arg AWS_SECRET_ACCESS_KEY="{val}" \
  --build-arg AWS_DEFAULT_REGION="{val}" \
  . 
```
7. Tag the image (usually as latest)
8. Push image to the ECR 

However, I added a workflow to the repo as a github action (located in the aws.yml file if you want to check it out!) in which you can just click the “Deploy to Amazon ECS” action to manually trigger the yml file which will automatically complete these steps for you :)
