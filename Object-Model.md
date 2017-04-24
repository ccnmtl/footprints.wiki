# Overview
The Footprints object model was designed to support a fragmentary, ambiguous data set. The project team's overarching goals were to create a model that strongly enforced data integrity, minimized duplication and allowed entry flexibility. These goals were reached by minimizing required fields, carefully adding constraints across objects and constructing normalized relationships between people, places and roles.

The object model, like all models, is a back-end construct that can look quite different in the front-end interface. Developing an understanding for how the data is stored can be helpful for both new developers and data contributors.

# Related Models
The Footprints related models describe a person, place or date that plays a part in the overall Footprint narrative. A few supporting models are left out of this detailed description, i.e. Language and Digital Format, as they are self-explanatory.

### [Extended Date](https://github.com/ccnmtl/footprints/blob/master/footprints/main/models.py#L115)
The ExtendedDate models an ambiguous or uncertain date, and is based on the Library of Congress' [Extended Date Time Format](https://www.loc.gov/standards/datetime/). Dates are serialized and stored in the EDTF format as a string, then reconstituted for sorting and searching.

### [StandardizedIdentification](https://github.com/ccnmtl/footprints/blob/master/footprints/main/models.py#L408)
The [StandardizedIdentification](https://github.com/ccnmtl/footprints/blob/master/footprints/main/models.py#L408) model along with the [StandardizedIdentificationType](https://github.com/ccnmtl/footprints/blob/master/footprints/main/models.py#L393) capture an authority's normalized way of referencing a person, place, literary work or imprint. For example, the [Sefer Rav Mordekhai](http://footprints.ccnmtl.columbia.edu/writtenwork/311/) is identified by the Library of Congress as [n 85045465](https://lccn.loc.gov/n85045465). Other listed authorities are Bibliography of the Hebrew Book, VIAF, The Getty Thesaurus of Geographic Names and WorldCat (OCLC).

### [Person](https://github.com/ccnmtl/footprints/blob/master/footprints/main/models.py#L435)
The Person model describes, well, a unique person living or dead.

### [Role](https://github.com/ccnmtl/footprints/blob/master/footprints/main/models.py#L271)
A Role describes  

[Written Work a.k.a. Literary Work]()
A literary work is a written composition that might circulate in any number of manuscript or printed versions.

Imprint

Book Copy

Footprint
A footprint is evidence of a literary work at a moment in time and space, e.g. an auction catalog listing the sale of a book.