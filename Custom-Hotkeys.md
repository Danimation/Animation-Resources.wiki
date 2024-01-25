One of the great things about software like Maya is the ability to create custom hotkeys to do things within Maya or even run custom scripts.

Hotkeys tend to be very personal to one's workflow. Hotkeys that work for me might not necessarily work for you. But I highly recommend starting to use them to speed up your workflow within Maya for everything from Modelling to Animation.

You can find some hotkey recommendations online such as these:

- [Andrew Animations](https://www.youtube.com/watch?v=FDKE5png-d8)
- [David Gibson/Poodle Time](https://twitter.com/PoodleTime/status/1469420625009721345)


I like to use a macro pad for my hotkeys and there are several solutions for this. Here are some macro pads you can use:

- [Stream Deck](https://www.elgato.com/us/en/s/welcome-to-stream-deck)
- [Loop Deck](https://loupedeck.com/)
- [Stream Controller](https://www.razer.com/streaming-accessories/razer-stream-controller)
- [Programmable Macro Pad](https://voltcave.com/programmable-keypads/)

Macro pads are not necessary but can make your workflow a lot faster. I use a 15-key stream deck.

### My hotkey setup

I use a 15-key stream deck for my hotkeys at my home set-up and just general keyboard hotkeys at my work set-up. A lot of studios do not allow you to plug in a bunch of peripherals and add a bunch of scripts and plugins without permission from the IT department.

My stream deck setup is as follows:


My keyboard setup is as follows:

![image](https://github.com/Danimation/Animation-Resources/assets/46322612/8043f922-4b5e-4b68-82c9-9601f022adec)

These are the main custom hotkeys that I use:

- Ctrl + 4 = Copy Key
- Ctrl + 5 = Paste Keys
- Ctrl + W = Playblast (Custom Script)
- Shift + C = Cycle Perspective Camera (Custom Script)

Playblast script (Python):
`
import maya.cmds as cmds

# Define the output path for the playblast
output_path = 'path_to_output_directory/output_filename.mov'

# Save the current scene
cmds.file(save=True)

# Get the render resolution width and height from the render settings
render_width = cmds.getAttr("defaultResolution.width")
render_height = cmds.getAttr("defaultResolution.height")

# Set playblast options
playblast_options = {
    'format': 'qt',
    'compression': 'H.264',
    'quality': 100,
    'widthHeight': (render_width, render_height),
    'filename': output_path,
}

# Create the playblast
cmds.playblast(**playblast_options)

print(f"Playblast created in QuickTime H.264 format with resolution {render_width}x{render_height} and saved to {output_path}.")
`

Cycle Perspective (Mel):
`
//Switch Perspective Cameras
  $currentCamera = `lookThru -q`;
  string $allCameras[];
  $allCameras = `listCameras -p`;// This will select perspective cameras only
  int $nextCamera;
  for($pos=0;$pos<size($allCameras);$pos++)
  {
  if($currentCamera == $allCameras[$pos]) $nextCamera = $pos+1;
  }
  if($nextCamera>=size($allCameras)) $nextCamera = 0;
  lookThru $allCameras[$nextCamera];
`  




