# Team Priority ToDo
## Lanndon Rose, Jacob Young, Matthew Hager

## Overview
Team Priotity-ToDo's project is to build an ToDo list application that is as unique, but simple in functionality. Ideas and requirements may be forth coming, but much of the implementation and functionality are left up to us. The initial critical functions are that the App is easy to use, and understand. Our sponsor was interested in having a help page, auto archiving of old lists, and automation of list creation as much as possible so that there is less information that the user has to fill out themselves. Many ToDo lists implement a time feature. At present that functionality is not wanted, but may become a possible optional enhancement to the project. 

## Languages
This mobile app will be made using Dart. Dart is a general purpose language developed by Google for the purpose of building web, server, desktop, and mobile applications. Dart is an object-oriented programming language that uses a C-style syntax that can transcompile into JavaScript.

## Frameworks, Libraries, and APIs
The Framework that will be used is Flutter. Flutter is an open-source mobile app SDK, with contributions from Google for crafting high-quality native experiences on Ios and Android. Flutter uses Dart and its own high-performance rendering engine to draw widgets. Flutter also only has a thin layer of C/C++ code, it implements most of its system (compositing, gestures, animation, framework, widgets, etc.) directly in Dart giving the developers more control over the system.

## Code Repository Organization
The Code repository for this project will be managed through the use of Git and our GitHub repo. Once a core base is up and running, assigned tasks will be worked on in their own branch so that the core is left functional for everyone. Code will be merged upon functional completion. Branches may be worked on multiple people if necessary, but for ease of concurrency, one team member should be the main source for each branch.

## Database Structure
There will be no need for the use of a database in our implementation of the app.

## System Organization
This 'system' will be an entirely self contain application without need for interactions with a server. Interactions will be needed external to the application, but those requirements only extend to information that can be directly provided by a mobile devices system. A specific example of this will be for the current time/date information that our app will require to do specific task by day.
While the application may be self contained, the base structure for app functionality is important to layout. As a base the below process map shows the most critical functionality of the app.
![Process Map of Application](https://github.com/hagerm/priority_todo/blob/master/Story%20-Board.png)

## Development
This applications will be developed on our local machines, (code sharing courtesy of Git Repositories) and through use of a MacBook rented from the CIS department as needed. The MacBook will primarily be used for testing purposes. By using the Flutter framework, which relies on Android Studio and Xcode, we can build the final deliverables of the app. We will be using an old IPhone and our personal Android devices to debug the app during the Development process. 

## Non‐Trivial Requirements
### The application should be functional on both Android and IOS.
Our solution to this problem is the framework we are choosing to use; Flutter. React Native is another option that could allow us to develop our mobile app cross platform. However, since no member of our team has mobile app development experience or directly working with Flutter, React Native, or coding directly to Android or IOS we had to test and do research. Lanndon has previous negative experience working with React, which is a similar framework developed by Facebook for Website front ends. 

Also, according to [This CodeBurst.io article](https://codeburst.io/flutter-vs-react-native-detailed-comparison-similarities-and-superiority-3e92b910fa6e), many aspects of React Native are also traits that exist within Flutter. The main differences are found in the languages used, with Flutter using Dart, and React Native using Javascript, and the simplicity/conciseness of documentation and libraries. Flutter uses its own widgets created by Google to create simpler GUIs without the need of 3rd party libraries. For a simple app concept like our ToDo app, minimizing the need for 3rd party libraries to import and manage is a powerful advantage over React Native. Given our team members also have no experience in Javascript or Dart, there is a learning curve for both. Dart is object orientated, corelates the most with previous experience in C++, and Java. That's not to say that it would be significantly easier than learning JavaScript. Ultimately, as a result of Lanndon's Experiences, the Article above (and several others like it), we chose Flutter for its simplicity that most correlates with what we want from our application; simplicity and performance. We were also able to successfully have a Flutter App run on an IOS device and an Android device, which supports our decision that it will be possible to use Flutter for this project.
### The looks and feel of the application should be professional.
If an app is going to be used by anyone, a clean design and layout will be necessary. However, this can be mostly subjective, but a small amount of research into how other apps look will be necessary for this. A good simple outline to start with is below.

![Basic App Apperance](https://github.com/hagerm/priority_todo/blob/master/wireframe.png)
### The application must be easy to use.
This is another subjective requirement. While we can make it intuitive for us, we may think differently than most people. Working with our sponsor to iteratively get feedback will be crucial to meeting this requirement. As seen in the image above, a good solution will be to keep the screen as free of clutter as possible by reducing the total amount of 'clickable' functions from each screen. If there ends up being settings/navigation those will also need to be clear and concise.
### The list within the app needs to be sorted by priority, and simple adjustable.
This may be a trivial function with the code as sample code is rather easy to find. However as it is core to our project, having this be completely bug free and easy to use is an absolute priority. A potential solution for this is not something we can tell from the outset, but will require learning dart thoroughly and utilizing object-oriented programming effectively.
### Auto-generate a new list every day, with roll over from the previous day.
This is also core, and thus non-trival. The solution for this is more obviously. An event that can be triggered triggered when a time is reached. This event would then archive a list except for List Objects with a field that set to 'Incomplete'. Those items will need to be copied into a new list. This will require functions for creating, and archiving lists and items, and another for copying. Having the code separated into functions out will make the code reusable as the functions will likely need to used in other ways. This is also standard programming practice.

## Division of Labor
All team members are new to Flutter, Dart, and Mobile Development in general. As such this is a great opportunity for growth. All tasks for development will largely be determined by team member availability and through democratic means. This may present issues with everyone performing mixed functions. As such, communication will be crucial for our decision making. It's likely that as the project progresses our functions will spread out more as Jacob has already done the most work with testing Flutter with IOS specifically, and Lanndon being our main source of contact with our sponsor. Matt has primarily worked on the documentation, and everyone has been working to learn, and use Dart and Flutter.

## Work Policies
As the division of labor is, at the outset, primarily democratic in nature. Our work policy to simple do the work assigned/chosen in the time you can. Estimation are important, and if a set deadline is approaching without completion  that will need to be communicated. Either the deadline need to be more accurately assessed, (potentially as a group) or more team members may be needed to work on that task. Our success in this policy will be dictated by our communication, and this may need to be reevaluated if problems arise.

## Testing Plans
Being a mobile app project, most of the testing can be done directly. Typically we would use emulators or manually compile and launch the application directly on an mobile device. The general format for testing will be iterative; add some code, and run to see how it affects the apps looks, performance, etc. Flutter can be powerful for this, and will allow hot reloading which makes it much easier to build out the UI and experiment with changes. This functionality can hot reload active testing while maintaining current state on already running code.

## Initial Sprint Goals
### Sprint 1
Building core functionality of application, objects etc. This will be the bulk of the work.
The core functionality includes sorting by priority (click and drag), and functions for creating/archiving tasks/lists.
Another core part of Sprint 1 will be deciding the enhancements for Sprint 2 with meetings with the team's sponsor.
Creation of a rough GUI that will allow us to start working with our sponsor on stylistic choices.
### Sprint 2
Polishing core functionality.
Adding Enhancements to the app based on Sponsor feedback and goals set during Sprint 1.
Lock in the style choices and polish the look be a professional looking application.
### Sprint 3
**Our team expects that Sprint 3 components will be added and flushed out as we progress through Sprints 1 and 2.**
Every sprint will contain iterative testing on Android and IOS, Sprint 3 will be ensuring we are able to load the App onto the Play Store and Apple Store.
Final Polishing of GUI
Final Polishing of possible enhancements from Sprint 2.