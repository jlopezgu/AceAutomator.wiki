1. 'makeself' package is not available on SLES 11.2 OS <br>
On RHEL platform, ‘makeself’ package is missing, so you need compile the source package to install 'makeself', this package is needed during building process.  

2. 'maven' is missing on openSUSE 12.3 OS or SLES 11.3 <br>
'maven' package could not be found in openSUSE's repository, 'maven' package is needed during building process, currently, you cannot build OAT 2.0 source on openSUSE 12.3 OS.

3. glassfish container <br>
please download glassfish package in the official website, we recommend you to download the zip package and use the package directly, for example, download glassfish 3.1.2.2 from this site: http://download.java.net/glassfish/3.1.2.2/release/glassfish-3.1.2.2.zip, there is a known issue that there will be some compatible issue between grizzly, jersey and glassfish 3.2, this issue will cause "LinkageError", please looking into relevant document to make sure glassfish is set up correctly. 

4. glassfish's latest release v4.0 is not officially supported <br>
Currently, OAT 2.0 only support glassfish 3.1.2.2 and tomcat 6.0 or later, as to glassfish's latest release glassfish 4.0, we are not guarantee there will be no issue with OAT 2.0, you may take some time to trouble shooting to make it working.  

5. cannot login web portal (Access denied for user 'root'@'localhost' (using password: YES)) <br>
OAT 2.0 web portal need know DB's password to show current data in database, web portal read the password defined in this file: /etc/intel/cloudsecurity/mtwilson.properties, please make sure the value of mtwilson.db.password is consistent with the database's password.

6. Machine certificate was not signed by the privacy CA <br>
This issue will be found if PrivacyCA.cer is renewed in oat server's side (executing HisWebService2-setup-2.*.jar for example) while host agent has already been added from the portal or scripts. Try to remove this host from the portal or delete the host by scripts and then add the host again, the issue will be solved.

7. Different JDK versions between OAT server and client systems <br>
The version of JDK which you are using to create certificate, such as endorsement.p12 is different compared with the machine where the certificate are read, the certificate will fail to read, thus, please make sure the version of JDK is compatible. Typically, please make sure the version of JDK from the oat server and the    client is the same version.

8. throw exception 'EC AlgorithmParameters not available' on fc21 <br>
The issue will be reproduced on fc21. You can try to edit $JAVA_HOME/jre/lib/security/java.security by adding the following line on tagent side:
jdk.tls.disabledAlgorithms=EC,ECDHE,ECDH <br>
This way EC algorithm has been disabled, then restart tagent and tomcat, the issue will be solved. 

9. when to run bin file in client side, and cannot connect to oat server and prompt 'Unable to download Privacy CA files: try 'pcakey' again, check server address, username, and password' <br>
The issue is caused by the SSLV3 algorithm has been disabled in java.security. You can edit  $JAVA_HOME/jre/lib/security/java.security both on client and server side to comment out the following line like this: <br>#jdk.tls.disabledAlgorithms=SSLv3 <br>
Besides, you need also to restart the tomcat.

10. Chrome_UI Bug_TrustDashBoard_Home - Trust Report not showing all PCRs and Whitelist values

11. Chrome_UI Bug_Home - Refresh button under the Trust Status column is generating 2 report entries under the "Reports" tab.

12. In case you have issues installing trousers and get the next error "/usr/bin/dpkg returned an error code (1)" you will need to manually take ownership of /dev/tpm0 using the following commands:
 # chown tss /dev/tpm0
 # chgrp tss /dev/tpm0 