Graphics in NodeCG terms are the visual elements that are displayed on screen.

Open the Graphics panel at the top of the page for listing of outputs.

![NodeCG Graphics Panel](https://i.imgur.com/i7nJfAv.png)

Click `Copy URL` on a given graphic, then head over to OBS and create a Browser Source.

![OBS Browser Source Creation](https://i.imgur.com/k2GdvOB.png)

Configure the source properties to point towards the copied URL and update the dimensions to 1920x1080.

![OBS Browser Source Configuration](https://i.imgur.com/eiKo4kn.png)

The 1920x1080 aspect ratio is just what the graphics were designed to support, they can certainly be scaled down to smaller, but I would do so by modifying the placed source size not the browser configuration. It should give more consistent results.

For my configuration I have...

- MTG-Score.html is the main scoreboard overlay.
- MTG-Card.html is the on screen card. I place this underneath the scoreboard on a second scene.
- Message.html is a simple full screen message with a clock in the bottom right. I rarely use it, so it's more of a demo I suppose. Uses the text content in the Rerun panel.
- Rerun.html is a lower left thirds panel to overlap any existing content down there and display a message. Uses the text content in the Rerun panel.

I place all video sources underneath these overlays.
