# Angular-gettext is super-simple translation support for Angular.JS


**Steps to use angular-gettext for translation.**

0. Needs _Windows_ and connect to internet.
1. Install _Node.js_ for Windows if not installed. Download from http://nodejs.org/download/.
2. Check installed Node.js in _cmd.exe_ write command: `npm -v`
3. Install _Grunt_. Open _cmd.exe_ write command: `npm install -g grunt-cli`
	_// -g is installed Grunt as global in Windows_
4. In _Windows explorer_ go to project _YTourWeb_ in your local system("\YTourDev\YTour\YTourWeb").
   Open _cmd.exe_ in YTourWeb directory(for open _cmd.exe_ in windows explorer need in path write cmd). 
   Write command in cmd: `npm install --save-dev`
   _// will be installed grunt-angular-gettext plugin (and other dependencies defined in currentFolder\package.json) into node_modules._ **(Warning: this folder "node_modules" please not include in YTour project!!!);**
5. Install _Poedit_. You can download this program from http://poedit.net/download.
   In YTourWeb directory we have config Grunt tasks file "_GruntFile.js_" and folder "_Languages_".
   In "_Languages_" folder we have two folder "_js_" and "_po_". 
		In "_js_" folder we have _translate.js_ file. This file have translated results after compile _.*po_ files.
   In "_po_" folder we have _template.pot_ and _he_IL.po_. 
		The _template.pot_ have extracted words from _.*html_ templates which have directive(attribute) _translate_;
		The _he_IL.po_ file has translated words from file _template.pot_.
6. Open some _*.html_ file in project YTour. Find some Hebrew word and change this Hebrew word to English(_basic language is English_). 
	And add in _dom element_ who has Hebrew world directive "_translate_". Save html file. Example: `<div class="filterTitle" translate>Reference</div>`  (Full annotation references see at the end of page)
7. Opened _cmd.exe_(location in YTourWeb directory) and write: `grunt extract`. Grunt will search in html files directive _translate_ and add finding word in _template.pot_.

8. Open _he_IL.po_ file in "Languages/po" directory with program _Poedit_.
   In _Poedit_ go to menu "_Catalog->Update from POT file..._" in opened dialog choose "_template.pot_" file from "Languages/po" directory.
   In _Poedit_ will be added your new words in _Source text_ section. Add translation for new words then put comment and click _save button_.
   **Attention**: If translation putted automatically by Poedit, you should uncheck Fuzzy button. Only after that translations will appear in _translate.js_.
   **Double keys**: Poedit does not let duplicated keys in _*.po_ files. Duplicated keys could appear after incorrect merging from repository. In this case Poedit shows double lines in red color, and you should open _*.po_ files in text editor and delete those keys manually.
9. Opened _cmd.exe_(location in YTourWeb directory) and write: `grunt compile`. Grunt will be compiling file "_he_IL.po_" to _translate.js_ file in "Languages/js" directory.

10. Start YTour project and go to the changed html template. Change language from English to Hebrew and you will be see translated by your English words.

11. As for .js files, it is possible to use translation function in JS like this:
gettextCatalog.getString("Some text"); [set dependencies to gettextCatalog]


**References:**
  * angular-gettext: https://angular-gettext.rocketeer.be
  * how use *_translate_* directive find in https://angular-gettext.rocketeer.be/dev-guide/annotate/
  * annotate for js files: https://angular-gettext.rocketeer.be/dev-guide/annotate-js/
  * Grunt: http://gruntjs.com/getting-started#installing-the-cli

	
	
		