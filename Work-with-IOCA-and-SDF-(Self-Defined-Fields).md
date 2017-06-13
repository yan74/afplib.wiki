Structured Fields (SF) can have mandatory and optional attributes as well as a variable number of Triplets. See e.g. BeginDocument (BDT):

    public interface BDT extends SF {
	String getDocName();
	void setDocName(String value);
	Integer getReserved();
	void setReserved(Integer value);
	EList<Triplet> getTriplets();
    }

This has a docName of type String and a reserved of type Integer. It also contains a list of Triplet(s).

In IOCA there is a similar concept for IPD containing SDFs - which in afplib is modeled as a Triplet:

    public interface BeginImage extends Triplet {
	Integer getOBJTYPE();
	void setOBJTYPE(Integer value);
    }

You would assume that an IPD contains a list of Triplet(s). However this is not possible since a SDF may be contained in more than one IPD. For example the image data is carried in ImageData:

    public interface ImageData extends Triplet {
 	byte[] getDATA();
	void setDATA(byte[] value);
    } // ImageData

DATA may contain a large number of bytes - the size limit for a Structured Field is 32 kBytes, so an ImageData may span across multiple IPD depending on the size in DATA. So there is no one-to-many relationship between IPD and SDFs, but a many-to-many. This is why an IPD looks like this:

    public interface IPD extends SF {
	byte[] getIOCAdat();
	void setIOCAdat(byte[] value);
    } // IPD

To construct SDFs from IPDs you use org.afplib.io.SDFHelper:

    public static Triplet[] ipds2sdf(List<IPD> ipds);

and vice versa:

    public static IPD[] sdf2ipds(List<Triplet> triplets);

