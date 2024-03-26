## Setting up the app (slack)
- Install application in Slack Workspace
- Add the Bot as an app
- Invite to Channel by messaging '@Number Service', channel must be public, find Channel ID on channel about page

## Setting up the app (desktop)
- Drag the app into the Applications folder
- Start the app. It will quit immediately. This is normal.
- Open Finder and navigate to Documents -> Village Kids Pager
- Open the config.toml file, and fill out the following fields:
  - `bot -> listen-channel`: Set this to the Slack channel ID from earlier.
  - `propresenter -> host`: Set this to the IP of the ProPresenter computer (if running the app on the propresenter computer, leave this as 127.0.0.1
  - `propresenter -> port`: Set this to the port specified in network tab of ProPresenter's settings
  - `propresenter -> password`: Set this to the password specified for the `control` field in the network tab of ProPresenter's settings
![Propresenter Settings](https://github.com/IAmTomahawkx/propresenter-slack-forwarder/assets/47765953/5f9509a4-ee66-4df3-b907-e02976dafeef)
  - `network -> target`: Set this to the target provided to you by IT (read: probably Isaac)
  - `network -> simpleauth-pass`: Set this to the password provided to you by IT (read: probably Isaac)
- Save the config file, and start the app again.
- You should see a window pop up that looks like this:

![Window Example](https://github.com/IAmTomahawkx/propresenter-slack-forwarder/assets/47765953/1a2d0781-92ee-4aac-bada-aa30cb3e63e1)


## Troubleshooting

### ProPresenter is not connecting
Check the settings and try starting the app again.

### Slack is not connecting
The app was either unable to access the Slack credentials from the network, or Slack is currently down.
Ensure that the network target and password are correct, or insert the tokens into `bot -> bot-token` and `bot -> app-token` manually.
Also consider checking [Slack status](https://slack-status.com/).

### Slack and ProPresenter are connected, but numbers are not being put up
Try restarting the app. If it has worked in the past, contact Angelo or Isaac.
Otherwise, check that the VK message is the first in the messages list, and has a token called `Message` in its contents.
