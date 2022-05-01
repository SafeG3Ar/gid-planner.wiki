## How to use GID-Planner

In order to user _**GID-the-Planner**_, you must install the application on to your device.

To run the _**GID-the-Planner**_ application locally, you can follow the directions below. 

First, [install Meteor](https://www.meteor.com/install).

Second, download a copy of [GID-Planner](https://github.com/SafeG3Ar/gid-planner).

Third, open up your terminal/command prompt and cd into the app directory of the gid-the-planner copy you had just downloaded
and install the necessary libraries by invoking:

```
$ meteor npm install
```

After meteor is installed, you can run the application by typing in the command:

```
$ meteor npm run start
```


The first time you run the app, it will create some default users, tasks, and lists that have been added to the database. Here is an
example of how the output may look:

```
=> Started proxy.               
=> Started MongoDB.
I20220430-23:37:14.085(-10)? Creating the default user(s)
I20220430-23:37:14.093(-10)?   Creating user admin@gidplanner.com.
I20220430-23:37:14.181(-10)?   Creating user sue@gidplanner.com.
I20220430-23:37:14.259(-10)?   Creating user obi@gidplanner.com.
I20220430-23:37:14.347(-10)? Creating default data.
I20220430-23:37:14.349(-10)?   Adding: Basket (SooFlay)
I20220430-23:37:14.438(-10)?   Adding: Bicycle (ObiWan)
I20220430-23:37:14.441(-10)?   Adding: Banana (Adder)
I20220430-23:37:14.443(-10)?   Adding: Boogie Board (Adder)
I20220430-23:37:14.447(-10)? Creating default lists.
I20220430-23:37:14.447(-10)?   Adding: (SooFlay) list
I20220430-23:37:14.535(-10)?   Adding: (SooFlay) list
I20220430-23:37:14.538(-10)? Creating default profiles.
I20220430-23:37:14.539(-10)?   Adding:(Adder) profile
I20220430-23:37:14.640(-10)?   Adding:(SooFlay) profile
I20220430-23:37:14.643(-10)?   Adding:(ObiWan) profile
I20220430-23:37:14.646(-10)? Creating default tags.
I20220430-23:37:14.646(-10)?   Adding: (Important) tag
I20220430-23:37:14.749(-10)?   Adding: (Critical) tag
I20220430-23:37:14.752(-10)? Creating default tasks from private/sample_task.json.
I20220430-23:37:15.164(-10)? Monti APM: completed instrumenting the app
=> Started your app.
```

Note regarding bcrypt warning: You may also get a similar message when running this application:

```
=> Started proxy.                             
=> Started MongoDB.                           
W20201119-22:58:19.472(-10)? (STDERR) Note: you are using a pure-JavaScript implementation of bcrypt.
W20201119-22:58:19.515(-10)? (STDERR) While this implementation will work correctly, it is known to be
W20201119-22:58:19.516(-10)? (STDERR) approximately three times slower than the native implementation.
W20201119-22:58:19.516(-10)? (STDERR) In order to use the native implementation instead, run
W20201119-22:58:19.516(-10)? (STDERR) 
W20201119-22:58:19.516(-10)? (STDERR)   meteor npm install --save bcrypt
W20201119-22:58:19.516(-10)? (STDERR) 
W20201119-22:58:19.517(-10)? (STDERR) in the root directory of your application.
I20201119-22:58:20.471(-10)? Monti APM: completed instrumenting the app
=> Started your app.
```

On some operating systems (particularly Windows), installing bcrypt is much more difficult than implied by the above
message. Bcrypt is only used in Meteor for password checking, so the performance implications are negligible until your
site has very high traffic. You can safely ignore this warning without any problems during initial stages of
development.

If all goes well, the template application will appear at http://localhost:3000. You can login in using the credentials
in settings.production.json, or you can register a new account.

Lastly, you can run ESLint over the code in the imports/directory with:

```
$ meteor npm run lint
```

## Navigation and Usage

## Disclaimer

## Licensing
*_GID-the-Planner_* is an application that utilized the *meteor-application-template* repository, created by Philip Johnson and Cam Moore. Because the *meteor-application-template* repository utilizes the MIT License, this repository also includes the MIT License. Below is information on the license that can be found in the *LICENSES* folder of the *GID-the-Planner* repository:

```
MIT License

Copyright (c) 2019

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
```
