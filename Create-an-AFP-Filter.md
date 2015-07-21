When working with large AFP files you don't want to load the full AFP into memory and start manipulating data and then save it back. Often you can create a filter that modifies data "on the fly". AfpFilter allows you to run filtering code on structured fields while they are being loaded. Typical examples are:

* Scramble the content of all TRN so that sensitive data on pages is hidden
* Drop all TLEs and NOPs (meta data)

In order to run AfpFilter you have to implement org.afplib.io.Filter:

```java
public interface Filter {
	enum STATE { DROP, MODIFIED, UNTOUCHED, STOP }
	STATE onStructuredField(SF sf) throws IOException;
}
``` 

The onStructureField method is called per structured field and is expected to return:

* DROP, if the structured field is to be dropped - not saved to the output
* MODIFIED, if the filter did something to the structured field
* UNTOUCHED, if the filter did nothing
* STOP, if the processing should be stopped - no more output is produced.

Example of an anonymizer:
```java
public static void main(String[] args) {
	try (AfpInputStream in = new AfpInputStream(
			new BufferedInputStream(new FileInputStream(args[0])));
			AfpOutputStream out = new AfpOutputStream(
					new BufferedOutputStream(new FileOutputStream(args[1])))) {

		AfpFilter.filter(in, out, new Filter() {
			@Override
			public STATE onStructuredField(SF sf) {
				switch(sf.getId()) {
				case SFName.PTX_VALUE:
					PTX ptx = (PTX) sf;
					for(Triplet t : ptx.getCS()) {
						if(t instanceof TRN) {
							anonymize((TRN) t);
						}
					}
					return STATE.MODIFIED;
				}
				return STATE.UNTOUCHED;
			}
		}); 
		
	} catch (IOException e) {
		e.printStackTrace();
	}
}
```
