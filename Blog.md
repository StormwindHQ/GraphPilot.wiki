## Blog introduction

The Blog is a space where developers can record their development journey or information that does not strictly fit into the existing documentation spaces including the Trello board or the specification document on Google Doc. You can write your development journey that can be useful to be shared across the contributors. Such blog articles can discuss new findings, proposals and etc.


## Creating a webhook triggered action as a demo

Date: 25 / September / 2018

Author: Jason Shin

As part of the initial MVP goal, I've successfully deployed an OpenWhisk action that is triggered via Github webhook. New achievements as a result of this experiment include

- Ability to deploy a Node.js action as a **package**, which deals with NPM dependencies
- Using `--param` to inject dependent values such as Github access token
- Deploying a minimalistic sequence of action according to the use-case of
"When a user creates an issue, create another issue"; nothing surprising, this is just for a demo
- Using the existing Ngrok architecture to test the webhook triggered action on my local environment. No hosted server or DNS was required.

Result:

![Stormwind webhook triggered action experiment](https://i.imgur.com/7tT8k3K.png)

Instruction:

1. Packaging the action as a zip file
