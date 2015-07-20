afplib provides some sample files. Following some usage instructions:

# CountPagesAndResources.java
This is a simple page and resource counting app. You can either provide a list of files to analyzed as command line parameters or as an input file:

    java -cp target/samples-0.0.8-SNAPSHOT-jar-with-dependencies.jar org.afplib.samples.CountPagesAndResources  testdata/*.afp
    20.07.2015 12:44:08.090 INFO   - starting...
    pages  res file
    000001 0003 testdata/ende.afp
    000001 0003 testdata/start.afp
    20.07.2015 12:44:08.317 INFO   - done...

This app counts number of BPG (Begin page) as pages and BRS (Begin Resource) as resources:
```java
AfpInputStream in = ...
SF sf;
while((sf = in.readStructuredField()) != null) {
	switch(sf.getId()) {
	case SFName.BPG_VALUE:
		pages++;
		break;
	case SFName.BRS_VALUE:
		resources++;
		break;
	}
}
```

# DumpAFP.java

# Anonymizer.java

# PDF2Overlay.java

# AfpCombine.java
