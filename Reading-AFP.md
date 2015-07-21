You have three options in order to read APF:
* Using org.afplib.io.AfpInputStream which is a java.io.InputStream
* Using org.afplib.io.AfpFile which is a java.io.RandomAccessFile
* Using org.afplib.io.AfpMappedFile which uses a java.nio.MappedByteBuffer to map the file into memory.

The last one was implemented suspecting this will speed up I/O on large AFP files, but in reality no performance gain could be measured.

So usually if you want to read AFP you'll use some code like this:
```java
try (AfpInputStream afpin = new AfpInputStream(new FileInputStream(file))) {
	SF sf;
	while((sf = afpin.readStructuredField()) != null) {
		...
	}
}
```
If you need to mark certain structured fields, e.g. the position of a resource or a page you can use getCurrentOffset() to save the current data stream position. This can be used to position the underlying InputStream (e.g. the FileInputStream) - NOTE: This won't work if you are using BufferedInputStream (see below):
```java
FileInputStream fis = new FileInputStream(file);
AfpInputStream ain = new AfpInputStream(fis);
while((sf = ain.readStructuredField()) != null) {
	if(sf instanceof BDT) {
		beginDocument = ain.getCurrentOffset();
	}
}
...
// rewind to the BDT
fis.getChannel().position(beginDocument);
```

If you are reading rather large files you may want to use BufferedInputStream:
```java
try(AfpInputStream ain = new AfpInputStream(new BufferedInputStream(new FileInputStream(file)))) {
}
```