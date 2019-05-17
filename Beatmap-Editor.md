Welcome to the _Melody of Nature_ Beatmap Editor manual. This manual will show you how to make beatmaps using the Beatmap Editor from start to end.

1. Prepare a folder and name it the song title. This folder will contain all of the song's files, including the song file (.mp3), the _Melody of Nature_ notes (.mn), and the optional banner image.
<p align="center">
  <img src="https://user-images.githubusercontent.com/36761666/57910092-9589f600-78ae-11e9-8ea3-3d2a55d2bd10.jpg">
</p>

2. Put the song file (.mp3) in the folder.
<p align="center">
  <img src="https://user-images.githubusercontent.com/36761666/57910532-bbfc6100-78af-11e9-9239-85e5812723fc.jpg">
</p>

3. Open _Melody of Nature_ in Unity.
4. Open the **BeatmapEditor** scene.
<p align="center">
  <img src="https://user-images.githubusercontent.com/36761666/57910755-3927d600-78b0-11e9-9da9-1011e1a02037.jpg">
</p>

5. Open the Beatmap Editor window from the Tools tab. The Beatmap Editor window should appear.
<p align="center">
  <img src="https://user-images.githubusercontent.com/36761666/57910857-75f3cd00-78b0-11e9-9fc8-97040d33fa1b.jpg">
  <br />
  <img src="https://user-images.githubusercontent.com/36761666/57910923-a0458a80-78b0-11e9-90cd-3561218e8b16.jpg">
</p>

6. Drag the **Activator** game object from the Hierarchy to the **Audio Source** field on the Beatmap Editor window.
<p align="center">
  <img src="https://user-images.githubusercontent.com/36761666/57911073-f6b2c900-78b0-11e9-91d0-f07dcce175f8.jpg">
  <br />
  <img src="https://user-images.githubusercontent.com/36761666/57911074-f74b5f80-78b0-11e9-9ede-bf2d1dabcd14.jpg">
</p>

7. Enter Play mode.
<p align="center">
  <img src="https://user-images.githubusercontent.com/36761666/57911158-2f52a280-78b1-11e9-9302-8edae2f479b4.jpg">
</p>

8. Drag the **GameController* game object from the Hierarchy to the **Note Recorder** field on the Beatmap Editor window.
<p align="center">
  <img src="https://user-images.githubusercontent.com/36761666/57911524-36c67b80-78b2-11e9-9579-830f796ddbce.jpg">
  <br />
  <img src="https://user-images.githubusercontent.com/36761666/57911525-375f1200-78b2-11e9-8f1b-09e8ed86501f.jpg">
</p>

9. Click the **Load Music** button on the Beatmap Editor window and travel to the folder we have created and select the song file. The **Song Settings** should appear.
<p align="center">
  <img src="https://user-images.githubusercontent.com/36761666/57911526-375f1200-78b2-11e9-8e6d-5f8388c1a0c3.jpg">
  <br />
  <img src="https://user-images.githubusercontent.com/36761666/57911527-375f1200-78b2-11e9-885a-3f509b295ea8.jpg">
  <br />
  <img src="https://user-images.githubusercontent.com/36761666/57911528-37f7a880-78b2-11e9-8976-2c36df32a609.jpg">
</p>

10. Fill in the **Song Settings**.
  * Title: **MANDATORY**.
  * Subtitle: Optional.
  * Artist: **MANDATORY**.
  * Banner Path: Optional. If there is a banner, type in the file name e.g. "journei_banner.png" (make sure that the file is in the same folder as the song file).
  * Background Path: Optional. If there is a background, type in the file name e.g. "journei_background.png" (make sure that the file is in the same folder as the song file).
  * Song Length: shows the length of the song in seconds.
  * Sample Start Time: The start time of the sample that plays when the player hovers over the song in the **Song Selection** screen.
  * Sample Length Time: How long the sample plays from the sample start time when the player hovers over the song in the **Song Selection** screen. The length cannot go past the end of the song.
  * BPM: **MANDATORY**. The BPM (beats per minute) must be correct as it determines note generation.
<p align="center">
  <img src="https://user-images.githubusercontent.com/36761666/57911529-38903f00-78b2-11e9-8fdf-047c2746b7a8.jpg">
</p>

11. Click **Start Recording** to start recording.

12. Once the "RECORDING" text has appeared, press the note keys to spawn notes when you want and the up and down arrow keys to change lanes.**NOTE**: the top and bottom lanes are **Empowered** lanes.
<p align="center">
  <img src="https://user-images.githubusercontent.com/36761666/57911530-38903f00-78b2-11e9-9916-15f5cee295cb.jpg">
</p>

13. You can exit Play mode once the "RECORDING FINISHED" text has appeared.
<p align="center">
  <img src="https://user-images.githubusercontent.com/36761666/57911531-3928d580-78b2-11e9-8341-72b6fdef02ab.jpg">
  <br />
  <img src="https://user-images.githubusercontent.com/36761666/57911532-3928d580-78b2-11e9-9578-7c9ce9b27441.jpg">
</p>

14. Find the .mn file in the folder we have created.
<p align="center">
  <img src="https://user-images.githubusercontent.com/36761666/57911533-39c16c00-78b2-11e9-9df8-3d37f90cfa9f.jpg">
</p>

And there you have it, you've created a beatmap for _Melody of Nature_. Place the folder in My Documents > Melody of Nature > Songs and it should run.