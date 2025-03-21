Welcome to the com.castsoftware.labs.ims.utilities.linking wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This is an extension for creating links between IMS Cobol Program and PSB to JCL Step executing FABHX034.

<a name="situation"></a>
# In what situation should you install this extension?
If your application consists of IMS DB, use this extension.

Use Cases of Extension:
- 
Create link between IMS Cobol Program/PSB and JCL Step.

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.0, and will be also in future versions.
It has an application end extension.  
Furthermore, it has been tested with:    
- CAST AIP 8.3.28.

<a name="supporteddbms"></a>
# Supported DBMS servers


This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4| PG On Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.


<a name="preparation"></a>
## Source preparation and analysis configuration instructions
None

<a name="analysis"></a>
## Analysis processing
It has End application step.
End application step creates link between JCL Step and Cobol Program and IMS PSB.

## Checks to be performed upon analysis

Once the Extension has been used in the CAST AIP analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten


<a name="expect"></a>
# What results can you expect?

## List of links between objects
1. 1.	Call link between JCL Step and the Cobol program which name is found in second parameter of PARM list.
2. 2.	Call link between JCL Step and IMS PSB which name is found in third parameter of PARM list.

<a name="graphical"></a>
## Sample graphical view in Enlighten
![jcl_step_to_cobol_psb](https://github.com/CAST-Extend/com.castsoftware.labs.ims.utilities.linking/blob/main/JCL_Step_to_Cobol_Program.png)

<a name="rules"></a>
## List of quality rules
none


<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements
JCL Symbolic parameters is not supported in extension sdk.

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast labs Community.
support of FABHX034

## Version 1.0.1 Release Notes
* Added Linux compatibility
