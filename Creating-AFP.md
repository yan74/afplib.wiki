An AFP file basically is a collection of structured fields. Which in turn can be a collection of triplets, repeating groups, SDFs, CSs, GOCA Commands and some attributes. An attribute can be
* a String
* an Integer
* a byte array

Triplets (SDFs, CSs, ...) are stored in a collection of type org.afplib.base.Triplet - Repeating groups are stored in a collection of type <SFName>RG:
```java
public interface PTX extends SF {
	EList<Triplet> getCS();
} // PTX

public interface MDR extends SF {
	EList<MDRRG> getRG();
} // MDR
```

In order to create structured fields or triplets (SDFs, ...) you can
* use the AfplibFactory.createXXX Method
* or use the AfpBuilder
```java
BRG brg = AfplibFactory.eINSTANCE.createBRG();
brg.setRGrpName("BRGTEST0");
Comment comment = AfplibFactory.eINSTANCE.createComment();
comment.setComment("My Comment");
brg.getTriplets().add(comment);
```
```java
BRG brg = new AfpBuilder()
	.with(AfplibPackage.BRG__RGRP_NAME, "BRGTEST0")
	.withMember(new AfpBuilder()
		.with(AfplibPackage.COMMENT__COMMENT, "My Comment")
		.create(Comment.class))
	.create(BRG.class);
```
Once you created a structured field you can save it to a JAVA Stream using AfpOutputStream:
```java
File ftmp = File.createTempFile("tmp", ".afp");
try (AfpOutputStream afpout = new AfpOutputStream(new FileOutputStream(ftmp))) {
	BRG brg = AfplibFactory.eINSTANCE.createBRG();
	brg.setRGrpName("MYRESGRP");
	afpout.writeStructuredField(brg);
}
```