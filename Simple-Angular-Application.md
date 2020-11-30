# Installation

First, you will need Node.js in order to install the Angular CLI. Head on over to http://nodejs.org , download and install it. After installation with the default settings, open up your command line / console and run the following command:

```
> npm -v
```

This should output a version number. If so, you're ready to install the Angular CLI (Command Line Interface), which is a command line tool that allows you to create and manage your Angular projects.

To install the Angular CLI, issue the following command:

```
npm install -g @angular/cli
```

Great, now let's create a new Angular project:

```
ng new my-app
```

This will prompt you with a couple questions. Answer them according to the answers below:

```
? Would you like to add Angular routing? Yes                                                                          
? Which stylesheet format would you like to use? CSS] 
```

Angular routing allows you to create routes between the components in your app. Let's hop into the folder where our new project is stored:

```
> cd myapp
```

At this point, I usually issue the command: code .  which opens up Visual Studio Code (the code editor I use) in the current folder.
Awesome, we're ready to rock now!

# Running the Project

When you're developing your Angular 8 app, you will want to issue the following command in the terminal:

```
> ng serve -o
```

The -o flag is optional, but it opens up your default browser to the development location http://localhost:4200

Now, while you're developing your Angular app, every time you update a file, the browser will automatically reload (hot reloading) so that you can see the app and debug it in near real-time.

**Note: When you want to deploy your Angular app, you will use a different command. We'll get to that later.**

# Folder Structure

It's worth dedicating a little bit of time to outline the important files and folders that you will commonly work-in and also understand some of the under-the-hood stuff that makes Angular work.

The folder and file structure looks like this in an Angular project:

```
> e2e
> node_modules
> src
  > app
  > assets
  > environments
  ..index.html
  ..styles.css
```
* The e2e folder is for end to end testing. We won't be covering testing in this course, but I will do a separate tutorial on that.
* node_modules is a folder you will never watch to touch, as it contains the project's dependencies.
* /src contains much of your code.
* /app is where you will spend the most of your time writing your Angular 8 code. It includes the routing, components, and more.
* /index.html is the entry point to the app, and you generally don't touch this file.
* /styles.scss is where your global CSS rulesets will reside.

# Angular Components

The fundamental building blocks of your Angular app are the components. Components consist of 3 elements:

* **The imports**
* **The component decorator,** which are various properties for your component. The component decorator includes locations to your component's template and CSS location.
* **The component logic,** where your code resides.

Let's take a look at the component the Angular CLI generated for us to see these 3 areas in action.
Open up /src/app/app.component.ts:

```
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.scss']
})
export class AppComponent {
  title = 'my-app';
}
```
