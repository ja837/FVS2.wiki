# Project set-up instructions
1. Clone the project
2. If you will be using eclipse, set your workspace to be the repository root. You should also install the Gradle IDE from http://marketplace.eclipse.org/content/gradle-ide-pack, or you can install it from the eclipse marketplace, or by dragging and dropping the install icon to Eclipse.
<a href="http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=1640500" class="drag" title="Drag to your running Eclipse workspace to install Gradle IDE Pack"><img src="http://marketplace.eclipse.org/sites/all/themes/solstice/_themes/solstice_marketplace/public/images/btn-install.png" alt="Drag to your running Eclipse workspace to install Gradle IDE Pack" /></a> You may also find the Git plug-in useful if it is not already installed.
In Eclipse go to File -> Import -> Gradle -> Gradle Project. Choose the taxe folder in the repo and then press Build Model. You should import both Core and Desktop, the taxe project is just a necessary wrapper and will never be used for anything. Click Import and wait patiently.
3. To set up IntelliJ IDEA, clone the repository into IDEA projects folder (I used terminal for that). Now open up IDEA and select that you'll import a project from a file/folder. Select build.gradle file from FVS2/taxe/core folder. Now IDEA does some importing and downloading.
4. To setup run environment: Click Run -> Edit configurations... Click on + in upper left. Select Application and use Desktop for the name. See the following screenshot.
![Desktop configuration](http://i.imgur.com/518LbYx.png)
5. To setup JUnit tests make sure core project has dependency on gdx-backend.  This should be configured automatically.
![gdx-backend](http://i.imgur.com/UYgne4h.png)
6. In the run configuration for the tests, the working directory must be set to the assets directory in the core package.
![JUnit config](http://i.imgur.com/RtNSQxe.png)





