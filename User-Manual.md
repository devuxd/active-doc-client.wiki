There are 4 steps for setting up ActiveDocumentation.
* Installing srcML.
* Installing the plugin.
* Adding `spmf.jar` library.
* Running the web-app.

**The browser or system might block the download or execution. When prompted, override the block to proceed.**

# 1. Installing srcML

srcML is a foundational library used for parsing the code in the tool.
 
## macOS

#### Install Homebrew if not installed.

Check if you have Homebrew installed, using the command `brew -v`
* If you don’t have Homebrew in your system, install it using the instructions on the [Homebrew website](https://brew.sh/). 
* Don’t forget to complete the installation by checking on the ‘Next Steps’ output in your terminal. 
* Close your terminal and re-open it after completing installing brew. 

#### Install the following packages with Homebrew:

1. Install antlr2. Note that this library is disabled in brew, so, we need to take additional steps. [Learn](https://www.macphpstudy.com/help-4-6.html) [more](https://stackoverflow.com/questions/73586208/can-you-install-disabled-homebrew-packages).
 * Run `brew install antlr2` (there would be errors.)
 * Run `export HOMEBREW_NO_INSTALL_FROM_API=1`
 * Run `brew edit antlr2` which will automatically edit the repository file using vim
 * Type `i` to enable editing 
 * Find the line `keg_only :versioned_formula` add # in front of it to comment out the line
 * Find the line `disable! date: "xxxx", because: xxxx`, add # before it to comment out this line
 * Click on the escape button and type `:wq`  to save and exit edit
 * Run `HOMEBREW_NO_INSTALL_FROM_API=1 brew install antlr2`

2. Install boost `brew install boost`
3. Install cmake `brew install cmake`

#### Download and unzip the srcML package for macOS from [here](http://131.123.42.38/lmcrs/beta/srcML-MacElCapitan.tar.gz).
1. Navigate to the unzipped downloaded package. `cd srcML`.
1. Run `sudo cp lib/libsrcml.dylib /usr/local/lib` (enter your password when prompted)
2. Run `sudo cp bin/srcml /usr/local/bin`

#### Check if srcML is installed correctly.
1. Create a Java file (for example, `mycode.java`) and write a sample Java code snippet (for example, `public class A {}`).
2. Save the Java file on your desired directory.
3. In terminal navigate to that directory.
4. Run `srcml mycode.java`.
* Your system may block `srcml` and/or `libsrcml.dylib` for security.
* You need to [overrule this block](https://support.apple.com/guide/mac-help/apple-cant-check-app-for-malicious-software-mchleab3a043/mac).
* Restart the terminal before retrying.
5. Check to see if the output is an xml text.
The output would look like this:
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<unit xmlns="http://www.srcML.org/srcML/src" revision="0.9.5" language="Java" filename="mycode.java"><class><specifier>public</specifier> class <name>A</name> <block>{}</block></class></unit>
```

## Windows

#### Download and install srcML.

1. Download the installer for Windows: [32bit](http://131.123.42.38/lmcrs/beta/srcML-Win.exe) or [64bit](http://131.123.42.38/lmcrs/beta/srcML-Win-64.exe).
2. Use the installation wizard to install srcML.
* Make sure the path that is selected  for installation is `C:\Program Files\srcML 0.9.5\`. On Windows, this is likely not the default installation path, so be sure to change it if not.
* There is no need to create a shortcut for srcML.
* Leave other options as default.
3. After the installation is completed, add srcML path: In terminal run `set PATH=%PATH%;C:\Program Files\srcML 0.9.5\bin`
4. Close and re-open the terminal.

#### Troubleshooting

In the case that you install srcML, but run the console and get the error:
```Cannot run program “C:\Program Files\srcML 0.9.5\bin\srcml” ```
Because the system cannot find the file specified
In the `bin` folder there is a `srcml.exe`, it is likely that you have not:
- installed the right version of srcML 0.9.5, and/or
- installed srcML in the right path

Uninstall all places where srcML has been installed. Make sure you have the right srcML version. Follow the installation wizard and be sure to select the correct path for installation: "C:\Program Files\srcML 0.9.5\".

#### Check if srcML is installed correctly.
1. Create a Java file (for example, `mycode.java`) and write a sample Java code snippet (for example, `public class A {}`).
2. Save the Java file on your desired directory.
3. In terminal navigate to that directory.
4. Run `srcml mycode.java`.
5. Check to see if the output is an xml text.
The output would look like this:
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<unit xmlns="http://www.srcML.org/srcML/src" revision="0.9.5" language="Java" filename="mycode.java"><class><specifier>public</specifier> class <name>A</name> <block>{}</block></class></unit>
```

## Linux

#### Download and Install srcML.

Download the proper file from [http://131.123.42.38/lmcrs/beta/](http://131.123.42.38/lmcrs/beta/) and install it.

#### Troubleshooting

When installing srcML, you may encounter the following error message: `srcml: error while loading shared libraries: libcrypto.so.1.1: cannot open shared object file: No such file or directory.`

This issue may arise due to differences in OpenSSL versions on modern Linux systems. To resolve this problem, please follow these steps:

1. Download the required libssl package:
`wget http://nz2.archive.ubuntu.com/ubuntu/pool/main/o/openssl/libssl1.1_1.1.1f-1ubuntu2.19_amd64.deb`

2. Install the downloaded package using dpkg (replace `libssl1.1_1.1.1f-1ubuntu2.19_amd64.deb` with the actual filename if it has changed):
`sudo dpkg -i libssl1.1_1.1.1f-1ubuntu2.19_amd64.deb`

Ensure that you are using the most up-to-date .deb files.

#### Check if srcML is installed correctly.

1. Create a Java file (for example, `mycode.java`) and write a sample Java code snippet (for example, `public class A {}`).
2. Save the Java file on your desired directory.
3. In terminal navigate to that directory.
4. Run `srcml mycode.java`.
5. Check to see if the output is an xml text.
The output would look like this:
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<unit xmlns="http://www.srcML.org/srcML/src" revision="0.9.5" language="Java" filename="mycode.java"><class><specifier>public</specifier> class <name>A</name> <block>{}</block></class></unit>
```

# 2. Installing the plugin

ActiveDocumentation is implemented for two IDEs; IntelliJ and VS Code.

## IntelliJ IDE

1. Download [ActiveDocumentationPlugin.zip](https://github.com/devuxd/ActiveDocumentation/releases/download/ActiveLLM/ActiveDocumentationPlugin.zip).

* `ActiveDocumentationPlugin.zip` is the plugin file (Do NOT unzip the file).

2. Install ActiveDocumentationPlugin.zip as [instructed in the official website](https://www.jetbrains.com/help/idea/managing-plugins.html#install_plugin_from_disk).

## VS Code

To install the VS Code extension:

1. Download [activedoc-0.0.3.vsix](https://github.com/devuxd/ActiveDocumentation-VSCode/releases/download/ActiveLLM/activedoc-0.0.3.vsix).
2. Open VS Code.
3. Go to the Extensions view by clicking on the square icon on the sidebar or pressing Ctrl+Shift+X.
4. Click on the "..." menu at the top of the Extensions view and select "Install from VSIX...".
5. Navigate to the `activedoc-0.0.3.vsix` file, select it, and click "Open".

# 3. Adding `spmf.jar`

This file is a library which is essential for the process of extracting design rules from the codebase.

1. Download [`spmf.jar`](https://github.com/devuxd/active-doc-client/releases/download/ActiveLLM/spmf.jar).
2. Open any java project that you want to work on in the IDE.
3. Copy it to the **root directory** of the project open in the IDE.

#### Note
This file should be added to the directory of any java project that you want to work on.

# 4. Running the web-app

1. Download the [zipped package](https://github.com/devuxd/active-doc-client/releases/download/ActiveLLM/ActiveDoc-LLM-logged.zip).
2. Unzip the package.
3. Open `index.html` in the browser (preferably Chrome).

# Notes

* Make sure only **ONE** project is open in the IDE.
* If more projects are open, close all and re-open one project.
* If after mining design rules, no design rule is found, make sure `spmf.jar` files is correctly added to the root directory.
* If the web-app doesn't respond, refresh the web-app.
* If the IDE throws an error for websocket, `Address already in use`, close the IDE and wait for a few minutes, and open the IDE again. (This error is not relevant to the IDE, so clearing the cache is not effective.)

