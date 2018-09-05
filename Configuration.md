## ADAPT Configuration

### Configuring ADAPT behavior(adapt.config)
The file adapt.configstam3Config.json provides nearly all of the configuration options that are necessary to operate the main program. This file provides descriptions as to the options that are listed within that file.
Please note that command line options override these options inherently. For a brief summary of command line option, see the section at the bottom of this page.

1. Open your configuration file(adapt.config) in the text editor of your choice.

Below is a list of settings and what they control

&emsp; **[GENERAL_OPTIONS]** <br>
&emsp; &emsp; target `<string>`: http://localhost<br>
&emsp; &emsp; &emsp; This is the webservice that will be tested.<br>
&emsp; &emsp; context `<string>`:  http://localhost <br> 
&emsp; &emsp; &emsp; This sets the context for the zap OWASP Zap spider and scan, etc.. <br>
&emsp; &emsp; confidence `<string>`: paranoid <br>
&emsp; &emsp; &emsp; This limit’s returned results by matching confidence level and higher. <br>
&emsp; &emsp; risk `<string>`: paranoid <br>
&emsp; &emsp; &emsp; This limit’s returned results by matching risk level or higher. <br>
&emsp; &emsp; detail `<string>`: full <br>
&emsp; &emsp; &emsp; This changes the level of detail within the results. <br>
&emsp; &emsp; nmap_script_ports `<string>`: 80 <br>
&emsp; &emsp; &emsp; Specifies a specific port for the nmap script. <br>

&emsp; **[OUTPUT_OPTIONS]** <br>
&emsp; &emsp; filetype <string>: json <br>
&emsp; &emsp; &emsp; This determines the resulting output’s file format. <br>
&emsp; &emsp; specific_filename <string>: outputTest.json <br>
&emsp; &emsp; &emsp; This specifies the output file name. If given _none_, a timestamped file will be generated. <br>
&emsp; &emsp; append <bool>: on <br>
&emsp; &emsp; &emsp; This determines whether a file is overwritten or added to. <br>

&emsp; **[SSH_OPTIONS]** <br>
&emsp; &emsp; ssh_get_logs <bool>: off <br>
&emsp; &emsp; &emsp; This enables/disables ssh functionality. <br>
&emsp; &emsp; hostname <string>: localhost <br>
&emsp; &emsp; &emsp; This sets the host name for the ssh server. <br>
&emsp; &emsp; username <string>: root <br>
&emsp; &emsp; &emsp; This specifies the username to login to the ssh server. <br>
&emsp; &emsp; password <string>: toor <br>
&emsp; &emsp; &emsp; This specifies the password for the username to login to the ssh server. <br>
&emsp; &emsp; port <string>: 22 <br>
&emsp; &emsp; &emsp; Specifies the port on which the user connects to the ssh server. <br>
&emsp; &emsp; keywords <string>: ERROR <br>
&emsp; &emsp; &emsp;Specifies key words to search for when looking through files (case sensitive). <br>
&emsp; &emsp; log_paths <string>: ./Desktop/Test.log ./Desktop/Test2.log <br>
&emsp; &emsp; &emsp; Specifies the paths to search. Multiple paths can be included, but they; must be full paths. <br>
&emsp; &emsp; read_direction <string>: full <br>
&emsp; &emsp; &emsp; Specifies where in the file reading begins. <br>
&emsp; &emsp; read_amount <string>: 500 <br>
&emsp; &emsp; &emsp; Specifies how many lines to read from a given direction. Ignored if direction is _full_. <br>

&emsp;**[OWASP_ZAP_OPTIONS]** <br> 
&emsp;&emsp; passive_scanning `<bool>`: on <br>
&emsp; &emsp; &emsp; Enables/disables the OWASP ZAP passive scan feature. <br>
&emsp; &emsp; spider_scanning `<bool>`: on <br>
&emsp; &emsp; &emsp; Enables/disables the OWASP ZAP spider scanning feature. <br>
&emsp; &emsp; active_scan `<bool>`: off <br>
&emsp; &emsp; &emsp; Enables/disables the OWASP ZAP active scan feature. <br>
&emsp; &emsp; zap_port `<string>`: 8080 <br>
&emsp; &emsp; &emsp; This setting configures the port OWASP ZAP runs on. <br>
&emsp; &emsp; api_key `<string>`: 9203935709 <br>
&emsp; &emsp; &emsp;Sets the api key for OWASP ZAP. Can usually remain as at default,; to use the default, leave &emsp; &emsp; &emsp; as  _none_. <br>
&emsp; &emsp; exclude `<string>`: /logout.php <br>
&emsp; &emsp; &emsp;This setting configures a list of paths that will not be traversed during testing. <br>

&emsp; **[AUTH_OPTIONS]** <br> 
&emsp; &emsp; auth_module `<string>`: login_script.py <br>
&emsp; &emsp; &emsp; This setting configures the authentication script the user wishes to point to. Use “none” for no authentication. <br>
&emsp; &emsp; valid_username `<string>`: user <br>
&emsp; &emsp; &emsp; This configures the username to be used for authentication. <br>
&emsp; &emsp; valid_password `<string>`: password <br>
&emsp; &emsp; &emsp; This configures the password to be used in conjunction with the username for authentication. <br>

&emsp; **[OWASP_OPTIONS]** <br> 
&emsp; &emsp; ident_004 `<bool>`: on <br>
&emsp; &emsp; &emsp; Enables/disables the IDENT-004 test. <br>
&emsp; &emsp; authn_001 `<bool>`: off <br>
&emsp; &emsp; &emsp; Enables/disables the AUTHN-001 test. <br> 
&emsp; &emsp; authn_002 `<bool>`: on <br> 
&emsp; &emsp; &emsp; Enables/disables the AUThN-002 test. <br> 
&emsp; &emsp; authn_003 `<bool>`: off <br> 
&emsp; &emsp; &emsp; Enables/disables the AUTHN-003 test. <br> 
&emsp; &emsp; authz_001 `<bool>`: on <br>
&emsp; &emsp; &emsp; Enables/disables the AUTHZ-001 test. <br> 
&emsp; &emsp; config_002 `<bool>`: off <br> 
&emsp; &emsp; &emsp; Enables/disables the CONFIG-002 test. <br> 
&emsp; &emsp; config_006 `<bool>`: on <br> 
&emsp; &emsp; &emsp; Enables/disables the CONFIG-006 test. <br> 
&emsp; &emsp; crypst_001 `<bool>`: off <br> 
&emsp; &emsp;&emsp; Enables/disables the CRYPST-001 test. <br> 
&emsp; &emsp; crypst_002 `<bool>`: on <br> 
&emsp; &emsp; &emsp; Enables/disables the CRYPST-002. <br> 
&emsp; &emsp; err_001 `<bool>`: off <br> 
&emsp; &emsp; &emsp; Enables/disables the ERR-001 test. <br> 
&emsp; &emsp; err_002 `<bool>`: on <br>
&emsp; &emsp; &emsp; Enables/disables the ERR-002 test. <br> 
&emsp; &emsp; info_002 `<bool>`: off <br> 
&emsp; &emsp; &emsp; Enables/disables the INFO-002 test. <br> 
&emsp; &emsp; inpval_001 `<bool>`: on <br> 
&emsp; &emsp; &emsp; Enables/disables the INPVAL-001 test. <br> 
&emsp; &emsp; inpval_002 `<bool>`: off <br>
&emsp; &emsp; &emsp; Enables/disables the INPVAL-002 test. <br> 
&emsp; &emsp; inpval_003 `<bool>`: on <br> 
&emsp; &emsp; &emsp; Enables/disables the INPVAL-003 test. <br>
&emsp; &emsp; sess_001 `<bool>`: on <br> 
&emsp; &emsp; &emsp; Enables/disables the SESS-001 test. <br>
&emsp; &emsp; sess_002 `<bool>`: on <br> 
&emsp; &emsp; &emsp; Enables/disables the SESS-002 test. <br> 

&emsp; **[DEBUG_OPTIONS]** <br> 
&emsp; &emsp; astam_verbose `<bool>`: on <br> 
&emsp; &emsp; &emsp; If turned on, progress statements will be output to console. <br> 
&emsp; &emsp; zap_close `<bool>`: on <br>
&emsp; &emsp; &emsp; If turned on, OWASP ZAP will close upon script completion. <br> 
&emsp; &emsp; zap_hidden `<bool>`: on <br> 
&emsp; &emsp; &emsp;If turned on, OWASP ZAP will run as a daemon process. <br>
