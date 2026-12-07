# **Living Learning Contract**

## **CART470 – Distributed Listening**

### \< Leah Song, Jessica Chan, Sabrina Chan Fee, Eamon Foley, Victoria Hoang>

**Project Focus**  
Build a distributed listening system using mobile phones and QR codes that can load a web app directly into an individual's phone browser.

**Thesis/Project Outcome**  
Host the project on a Compute Canada server that can play audio across groups of devices according to JSON instruction completed by students. The student should also be able to fork the github repo. The UI for “maestro view” should react dynamically to the audio.

**Knowledge Base/Fields/Domains/Keywords**  
Audiovisual installation, Web hosting, MaxAudio, JavaScript, Reactive UI/UX

In collaboration with Professor Gabriel Vigliensoni, we are building an open-source distributed listening system for his CART 346 Digital Sound class that uses mobile phones as speaker nodes for spatialized sound installations. When they enter a room, participants scan a QR code to load a web app in their phone's browser, then place their phone on the ground or a table. Together, the phones act as a spatialized speaker system that can be set up in any room or layout without dedicated audio hardware.

The project is meant to be open-source so others can continuously build beyond the scope of this class. Students in Gabriel's CART 346 Digital Sound class will be able to upload their own audio pieces, add audio effects and output options through an embedded editor. We will build our own prototype of the application and integrate the features we developed into Gabriel’s final version based on his input and evolving requirements. 

**Thesis/Project Outcome**

Our goal/thesis is to build a real-time, web-based system that distributes audio across a group of mobile phones in near synchronicity. As participants join by scanning a QR code, the system keeps track of each phone and assigns it to a speaker group based on the piece's JSON score. During playback, sound moves between these groups according to how the sound artist has programmed it, turning the room into a spatialized sound installation.

The intended outcome of the project is to create an adaptable, open-source tool for artists. By forking our repository and writing their own score, students/artists will be able to present distributed, spatial pieces. The outcome will be a working demo hosted on Compute Canada, a public GitHub repository, a template score and documentation that make the system easy for others to work with and build on.

In addition, we will implement an Electron-based testing environment to allow students to quickly test their audio and JSON file with multiple instances. This will improve the usability and help simulate testing on multiple devices. 

**Knowledge Base/Fields/Domains/Keywords**

Audiovisual installation, Open Source, WebSockets, Web hosting, JavaScript, Reactive UI/UX, Distributed Audio, Electron-based application, MQTT

**Link to team Kanban**  
	[https\://app.fizzy.do/6280767/boards/03gvol14dsy6pof4ziyx2jgqt](https://app.fizzy.do/6280767/boards/03gvol14dsy6pof4ziyx2jgqt)

**Learning Objectives**

1. Learn how to use WebSockets  
2. Learn how to use the Web Audio API to load and play audio on phones  
3. Learn how to keep audio in sync across many devices  
4. Learn to work in a group and with client expectations  
5. Learn to make an Electron app  
6. Learn to use Render to host the server  
7. Learn to make a reactive UI using JavaScript and JSON  
8. Learn the Wake Lock API to prevent phones from sleeping  
9. Learn about MQTT

   

**Learning Activities** 

* Design a JSON score template that is simple enough for students to use  
* Write a clear, concise codebase with documentation so others can fork and use the project  
* Research on using the Web Audio API   
* Understand how to host the server using Compute Canada for the project  
* Create an example JSON template needed for the project  
* Collaboratively work on GitHub

**MileStones**

1. Proof of concept: Have it work locally with a loaded music file, and have the server. When users connect to the page, all connected phones will play a default test sound.  
2. Have the project be able to play audio in different tabs to simulate several phones, according to JSON file instructions.  
3. Be able to host the server using Render and play the audio on multiple phones.  
4. Have the app generate the number of grouped phones and play the audio based on the JSON score instructions.  
5. Apply feedback from Gabriel.  
6. Integrate the features Gabriel likes into his final application.  
7. UI dynamically reacts according to audio playback.

**Weekly Plan**

| Week\# | Topic | Detail | Work Due |
| :---- | :---- | :---- | :---- |
| **Sep 23** | Define project | Define scope, way of getting audio, define main function | **Sep 30** |
| **Sep 30** | Set up server and questions for Gabriel \+ Create rough UI wireframe | Write more questions to ask Gabriel in the Discord for the Friday meeting | **Oct 7** |
| **Oct 7** | **Iteration \#1 (POC)** | Have it work locally with a music file, and test. When users connect to the page, all connected phones will play a default test sound.  | **Oct 14** |
| **Oct 14** | Showcase final iteration  | Test out and gather feedback from Gabriel | **Oct 21** |
| **Oct 21** | **Iteration \#2**  Prototype and presentation due (Midterm due next week) | Have the project be able to play different files of audio on different groups of phones according to JSON | **Oct 28** |
| **Oct 28** | **Gabriel’s app:** Align on what task to add to Gabriel's project  | Create tickets on what tasks are for Gabriel and what are for our personal project | **Nov 4** |
| **Nov 4** | **Gabriel’s app:** Continue discussion with Gabriel on the next steps for this application | Clarify what is expected from us and our contributions. | **Nov 11** |
| **Nov 11** | **Gabriel’s app:** Implement Gabriel’s feedback, add audio effects and a JSON file generator to his application | The features that we implemented in our application should be adapted for Gabriel’s application for him to be able to use it in his final. | **Nov 18** |
| **Nov 18** | **Gabriel’s app:** Contribute to his repository with new features **Our app:** Finalize dynamic UI for the phone view. Add minor fixes. | Continue to implement features that Gabriel asks for. Add a dynamic UI to our phone view that reacts to the audio. | **Nov 25** |
| **Nov 25** | **Gabriel’s app:** Demonstrate the Electron app proof of concept.   **Our app:** Clean up the p5.js animation. Add minor fixes. | Implement a testing environment for Gabriel’s application so he can easily test several instances of phones without having to open several tabs in a browser. | **Dec 1** |
| **Dec 1** | Attend Gabriel’s first rehearsal with his students | Gabriel will test the application and the features we implemented for him using the actual audio pieces from his students. We will get his feedback and help him implement the final features he needs | **Dec 9** |
| **Dec 9** | Exhibition day in the Holodeck & Gabriel’s final class with his students | Use mood lighting and sheer fabric to decorate the space. Use a projector and project the audio-reactive visual to the room. Invite participants to join with their phone and move around the space. Gabriel will be conducting the final presentation of his student’s audio pieces using his application | **\-** |
| **Dec 16** | Final report | Write the final report that includes the features we delivered, our experience with the client and documentation of the final exhibition presentation. | **\-** |

