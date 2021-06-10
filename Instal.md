### Step 1

***
Choose you dependencies software:

| [Maven](#step-2---maven)| [Gradle](#step-2---gradle)|
|-|-|


### Step 2 - Maven

***

```
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```


```
	<dependency>
	    <groupId>com.github.Medialo</groupId>
	    <artifactId>PbmYaml</artifactId>
	    <version>Tag</version>
	</dependency>
```


### Step 2 - Gradle 

***

```
	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
```

```
	dependencies {
	        implementation 'com.github.Medialo:PbmYaml:Tag'
	}
```

### Step - 3 Version

***

Replace the Tag by any PbmYaml version.

Latest version: [![Latest version](https://jitpack.io/v/Medialo/PbmYaml.svg)](https://jitpack.io/#Medialo/PbmYaml)