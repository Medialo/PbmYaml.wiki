### Step 1

***
Choose you decencies software:

| Maven | Gradle |
|-|-|


[create an anchor](#anchors-in-markdown)

### Step 2 - Maven(#some-markdown-heading)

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
