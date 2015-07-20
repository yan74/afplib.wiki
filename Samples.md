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
DumpAFP reads an AFP file and dumps its structured fields, triplets, etc. as well as their attributes as human readable text. Example output:
```bash
java -cp target/samples-0.0.8-SNAPSHOT-jar-with-dependencies.jar org.afplib.samples.DumpAFP  testdata/start.afp
...
BDT  number:44,offset:368241,id:13871272,length:19,rawData:null,charset:null,DocName:,Reserved:0,
IMM  number:45,offset:368260,id:13872076,length:17,rawData:null,charset:null,MMPName:MM000000,
BPG  number:46,offset:368277,id:13871279,length:17,rawData:null,charset:null,PageName:,
BAG  number:47,offset:368294,id:13871305,length:9,rawData:null,charset:null,AEGName:null,
MPO  number:48,offset:368303,id:13872088,length:27,rawData:null,charset:null,
  MPORG  label:null,charset:null,fileOffset:0,tripletLength:0,tripletId:0,tripletNumber:0,RGLength:18,
    ResourceLocalIdentifier  label:null,charset:null,fileOffset:0,tripletLength:0,tripletId:0,tripletNumber:0,ResType:2,ResLID:1,
    FullyQualifiedName  label:null,charset:null,fileOffset:0,tripletLength:0,tripletId:0,tripletNumber:0,FQNType:132,FQNFormat:0,FQName:O1VORNAL,
...
```
The key to the dumping is using EMF functions that can give you per EObject (all structured fields and triplets are EObjects) the list of attributes and containment features:

```java
// print all attributes of an e.g. structured field
private static void printAttributes(EObject eobj) {
	for(EAttribute atr : eobj.eClass().getEAllAttributes()) {
		System.out.print(atr.getName()+":"+eobj.eGet(atr)+",");
	}
}
```


# Anonymizer.java
Anonymizer goes through an AFP file and finds all TRN control sequences and changes its contents so that pages still show text but not in a readable format. It does assume that all TRNs are encoded in EBCDIC and will replace vowels with random vowels, consonants with random consonants and digits with random digits. Everything else will be replaced with an x - so if text is not encoded in EBCDIC you will only see the same character.

```bash
java -cp target/samples-0.0.8-SNAPSHOT-jar-with-dependencies.jar org.afplib.samples.Anonymizer  testdata/start.afp tmp/start-anon.afp
```
This code makes use of AfpFilter which is called on every structured field read, giving the filter code the chance to change it, drop it or leave it unchanged.
```java
public STATE onStructuredField(SF sf) {
	switch(sf.getId()) {
	case SFName.PTX_VALUE:
		PTX ptx = (PTX) sf;
		for(Triplet t : ptx.getCS()) {
			if(t instanceof TRN) anonymize((TRN) t);
		}
		return STATE.MODIFIED;
	}
	return STATE.UNTOUCHED;
}
```
Notice the two different methods to tell which type a structured field / triplet is:
* sf.getId() -> returns the ID enumerated in SFName
* t instanceof TRN -> uses JAVA instanceof

# PDF2Overlay.java
This sample code shows you how to create AFP resources. It uses a PDF as input and creates an AFP object container resources as output:
```bash
java -cp target/samples-0.0.8-SNAPSHOT-jar-with-dependencies.jar org.afplib.samples.PDF2Overlay  testdata/mushrooms.pdf tmp/O1MUSHRO
```
It uses AfpBuilder to construct new structured fields already set with attributes and filled with triplets:
```java
String ovlName = ...
AfpOutputStream out = ...

out.writeStructuredField(new AfpBuilder()
	.with(AfplibPackage.BRS__RS_NAME, ovlName)
	.withMember(new AfpBuilder()
		.with(AfplibPackage.RESOURCE_OBJECT_TYPE__OBJ_TYPE, ResourceObjectTypeObjType.CONST_OVERLAY_VALUE)
		.with(AfplibPackage.RESOURCE_OBJECT_TYPE__CON_DATA, new byte[] {0,0,0,0,0,0,0})
		.create(ResourceObjectType.class))
	.create(BRS.class));
```
This creates a new BRS (Begin Resource) and sets its attribute RsName to the variable ovlName and also adds a triplet to the structured field. The triplet is a ResourceObjectType with ObjType = Overlay and ConData = binary 0.

# AfpCombine.java
AfpCombine is a rather complex example. It uses several AFP files as input and creates one AFP file combining all input files and their resources. The tricky part is when two input files have resources with the same name but different content. The code detects such incidents and renames one resource to a new name and then tries to find all references to the renamed resource and renaming the references as well.

This really could use some more explanation :)

```
java -Dlog4j.configuration=debug.properties -cp target/samples-0.0.8-SNAPSHOT-jar-with-dependencies.jar org.afplib.samples.AfpCombine testdata/*.afp -o tmp/out.afp 
20.07.2015 16:20:36.167 INFO   - starting...
20.07.2015 16:20:36.172 DEBUG  - in: testdata/ende.afp:testdata/start.afp
20.07.2015 16:20:36.173 DEBUG  - out: tmp/out.afp
20.07.2015 16:20:36.332 DEBUG  - processing formdef
20.07.2015 16:20:36.335 DEBUG  - testdata/ende.afp: found medium map MM000000
20.07.2015 16:20:36.338 DEBUG  - testdata/ende.afp@118-227: found MM000000, hash 7a2ab1111745f6dc63b6ddee8fd451
20.07.2015 16:20:36.349 DEBUG  - testdata/ende.afp@253-824: found ResourceKey [type=252, name=O1VORNAL, objId=null], hash 687cb2c2ff6aadf6f28fbe9efc390d9
20.07.2015 16:20:36.360 DEBUG  - testdata/ende.afp@824-368200: found ResourceKey [type=146, name=Arial Regular, objId=06072b12000401013300000000000000], hash ef198ff8655f9b7987b728e288b17bfe
20.07.2015 16:20:36.361 DEBUG  - processing formdef
20.07.2015 16:20:36.362 DEBUG  - testdata/start.afp: found medium map MM000000
20.07.2015 16:20:36.362 DEBUG  - testdata/start.afp@118-235: found MM000000, hash dfb570f28067e1b47bc28221ea682521
20.07.2015 16:20:36.363 DEBUG  - testdata/start.afp@261-848: found ResourceKey [type=252, name=O1VORNAL, objId=null], hash 9d43ea8bcd9ca862d0a4f65b4fd43
20.07.2015 16:20:36.366 DEBUG  - testdata/start.afp@848-368224: found ResourceKey [type=146, name=Arial Regular, objId=06072b12000401013300000000000000], hash ef198ff8655f9b7987b728e288b17bfe
20.07.2015 16:20:36.366 DEBUG  - comparing resources in ende.afp and start.afp
20.07.2015 16:20:36.367 DEBUG  - start.afp: renaming resource O1VORNAL to O19D43EA
20.07.2015 16:20:36.370 DEBUG  - resource Arial Regular is same in ende.afp and start.afp
20.07.2015 16:20:36.370 DEBUG  - start.afp: renaming medium map MM000000 to MM7A2AB1
20.07.2015 16:20:36.370 DEBUG  - writing medium map MM000000 from ende.afp
20.07.2015 16:20:36.371 DEBUG  - writing medium map MM000000 as MM7A2AB1 from start.afp
20.07.2015 16:20:36.839 INFO   - writing resource group
20.07.2015 16:20:36.845 DEBUG  - writing resource O1VORNAL from ende.afp
20.07.2015 16:20:36.846 DEBUG  - writing resource Arial Regular from ende.afp
20.07.2015 16:20:36.857 DEBUG  - writing resource O1VORNAL as O19D43EA from start.afp
20.07.2015 16:20:36.858 DEBUG  - not writing resource Arial Regular again
20.07.2015 16:20:36.869 INFO   - writing documents from ende.afp
20.07.2015 16:20:36.894 INFO   - writing documents from start.afp
20.07.2015 16:20:36.906 INFO   - done.
```

