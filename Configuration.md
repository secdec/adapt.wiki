## ADAPT Configuration

### Configuring ADAPT behavior(adapt.config)
The file adapt.config provides nearly all of the configuration options that are necessary to operate the main program. This file provides descriptions as to the options that are listed within that file.
Please note that command line options override these options inherently. For a brief summary of command line option, see the section at the bottom of this page.

1. Open your configuration file(adapt.config) in the text editor of your choice.
2. Edit the settings to fit your needs. Below is a list of settings and what they control.

**[GENERAL_OPTIONS]** <br>
&emsp; target `<string>`: http://localhost<br>
&emsp; &emsp; This is the webservice that will be tested.<br>
&emsp; context `<string>`:  http://localhost <br> 
&emsp; &emsp; This sets the context for the zap OWASP Zap spider and scan, etc.. <br>
&emsp; confidence `<string>`: paranoid <br>
&emsp; &emsp; This limit’s returned results by matching confidence level and higher. <br>
&emsp; risk `<string>`: paranoid <br>
&emsp; &emsp; This limit’s returned results by matching risk level or higher. <br>
&emsp; detail `<string>`: full <br>
&emsp; &emsp; This changes the level of detail within the results. <br>
&emsp; nmap_script_ports `<string>`: 80 <br>
&emsp; &emsp; Specifies a specific port for the nmap script. <br>

**[OUTPUT_OPTIONS]** <br>
&emsp; filetype `<string>`: json <br>
&emsp; &emsp; This determines the resulting output’s file format. <br>
&emsp; specific_filename `<string>`: outputTest.json <br>
&emsp; &emsp; This specifies the output file name. If given _none_, a timestamped file will be generated. <br>
&emsp; append `<bool>`: on <br>
&emsp; &emsp; This determines whether a file is overwritten or added to. <br>

&emsp; **[SSH_OPTIONS]** <br>
&emsp; ssh_get_logs `<bool>`: off <br>
&emsp; &emsp; This enables/disables ssh functionality. <br>
&emsp; hostname `<string>`: localhost <br>
&emsp; This sets the host name for the ssh server. <br>
&emsp; username `<string>`: root <br>
&emsp; &emsp; This specifies the username to login to the ssh server. <br>
&emsp; password `<string>`: toor <br>
&emsp; &emsp; This specifies the password for the username to login to the ssh server. <br>
&emsp; port `<string>`: 22 <br>
&emsp; &emsp; Specifies the port on which the user connects to the ssh server. <br>
&emsp; keywords `<string>`: ERROR <br>
&emsp; &emsp;Specifies key words to search for when looking through files (case sensitive). <br>
&emsp; log_paths `<string>`: ./Desktop/Test.log ./Desktop/Test2.log <br>
&emsp; &emsp; Specifies the paths to search. Multiple paths can be included, but they; must be full paths. <br>
&emsp; read_direction `<string>`: full <br>
&emsp; &emsp; Specifies where in the file reading begins. <br>
&emsp; read_amount `<string>`: 500 <br>
&emsp; &emsp; Specifies how many lines to read from a given direction. Ignored if direction is _full_. <br>

**[OWASP_ZAP_OPTIONS]** <br> 
&emsp; passive_scanning `<bool>`: on <br>
&emsp; &emsp; Enables/disables the OWASP ZAP passive scan feature. <br>
&emsp; spider_scanning `<bool>`: on <br>
&emsp; &emsp; Enables/disables the OWASP ZAP spider scanning feature. <br>
&emsp; active_scan `<bool>`: off <br>
&emsp; &emsp; Enables/disables the OWASP ZAP active scan feature. <br>
&emsp; zap_port `<string>`: 8080 <br>
&emsp; &emsp; This setting configures the port OWASP ZAP runs on. <br>
&emsp; api_key `<string>`: 9203935709 <br>
&emsp; &emsp;Sets the api key for OWASP ZAP. Can usually remain as at default; to do so, leave as  _none_. <br>
&emsp; exclude `<string>`: /logout.php <br>
&emsp; &emsp;This setting configures a list of paths that will not be traversed during testing. <br>

**[AUTH_OPTIONS]** <br> 
&emsp; auth_module `<string>`: login_script.py <br>
&emsp; &emsp; This setting configures the authentication script the user wishes to point to. Use “none” for no authentication. <br>
&emsp; valid_username `<string>`: user <br>
&emsp; &emsp; This configures the username to be used for authentication. <br>
&emsp; valid_password `<string>`: password <br>
&emsp; &emsp; This configures the password to be used in conjunction with the username for authentication. <br>

**[OWASP_OPTIONS]** <br> 
&emsp; ident_004 `<bool>`: on <br>
&emsp; &emsp; Enables/disables the IDENT-004 test. <br>
&emsp; authn_001 `<bool>`: off <br>
&emsp; &emsp; Enables/disables the AUTHN-001 test. <br> 
&emsp; authn_002 `<bool>`: on <br> 
&emsp; &emsp; Enables/disables the AUThN-002 test. <br> 
&emsp; authn_003 `<bool>`: off <br> 
&emsp; &emsp; Enables/disables the AUTHN-003 test. <br> 
&emsp; authz_001 `<bool>`: on <br>
&emsp; &emsp; Enables/disables the AUTHZ-001 test. <br> 
&emsp; config_002 `<bool>`: off <br> 
&emsp; &emsp; Enables/disables the CONFIG-002 test. <br> 
&emsp; config_006 `<bool>`: on <br> 
&emsp; &emsp; Enables/disables the CONFIG-006 test. <br> 
&emsp; crypst_001 `<bool>`: off <br> 
&emsp; &emsp; Enables/disables the CRYPST-001 test. <br> 
&emsp; crypst_002 `<bool>`: on <br> 
&emsp; &emsp; Enables/disables the CRYPST-002. <br> 
&emsp; err_001 `<bool>`: off <br> 
&emsp; &emsp; Enables/disables the ERR-001 test. <br> 
&emsp; err_002 `<bool>`: on <br>
&emsp; &emsp; Enables/disables the ERR-002 test. <br> 
&emsp; info_002 `<bool>`: off <br> 
&emsp; &emsp; Enables/disables the INFO-002 test. <br> 
&emsp; inpval_001 `<bool>`: on <br> 
&emsp; &emsp; Enables/disables the INPVAL-001 test. <br> 
&emsp; inpval_002 `<bool>`: off <br>
&emsp; &emsp; Enables/disables the INPVAL-002 test. <br> 
&emsp; inpval_003 `<bool>`: on <br> 
&emsp; &emsp; Enables/disables the INPVAL-003 test. <br>
&emsp; sess_001 `<bool>`: on <br> 
&emsp; &emsp; Enables/disables the SESS-001 test. <br>
&emsp; sess_002 `<bool>`: on <br> 
&emsp; &emsp; Enables/disables the SESS-002 test. <br> 

**[DEBUG_OPTIONS]** <br> 
&emsp; astam_verbose `<bool>`: on <br> 
&emsp; &emsp; If turned on, progress statements will be output to console. <br> 
&emsp; zap_close `<bool>`: on <br>
&emsp; &emsp; If turned on, OWASP ZAP will close upon script completion. <br> 
&emsp; zap_hidden `<bool>`: on <br> 
&emsp; &emsp;If turned on, OWASP ZAP will run as a daemon process. <br>



### Configure ADAPT Command Line Options
The following Command Line Options are supported

* --target : Manually set host as target
* --port : Manually set target port
* --verbose : Turn on verbose mode
* -h, --help : Show help
* --output : specify output file.

