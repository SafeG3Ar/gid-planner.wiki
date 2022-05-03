## How to use GID-Planner

In order to user _**GID-the-Planner**_, you must install the application on to your device.

To run the _**GID-the-Planner**_ application locally, you can follow the directions below. 

### Installation:
First, [install Meteor](https://www.meteor.com/install).

Second, go to [https://github.com/SafeG3Ar/gid-planner](https://github.com/SafeG3Ar/gid-planner), click the "Code" button, and download "gid-planner-master.zip" as a ZIP file. Once downloaded, unzip in local machine and open with JS IDE of choice.

Third, cd into the app/ directory of your local copy of the repo, and install third party libraries with:

```
meteor npm install
```

Finally, you need to [install MongoDB Database Tools](https://docs.mongodb.com/database-tools/installation/installation/), this will allow you to populate the vehicle database during startup.

---
### Packages and Plug-Ins
After installing Meteor and running the program, exit the running app to install the following packages.
In the root directory, cd to the app directory and use the following command line prompts to install in the app: 

### Two-Factor Authentication
GID-Planner utilizes Two-Factor Authentication for security purposes. To install the packages for the 2FA, use the following prompts:
```
npm install buffer
meteor add accounts-2fa
meteor update --release 2.7-rc.4
```
### Material UI 
```
npm install @mui/material @emotion/react @emotion/styled @mui/lab
```
---

### Running the Application
Once the libraries are installed, you can run the application by invoking the "start" script in the [package.json file](https://github.com/athleticheck/athleticheck/blob/master/app/package.json):

```
meteor npm run start
```

The first time you run the app, it will create some default users and data. Here is the output:

```
meteor npm run start

> meteor-application-template-react@ start /Users/annacampainha/Desktop/GitHub/gid-planner/app
> meteor --no-release-check --exclude-archs web.browser.legacy,web.cordova --settings ../config/settings.production.json

[[[[[ ~/Desktop/GitHub/gid-planner/app ]]]]]            

=> Started proxy.                             
no postcss-load-configowser                  -
=> Started MongoDB.                           
I20220501-11:23:15.409(-10)? Creating the default user(s)
I20220501-11:23:15.424(-10)?   Creating user admin@gidplanner.com.
I20220501-11:23:15.631(-10)?   Creating user sue@gidplanner.com.
I20220501-11:23:15.697(-10)?   Creating user obi@gidplanner.com.
I20220501-11:23:15.770(-10)? Creating default data.
I20220501-11:23:15.770(-10)?   Adding: Basket (SooFlay)
I20220501-11:23:15.810(-10)?   Adding: Bicycle (ObiWan)
I20220501-11:23:15.811(-10)?   Adding: Banana (Adder)
I20220501-11:23:15.813(-10)?   Adding: Boogie Board (Adder)
I20220501-11:23:15.817(-10)? Creating default lists.
I20220501-11:23:15.817(-10)?   Adding: (SooFlay) list
I20220501-11:23:15.860(-10)?   Adding: (SooFlay) list
I20220501-11:23:15.864(-10)? Creating default profiles.
I20220501-11:23:15.864(-10)?   Adding:(Adder) profile
I20220501-11:23:15.902(-10)?   Adding:(SooFlay) profile
I20220501-11:23:15.904(-10)?   Adding:(ObiWan) profile
I20220501-11:23:15.906(-10)? Creating default tags.
I20220501-11:23:15.906(-10)?   Adding: (Important) tag
I20220501-11:23:15.944(-10)?   Adding: (Critical) tag
I20220501-11:23:15.947(-10)? Creating default tasks from private/sample_task.json.
I20220501-11:23:16.214(-10)? Monti APM: completed instrumenting the app
=> Started your app.

=> App running at: http://localhost:3000/
```
---
### Note Regarding "bcrypt warning":

You will also get the following message when you run this application:

```
Note: you are using a pure-JavaScript implementation of bcrypt.
While this implementation will work correctly, it is known to be
approximately three times slower than the native implementation.
In order to use the native implementation instead, run

  meteor npm install --save bcrypt

in the root directory of your application.
```

On some operating systems (particularly Windows), installing bcrypt is much more difficult than implied by the above message. Bcrypt is only used in Meteor for password checking, so the performance implications are negligible until your site has very high traffic. You can safely ignore this warning without any problems during initial stages of development.

---

### Viewing the Running Application

If all goes well, the template application will appear at [http://localhost:3000](http://localhost:3000). You can log-in as:
* Test User: SooFlay (pw: giditdone);
* Admin User: Adder (pw: giditdone);
* Or, by creating your own account (Note: Because this application is still being developed, please use a fake email for your safety.)

---
### ESLint

You can verify that the code obeys our coding standards by running ESLint over the code in the imports/ directory with:

```
meteor npm run lint
```
---

For details, please see http://ics-software-engineering.github.io/meteor-application-template-react/

---
# Screenshots of Using the Application
---

### Landing Page 
The first page the user will encounter is the landing page. The user can log in and sign up by clicking login.
![](https://github.com/SafeG3Ar/gid-planner/blob/master/app/public/images/GID-home-page.png)

### Sign Up 
New users will be prompted to sign up using their Name, Username, Phone Number, Email, and a Password.
![](https://github.com/SafeG3Ar/gid-planner/blob/master/gid-pics/register.png)

### Log in 
Active users will be prompted to sign in using their username and password. If the user has opted to use 2FA, then they will be prompted to use the 2FA connected to their account. 
![](https://github.com/SafeG3Ar/gid-planner/blob/master/gid-pics/login-in.png)

### Users Dashboard
After the user signs in, they will be redirected to their personal dashboard with the to-do lists and their calendar. 
The user can manage their tasks from the dashboard by adding, deleting or moving their tasks.
![](https://github.com/SafeG3Ar/gid-planner/blob/master/gid-pics/dashboard.png)

### Add Task Function 
A user can add a task by using the Add Task button. The user will be prompted to enter a task name, due date, specify a list, add a note, or add tags.
![](https://github.com/SafeG3Ar/gid-planner/blob/master/gid-pics/add-task.png)

## Security Two Factor Authentication 
### 2FA Sign up 
The user has to enable the two-factor authentication security function. 
![](https://github.com/SafeG3Ar/gid-planner/blob/master/gid-pics/security.png)

### 2FA QR Code
If the user enables the two-factor authentication security function then a QR code will appear. After scanning the QR code, a 2FA application will appear in a supporting browser. Once submitted then the user has enabled 2FA and received a code.
![](https://github.com/SafeG3Ar/gid-planner/blob/master/gid-pics/2fa.png)

# MIT License
 
MIT License

Copyright (c) 2022 SafeG3Ar

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.