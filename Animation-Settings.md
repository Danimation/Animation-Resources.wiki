# Maya Animation Settings

Before you start animating your shots, you want to make sure that your settings are correct.

There are my primary settings that I set and forget and there are my secondary settings that I change depending on the stage that my animation is at.

* ## Primary Settings

These settings are changed within the preferences menu in Maya.

Preferences can be accessed in two different areas.

![image](https://github.com/Danimation/Animation-Resources/assets/46322612/886e485a-17f2-47d0-90b3-edef13021f22) 
![image](https://github.com/Danimation/Animation-Resources/assets/46322612/d11f8354-48e0-4081-a45b-be587f9ff24a)


In the preferences menu, you want to change the Time Slider settings to match the image below:
![image](https://github.com/Danimation/Animation-Resources/assets/46322612/57db4c23-77a4-4245-8989-7403b93f77c2)

The most important setting you want to make sure you set is the frame rate. This affects how Maya interprets the keys and how many keys comprise a second when you render or playblast your shot and the rate that which Maya is going to play your animation in the viewport. The two key areas in which you are going to change the frame rate are the framerate and playback speed.

* Framerate 
![image](https://github.com/Danimation/Animation-Resources/assets/46322612/24564e3f-8725-4f3b-a808-2d9802af87f2)
This will affect the framerate you are going to be animating at and playblasting. You want to set this to 24fps for everything but games which is 30fps.

* Playback Speed 
![image](https://github.com/Danimation/Animation-Resources/assets/46322612/7a26d186-9d15-4318-ae9b-6e563cf64f0b)
This will affect the speed at which Maya will play your animation in the viewport. You want to set that to be the same as your framerate for animation. 

***

* ## Secondary Settings 

These settings are changed within the preferences menu in Maya. They are changed depending on whether you are working on blocking or if you have progressed to spline.

For blocking you want to be working with Stepped tangents. 

For making settings to how Maya sets the type of tangent you are going to make changes to the animation settings.

![image](https://github.com/Danimation/Animation-Resources/assets/46322612/1d168510-3d49-4854-92f3-92921650d13c)

* Blocking settings

When blocking you primarily want your tangents set to stepped so that doing iteration, timing and posing is easier.

The way you are going to do this in settings is by changing the settings on the default in and out tangent. You are going to change these settings to the following: 

![image](https://github.com/Danimation/Animation-Resources/assets/46322612/557ce693-93c3-41a0-a421-9c8005a5f724)

* Spline settings

When you have moved on from your blocking and you want to start splining your animation and working on polish, you are going to change the default tangents type.

There are two different configurations you can change the tangent types two. Spline and Auto Mix.

For spline your settings are going to be as follows:
![image](https://github.com/Danimation/Animation-Resources/assets/46322612/ff8f4937-a657-4921-ad4a-5ca46d44ee4e)

For Auto Mix the settings are going to be as follows:
![image](https://github.com/Danimation/Animation-Resources/assets/46322612/da79c9ac-e142-400f-a6a5-6519c8d78d2d)

The difference between Spline and Auto Mix is how Maya interprets the tangent handles. Spline tangents tend to be a bit floaty by default and include a bunch of overshoots. Auto Mix tends to clamp the tangent handles and has a smoother interpolation between keys.

***

### Important Notes

Maya will not change the tangents of existing animation when you change the settings, that has to be done manually. That can be done by changing the tangents of selected keys.
![image](https://github.com/Danimation/Animation-Resources/assets/46322612/bf0d5f26-d0d7-4f89-aa65-51532f6e8017)
![image](https://github.com/Danimation/Animation-Resources/assets/46322612/9edad3a3-1106-423b-9abc-3c83bf38b189)
![image](https://github.com/Danimation/Animation-Resources/assets/46322612/e1e0be09-5975-40f7-9764-6efafe1c0efb)

_*Select all the objects that you want to change the tangent types on. Navigate to the timeline and double-click the timeline so it highlights red. Then you will right-click, navigate to Tangents and select your preferred Tangent type._