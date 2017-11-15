**Login**
* inputs
* * AIS Url (store in localStorage)
* * JDE User ID (store in localStorage)
* * JDE Password (store in sessionStorage)
* Output
* * AIS Url in localStorage (browser persistent)
* * JDE User ID in localStorage
* * JDE Password in sessionStorage (server-side session persistent)
* * Environment in sessionStorage (retrieved from /defaultconfig)
* * Webserver in sessionStorage (retrieved from /defaultconfig)
* * Ais Version in sessionStorage (retrieved from /defaultconfig)
* * Token in sessionStorage (retrieved from /tokenrequest)
* * User Name in sessionStorage (retireved from W01012B /formservice, using addressNumber from /tokenrequest if available)

**Connection Manager**
* * Events - handles a loggedIn event or checks for token in LS
* * Display - logged in state - user info - progress bar for system activity and login

**Filter Table**
Title – String value for table title display
·         Columns – Object array with column meta information:
o    id: the column identifier that matches field names in the data object
o    numeric: boolean resulting in right or left aligning
o    padding: boolean for using padding or not
o    label: column header tekst
o    width: column width
·         Data – Object array with data records
·         OrderBy – Default column id for initial sorting
·         Order – Initial sorting specification ‘asc’ or ‘desc’
·         Selection – Boolean to activate selection checkboxes and selection functions as Delete, Edit, Copy
·         Theme – React using material-ui supports a ‘light’ or ‘dark’ look and feel theme
·         Transparent – Boolean to activate transparent component display
·         Pagination – Boolean to activate pagination functionality
·         OnDelete – Callback function when select action Delete was used
·         OnEdit – Callback function when select action Edit was used
·         OnCopy – Callback function when select action Copy was used

**Form Builder**


**List to Edit Details**


**Navigation / Theme Manager**














