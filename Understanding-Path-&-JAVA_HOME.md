# Contents
* [What is `Path` for?](#what-is-path-for)
* [`JAVA_HOME`](#java_home)
* [How would I change which Java my OS tries using?](#how-would-i-change-which-java-my-os-tries-using)

___

# What is `Path` for?

### `Path` is a list of directories that contain executable programs

When you run a command, such as

```
java -version
```

Your OS will look through the directories specified on the path for a program named `java`

You can find the location of the program by running the following command

* **Windows**

```
where java
```

* **Linux & Mac**

```
whereis java
```

# If a folder containing Java is _not_ defined on the Path...

* Running `java` commands will display an error message "Cannot be found" or "Is not installed"

* Running `where` commands will display an error message "Cannot find the files" or a blank path (such as `java: ` with no actual value)

* Double clicking a JAR file may result in nothing happening (since Java isn't properly installed)

___

# Viewing what's on your system's Path

Open the terminal/command prompt on your machine

* **Windows** _(not case sensitive)_

```
echo %path%
```

<ins>**TODO**</ins>- Include UI view

* **Linux & Mac** _(case sensitive)_

```
$PATH
```

<ins>**TODO**</ins> - Include scoping

___

# `JAVA_HOME`

<ins>**TODO**</ins> - Explain why JAVA_HOME is required by some programs

___

# How would I change which Java my OS tries using?

<ins>**TODO**</ins> - Explain path priority