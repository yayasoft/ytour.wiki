Here is description for concatenation of several .JS files into 1. This is useful for production purpose.
The example have much connection to Ytour project, but algorithm is same for any project.

0. Needs _Windows_ and connect to internet.
1. Install _Node.js_ for Windows if not installed. Download from http://nodejs.org/download/.
2. Check installed Node.js in _cmd.exe_ write command: `npm -v`
3. Install _Grunt_. Open _cmd.exe_ write command: `npm install -g grunt-cli`
	_// -g is installed Grunt as global in Windows_
4. In _Windows explorer_ go to project _YTourWeb_ in your local system("\YTourDev\YTour\YTourWeb").
   Open _cmd.exe_ in YTourWeb directory(for open _cmd.exe_ in windows explorer need in path write cmd). 
   Write command in cmd: `npm install --save-dev`. This will install all dependencies described in "YTourWeb\package.json". If it is absent run those commands: `npm install grunt --save-dev`, `npm install grunt-contrib-concat --save-dev`
   _// will be installed grunt-contrib-concat plugin._ **(Warning: this folder "node_modules" please not include in YTour project!!!);**
5. Open file Gruntfile.js in text editor. It have sections like this:
   
   concat: {

   		options: {

   		  separator: ';//\n',

   		},

   		foreign_js: {

   			src: [

   				"Scripts/jquery-2.0.0.js",

   				"Scripts/jquery-ui-1.10.3.custom.js",

   				...

   				"Scripts/angular-gettext.min.js",

   			],

   			dest: 'Javascript/all_foreign_js.js'

   		},

   		our_js: {

   			src: [

   				'JavaScript/Modules/mainModule.js',

                                       ...

                   		'Javascript/Filters/**/*.js',

	   		],

   			dest: 'Javascript/all_our_js.js',

   		},

   	}, 
6. It describes source files list to perform and destination files to create.
6. Now you have to check if all files you need are listed within source groups above.
7. Correct this lists if need.
8. Run command `grunt concat`.
9. Check if created two files `Javascript/ytour.debug.js` and `Javascript/dependencies.debug.js`.
10. Now you can change starting layout file name inside `Views\_ViewStart.cshtml` from '_LayoutPage.cshtml to _LayoutPage_Production.cshtml'. In this file BundleConfig settings changed for ytour.debug.js and dependencies.debug.js files.
11. Run application and check if everything is OK. 
12. That's all folks.

**References:**
  * Grunt contrib concat page: https://github.com/gruntjs/grunt-contrib-concat
  * Grunt: http://gruntjs.com/getting-started#installing-the-cli
