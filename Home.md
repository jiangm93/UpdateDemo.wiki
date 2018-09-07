Welcome to the UpdateDemo wiki!
![](https://github.com/jiangm93/wiki/blob/master/appupdate2.png)
![](https://github.com/jiangm93/wiki/blob/master/appupdate1.png)
How to

To get a Git project into your build:

_**GRADLE**_
Step 1. Add the JitPack repository to your build file

Add it in your root build.gradle at the end of repositories:

	allprojects {
		repositories {
			...
			maven { url 'https://www.jitpack.io' }
		}
	}
Copy

Step 2. Add the dependency

	dependencies {
	        implementation 'com.github.jiangm93:UpdateDemo:1.0.0'
	}


_**MAVEN:**_

Step 1. Add the JitPack repository to your build file 
maven：

	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://www.jitpack.io</url>
		</repository>
	</repositories>
Copy

Step 2. Add the dependency

	<dependency>
	    <groupId>com.github.jiangm93</groupId>
	    <artifactId>UpdateDemo</artifactId>
	    <version>1.0.0</version>
	</dependency>
Copy

