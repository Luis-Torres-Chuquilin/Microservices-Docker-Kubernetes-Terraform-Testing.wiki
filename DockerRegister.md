<!-- @format -->

# Azure Private Register

url: microservicesimages.azurecr.io
username microservicesImages
passowrd 4DWYQwiF5Wjb8+0A/ec3vXdsl2INGVUs

docker login <register-url> --username <username> --password <password>

docker login microservicesimages.azurecr.io --username microservicesImages --password 4DWYQwiF5Wjb8+0A/ec3vXdsl2INGVUs

# Public docker image

docker push <registry-url>/<image-name>:<version>

docker push microservicesimages.azurecr.io/video-streaming:latest

## TAGGING OUR IMAGE

Before we can publish our image to the registry, we must tell Docker where the image is being pushed. We do this by tagging the image with the URL of the registry with the command docker tag as follows:

docker tag <existing-image> <registry-url>/<image-name>:<version>

docker tag video-streaming microservicesimages.azurecr.io/video-streaming:latest

# Runing a Container from The Private Registry

docker run -d -p <host-port>:<container-port> <registry-url>/<image-name>:<version>
docker run -d -p 3000:3000 microservicesimages.azurecr.io/video-streaming:latest
