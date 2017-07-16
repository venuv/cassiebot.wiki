Welcome to the cassiebot wiki!
### TODO
- messenger bot needs https webhook. http://blog.mgechev.com/2014/02/19/create-https-tls-ssl-application-with-express-nodejs/ seems to work on localhost -- understand better and try on AWS
- or do this - https://stackoverflow.com/questions/30957793/nodejs-ssl-bad-password-read
- add facebook messenger front-end http://www.girliemac.com/blog/2017/01/06/facebook-apiai-bot-nodejs/
- page access token -
 EAABojWCHBAYBAIRgItwRUVv986xPcDCwxZCmCDJotrZCnyBPh6BmbSKwnzIVHDlcZBmpBrhV4mdHGM1Kujcu32mA85AahDMmp03NQglem8opH6w0TOfZASfPRQhfT6NAleDoLLm6ZCQ3wsZBc41l4LhCew5pTPEvXN1yL5latpRwZDZD
### backend
- didn't use google cloud functions to avoid google assistant lock-in
- created an ec2 container using a custom community AMI that supports NodeJS - bitnami-nodejs-4.4.6-1-linux-ubuntu-14.04.3--
 i386-ebs (ami-038e4f63)
- added a simple expressJS script with a POST handler
- copied the JSON request structure from apiai console (as below) and parsed for shopping_item parameter
- used the simplest response parameters (speech & displaytext) from https://api.ai/docs/fulfillment#response
added NodeJS http address to the fulfillment URL
>Note: if you choose Google Actions in integration - NodeJS server has to be https. TBD to do this.

`{`
  `"id": "235c52a6-df14-4734-8a76-eb16f91d8b7e",`
  `"timestamp": "2017-07-15T19:57:46.288Z",`
  `"lang": "en",`
  `"result": {`
    `"source": "agent",`
    `"resolvedQuery": "add cheese",`
    `"action": "",`
    `"actionIncomplete": false,`
    `"parameters": {`
      `"number": "",`
      `"shopping_item": "cheese",`
      `"unit-weight-name": ""`
    `},`
    `"contexts": [],`
    `"metadata": {`
      `"intentId": "7ea8b3b1-28d6-418e-b9d2-b7353bf5a008",`
      `"webhookUsed": "true",`
      `"webhookForSlotFillingUsed": "false",`
      `"webhookResponseTime": 67,`
      `"intentName": "add shopping item"`
    `},`
    `"fulfillment": {`
      `"speech": "added - cheese",`
      `"displayText": "added - cheese",`
      `"messages": [`
        `{`
          `"type": 0,`
          `"speech": "added - cheese"`
        `}`
      `]`
    `},`
    `"score": 1`
  `},`
  `"status": {`
    `"code": 200,`
    `"errorType": "success"`
  `},`
  `"sessionId": "963f3693-5fa3-4d45-a3f3-817f9d433965"`
`}`