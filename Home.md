# Welcome to the line-messaging-api-on-docker-nodejs wiki!
## Required software:
1. Docker

## Required credential from Line Developer -> https://developers.line.biz/
1. LINE_USER_ID
2. LINE_ACCESS_TOKEN
![LINE_USER_ID](https://drive.usercontent.google.com/download?id=1bfGu0GUvhNsr5_5CLSwIFRigvCbLUktM)
![Channel Access Token](https://drive.usercontent.google.com/download?id=13raJ4UIJs5gCJAXYyT-Kxqw3w-5q5GcV&export=download&authuser=0)

## How to run:
* Docker build command: docker build -t line-msg-rest-api .
* Docker run command: docker run -p 3001:3000 line-msg-rest-api

## Use Postman for testing
![Test on Postman](https://drive.usercontent.google.com/download?id=1pkPyBFVR6Uj38x_w9Pob5KlgeJEv7DzD)

## Line messaging API document for send push message:
https://developers.line.biz/en/reference/messaging-api/#send-push-message
