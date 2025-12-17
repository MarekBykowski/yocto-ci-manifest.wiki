CDPK tests

| Test | Description | 
|-----------------|----------------|
| cpdkMalloc-test-api ||
| cpdkMalloc-test-api-fill ||
| cpdkMalloc-test-stress ||
| cpdk_HelloContinent ||
| cpdk_HelloGalaxy ||
| cpdk_HelloHemisphere ||
| cpdk_HelloMars ||
| cpdk_HelloMoon ||
| cpdk_HelloSaturn ||
| cpdk_HelloWorld ||
| cpdk_basic_test ||
| cpdk_create_basic ||
| skipList-container-test ||
| skipList-map-compare-test ||
| skipList-mt-test ||
| skipList-test ||





<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/mbykowsx/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/mbykowsx/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:136;
	mso-number-format:General;
	text-align:general;
	vertical-align:middle;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{text-align:center;}
.xl64
	{text-align:center;
	border:.5pt solid windowtext;}
.xl65
	{text-align:center;
	border:.5pt solid windowtext;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Exec   name | Test name | Number of threads | Number of objects | Additional pages per   object | Number of words in a   page that utilized in test | Data   test algorithm | Data object location | Sync object location
-- | -- | -- | -- | -- | -- | -- | -- | --
dataTestBaseIndependent | dataTestBaseIndependent64 | dataTestSimpleHashStatic | dataTestSimpleDynamic | dataTestSimpleHashIndependent
cpdk_HelloWorld | HelloWorld | Number of HW cores | 2 | 3 | 256 |   |   | v | v | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloContinent | HelloContiment | 1 | 1 | 1 | 8 |   | v |   |   |   | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloHemisphere | HelloHemisphere | 1 | 2 | 0 | 4 | v |   |   |   | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloMoon | HelloMoon | Number of HW cores | 2 | 3 | 16 |   |   | v | v | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloMars | HelloMars | Number of HW cores | 512 | 0 | 8 |   | v |   |   | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloSaturn | HelloSaturn | Number of HW cores | 1024 | 3 | 32 |   |   |   |   | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present
cpdk_HelloGalaxy | HelloGalaxy | Number of HW cores | Tests to all CXL   memory | 3 | 32 |   |   | v | v | v | Allocate in CXL   memory if present | Allocate in CXL   memory if present



</body>

</html>
