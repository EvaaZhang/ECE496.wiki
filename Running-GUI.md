**Running the GUI **

This guide explains the steps to run the GUI for the Puzzle Game in Java Swing, including detailed instructions for setting up the project and resolving common issues.  


**Prerequisites**

**1. Java Development Kit (JDK)**
* Ensure JDK 8 or later is installed. You can download it from [Oracle](https://www.oracle.com/java/technologies/javase-downloads.html) or use OpenJDK.
* Verify installation by running:  
      _java -version_

**2. Git**
* Make sure Git is installed for cloning the repository.
* Verify installation by running:  
      _git --version_

**3. Text Editor/IDE**
* Recommended: IntelliJ IDEA, Eclipse, or Visual Studio Code.

**4. Operating System**
* This project is compatible with Linux, Windows, or macOS.  


***

**Steps to Run a Java GUI Application**  

**1. Obtain the Source Code**  
* Download or clone the repository containing the Java GUI application source code.
* Example: Clone a repository using Git:  
    git clone <repository_url>  

**2. Navigate to the Source Directory**
* Open a terminal or command prompt and navigate to the folder containing the .java files.
cd path/to/project/src  

**3. Compile the Java Files**
* Compile all the Java source files using the javac command.  
    javac *.java
* For projects with a package structure:  
    javac package_name/*.java  

**4. Run the Application**   
* Identify the main class (the file containing the public static void main(String[] args) method).  
* Run the application using the java command:  
    java package_name.MainClassName
* If the application does not use a package, simply run:    
    java MainClassName



***



**Steps to Run the Puzzle Game**

**1. Clone the Repository**
* Open a terminal and run the following command to clone the repository:  
git clone https://github.com/Demonf00/Puzzle-game-in-Java-Swing.git  
    This will download the project files to your local machine.

**2. Navigate to the Project Directory**

_cd Puzzle-game-in-Java-Swing_


**3. Compile the Source Code**
* Navigate to the directory containing the source code (usually src/) and compile the Java files.  

_javac com/zetcode/*.java_  

* Common Errors:  
    If you encounter Could not find or load main class, ensure you're in the correct directory and the package structure matches the source code.

**4. Run the Game**
* After compiling, run the game using the following command:  
    _java com.zetcode.Puzzle_

* Important Note:    
    Replace Puzzle with the actual main class name if it differs.

**5. Alternative: Using IDE**

* Import the project into your preferred IDE:  
    In IntelliJ IDEA, select File → Open and choose the project folder.  
    In Eclipse, use File → Import → Existing Projects into Workspace.  
* Locate the main class (Puzzle.java or equivalent), and run it directly from the IDE.
