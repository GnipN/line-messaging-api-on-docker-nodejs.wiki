# webhook example
## required setting on Line developer,
go to https://developers.line.biz/, then setting like below image
![webhoot setting](https://drive.usercontent.google.com/download?id=1m66NxickI1U77WgY3Up3-6ysePttL5Vw&export=download&authuser=0&confirm=t&uuid=16454db9-9d89-42b5-bde3-1a2bb9c49977&at=APcmpoynhH2rg2arabv90oN1G-E9:1743959211136)

## How to run:
* Host our code on an internet-accessible domain (may use the Cloudflare Tunnel)
* pull code from branch 'webhook'
* Docker build command: docker build -t line-msg-rest-api .
* Docker run command: docker run -p 3001:3000 line-msg-rest-api

## Additional Documents
* Build a bot -> https://developers.line.biz/en/docs/messaging-api/building-bot/
* Tutorial - Make a reply bot -> https://developers.line.biz/en/docs/messaging-api/nodejs-sample/