Welcome to the com.castsoftware.uc.lombok wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides documentation on how Project Lombok interacts with JEE analysis.... TOBE continued.    


<a name="situation"></a>
# In what situation should you install this extension?    
* When your JEE application uses Project Lombok' annotation, and you want to analyze the application with good results.        

How can one notice such a configuration is required ?     
* When the Java application's survey lists `Project Lombok` in libraries used.    
* When the Maven project file lists `lombok`as dependency.    
* When some message are listed in JEE Analyzer log (JEE Analyzer v1.0.x), as follow :    
 
TOBE
  

**Supported versions of Project Lombok, for the last release of extension:    

| Library name             | version                                   | promoted in AIP since V. |
| -------------------------|:----------------------------------------- |:------------------------ |
| Project Lombok           | All versions from **v0.8.1** to **v1.18.8**| not planned              |





<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

TOBE    

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions




<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in XXXXXXXXXXXX      

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**JEE analyzer log**     

**TODO AGR: replace with JEE analyzer messages**    
    
...    

<a name="expect"></a>
# What results can you expect?

AIP analysis JEE log will reflect the fact that the uage of Lombok project annotation affects the ability to parse the source code : not Java syntax compliant.    

With automation of Delombok, the analysis process is streamlined and results made more accurate.     

TOBE    


<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- provide full Delombok automation    
- provide statistics on Lombok annotation usage    
- provide estimation on impact of not delombking for AIP analysis results    

<a name="RNs"></a>
## Release Notes

## Version 1.0.0 Release Notes
* Initial publication




