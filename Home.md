Welcome to the open-cheatsheet wiki!

# Open Architecture/Design Decisions in scope of Software Management

Scope: That document lists all known open decisions to be taken for specification for thin-edge Software Management.

## Decisions

Decision-1 | Keeping order of SW-list?&nbsp;
--- | --- 
**Problem Statement** | In which order shall items of sw-list be processed? Shall order from Cloud be kept, or shall thin-edge re-order the list for some reason?
**Impacted SW Components** | TBD
**Approach #1** | **Description:** Keeping order inside sw-list from Cloud to enable Cloud operator to dictate the order of processing. 
&nbsp;|**Implications:** Would allow the cloud operator:<br/>- to manage package dependencies within on package type (Example: 1st install debain package "foo", 2nd install debian package "bar")<br/>- to manage package dependencies beyond package types (1st install debian package "foo", 2nd install APAMA package "bar")<br/>- to install package type per package type (1st install all debain packages, 2nd install APAMA packages)<br/>TODO: add drawbacks
**Approach #2** | **Description:** Hardcoding some as best expected order into the agent.<br/>Potential order:<br/> - 1st process per package type ("debian", ...)<br/> - then 2nd per operation ("remove, install").
&nbsp;|**Implications:** TODO: add benefit and drawbacks

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
  

Decision-2 | &nbsp;
--- | --- 
**Problem Statement** | &nbsp;
**Impacted SW Components** | &nbsp;
**Approach #1** | **Description:**
&nbsp;|**Implications:**

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
  