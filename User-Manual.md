There are 4 steps for setting up ActiveDocumentation:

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
 * Run `brew install antlr2`
 * Run `export HOMEBREW_NO_INSTALL_FROM_API=1`
 * Run `brew edit antlr2` which will automatically edit the repository file using vim
 * Type `i` to enable editing 
 * Find the line `keg_only :versioned_formula` add # in front of it to comment out the line
 * Find the line `disable! date: "xxxx", because: xxxx`, add # before it to comment out this line
 * Click on the escape button and type `:wq`  to save and exit edit
 * Run `HOMEBREW_NO_INSTALL_FROM_API=1 brew install antlr2`

2. Install boost `brew install boost`
3. Install cmake `brew install cmake`

#### Download and unzip the srcML package for macOS from [here](http://131.123.42.38/lmcrs/beta/srcML-MacElCapitan.tar.gz). Then copy the executable `srcml` file to `/usr/local/bin` and `libsrcml.dylib` to `/usr/local/lib`.
1. Navigate to the unzipped downloaded package. `cd srcML`.
1. Run `sudo cp lib/libsrcml.dylib /usr/local/lib` (enter your password when prompted)
2. Run `sudo cp bin/srcml /usr/local/bin`

#### Check if srcml is installed correctly.
1. Create a Java file (for example, `mycode.java`) and write a sample Java code snippet (for example, `public class A {}`).
2. Save the Java file on your desired directory.
3. In terminal navigate to that directory.
4. Run `srcml mycode.java`.
* Your system may block `srcml` and/or `libsrcml.dylib` for security.
* You need to [overrule this block](https://support.apple.com/guide/mac-help/apple-cant-check-app-for-malicious-software-mchleab3a043/mac).
5. Check to see if the output is an xml text.

## Windows

1. Download the installer for Windows: [32bit](http://131.123.42.38/lmcrs/beta/srcML-Win.exe) or [64bit](http://131.123.42.38/lmcrs/beta/srcML-Win-64.exe).
2. Use the installation wizard to install srcML.
3. Make sure the path that is selected  for installation is "C:\Program Files\srcML 0.9.5\". On Windows, this is likely not the default installation path, so be sure to change it if not.

In the case that you install srcML, but run the console and get the error:
```Cannot run program “C:\Program Files\srcML 0.9.5\bin\srcml” ```
Because the system cannot find the file specified
In the `bin` folder there is a `srcml.exe`, it is likely that you have not:
- installed the right version of srcML 0.9.5, and/or
- installed srcML in the right path

Uninstall all places where srcML has been installed. Make sure you have the right srcML version. Follow the installation wizard and be sure to select the correct path for installation: "C:\Program Files\srcML 0.9.5\".

#### Check if srcml is installed correctly.
1. Create a Java file (for example, `mycode.java`) and write a sample Java code snippet (for example, `public class A {}`).
2. Save the Java file on your desired directory.
3. In terminal navigate to that directory.
4. Run `srcml mycode.java`.
5. Check to see if the output is an xml text.

## Linux
When installing srcml, you may encounter the following error message: `srcml: error while loading shared libraries: libcrypto.so.1.1: cannot open shared object file: No such file or directory.`

This issue may arise due to differences in OpenSSL versions on modern Linux systems. To resolve this problem, please follow these steps:

1. Download the required libssl package:
`wget http://nz2.archive.ubuntu.com/ubuntu/pool/main/o/openssl/libssl1.1_1.1.1f-1ubuntu2.19_amd64.deb`

2. Install the downloaded package using dpkg (replace `libssl1.1_1.1.1f-1ubuntu2.19_amd64.deb` with the actual filename if it has changed):
`sudo dpkg -i libssl1.1_1.1.1f-1ubuntu2.19_amd64.deb`

Ensure that you are using the most up-to-date .deb files.

#### Check if srcml is installed correctly.

1. Create a Java file (for example, `mycode.java`) and write a sample Java code snippet (for example, `public class A {}`).
2. Save the Java file on your desired directory.
3. In terminal navigate to that directory.
4. Run `srcml mycode.java`.
5. Check to see if the output is an xml text.

# 2. Installing the plugin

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

# 3. Opening the web-app

1. Download the [zipped package](https://github.com/devuxd/active-doc-client/releases/download/ActiveLLM/ActiveDoc-LLM-logged.zip).
2. Unzip `ActiveDoc-LLM-logged.zip`.
3. Open `index.html` in the browser.

# 4. Adding `spmf.jar`

1. Download [`spmf.jar`](https://github.com/devuxd/active-doc-client/releases/download/ActiveLLM/spmf.jar).
2. Copy it to the root directory of the project open in the IDE.

