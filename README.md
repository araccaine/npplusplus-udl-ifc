# npplusplus-udl-ifc
**User defined language for IFC step physical files for text editor Notepad++**

## Purpose
[Notepad++](https://github.com/notepad-plus-plus/notepad-plus-plus) (or `np++` for short) is a great text editor. It supports custom syntax highlighting ([UDL](https://github.com/notepad-plus-plus/userDefinedLanguages/), user defined language). Because there was no support for `.ifc` or `.spf` files I created my own UDL. It is optimized for IFC. Other STEP files may not work.

## Usage

Download the UDL file: [ifc_StepPhysicalFile_StandardDesign.xml](https://raw.githubusercontent.com/araccaine/npplusplus-udl-ifc/main/ifc_StepPhysicalFile_StandardDesign.xml).[^1]

[^1]: The official list with lots of other great UDLs can be found at [`notepad-plus-plus/userDefinedLanguages`](https://github.com/notepad-plus-plus/userDefinedLanguages).

The official guide for using UDL can be found at [npp-user-manual.org](https://npp-user-manual.org/docs/user-defined-language-system/).

## Examples

### Example 1: Office building
Syntax highlighting in `np++`:

<img height="220" alt="Screenshot np++ KIT" src="KITexampleOffice.png" />

Just as reference: this is how this building looks in a CAD programm:

<img height="220" alt="Office Buidling KIT" src="https://www.ifcwiki.org/images/e/e1/Download-Buerogebaeude.png" />

`.ifc` file: [KIT IFC Examples from IfcWiki](https://www.ifcwiki.org/index.php?title=KIT_IFC_Examples) from Karlsruhe Institute of Technology (KIT)

### Example 2: Spatial Structure
Syntax highlighting in `np++`:

<img height="220" alt="Screenshot np++ IFC" src="IFCexampleSpacialStructure-new.png" />

`.ifc` file: [Spatial Structure 3](https://github.com/buildingSMART/Sample-Test-Files/tree/master/IFC%204.3/SpatialStructure_3)[^2] from BuildingSMART
[^2]: Unfortunately this file is not available anymore

## Known issues
- Square brackets inside quotation marks are highlighted as delimiter but should be just text instead (see line 3 in KIT example screenshot)
- Most `.ifc` files are quite large. Files with more than a few Megabyte may make `np++` really slow with syntax highlighting. If you want to load larger files consider disabling syntax highlighting for `.ifc` first or rename the file before opening it.

## Additional Information
The Industry Foundation Classes or short [IFC](https://technical.buildingsmart.org/standards/ifc/) is a data model intended to describe architectural, building and construction industry data. One way to exchange these data models is the [STEP Physical File format for IFC](http://www.steptools.com/stds/ifc/) which is a structured text file. It is defined by [ISO 10303-21:2016](https://www.iso.org/standard/63141.html) which is unfortunately non-free.

Some basic syntax can be found at the [Library of Congress (loc.gov)](https://www.loc.gov/preservation/digital/formats/fdd/fdd000448.shtml) and at [steptools.com (.pptx file warning)](http://www.steptools.com/stds/step/p21e3_final_review.pptx).
