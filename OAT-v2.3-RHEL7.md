=Build and Install OpenAttestation (2.3)=
== Build ==
=== System Requirement ===
The build environment has been validated in RHEL7.
=== Proxy Configuration Setup ===
If you build package behind firewall, you would need to setup following proxies in order to download source code and needed libraries.
 # export http_proxy= http://<proxy_server>:<proxy_port>
 # export https_proxy= https://<proxy_server>:<proxy_port>
 # export ftp_proxy= ftp://<proxy_server>:<proxy_port>

=== Install Required Packages ===
 # yum install git maven
 # yum install java-1.7.0-openjdk
 # yum install zip make gcc-c++ makeself
Note: For RHEL OS, the package ‘makeself’ is missing, you need download the SPRM and compile the package to install makeself.

=== JDK Configuration ===
Open Attestation 2.3 uses Bouncycastle JCE provider, add the provider to the list of trusted in $JAVA_HOME/jre/lib/security/java.security like this:
 security.provider.10=org.bouncycastle.jce.provider.BouncyCastleProvider
Besides, if you are using jdk6 and previous, pls copy corresponding jars to $JAVA_HOME/jre/lib/security to support the provider. Download these jars from Oracle website [http://www.oracle.com/technetwork/java/javase/downloads/jce-6-download-429243.html jce-6-download].
 # unzip jce_policy-6.zip
 # cp jce/*.jar  JAVA_HOME/jre/lib/security
Notes: Some JDK, especially openJDK 1.6 haven't integrated with bouncy castle, so you need copy the binary of bouncy castle, in some case named as "bcprov-jdk*.jar" to this directory:$JAVA_HOME/lib/ext, you can download Bouncy Castle provider from here [http://www.bouncycastle.org/latest_releases.html Bouncy Castle]. 

=== Download Source Code ===
Using git tool to download the source code code, suppose your code is located in home directory
 # cd $HOME
 # git clone https://github.com/OpenAttestation/OpenAttestation/

=== Download XenServer SDK {optional}===
If you plan to use XenServer feature, you need download [http://downloadns.citrix.com.edgesuite.net/akdlm/7289/XenServer-6.2.0-SDK.zip XenServer-6.2.0-SDK.zip] from XenServer website, and copy xenserver-6.2.0-1.jar from zip to citrix-sdk directory.
 # unzip XenServer-6.2.0-SDK.zip
 # cp XenServer-SDK/XenServerJava/bin/xenserver-6.2.0-1.jar $HOME/OpenAttestation/services/citrix-sdk/

=== Build Source Code ===
Open Attestation 2.3 uses maven tool to build source code. Run the following commands to build the source code, if the code is built behind the firewall, you need explicitly adjust "settings.xml" to add proxy for maven.
* add proxy for maven in the maven conf file ~/.m2/settings.xml
 <proxies>
    <proxy>
      <id>myproxy</id>
      <active>true</active>
      <protocol>http</protocol>
      <host>proxy_server</host>
      <port>proxy_port</port>
    </proxy>
  </proxies>
* build source code
 # cd $HOME/OpenAttestation
 # git checkout v2.3
 # mvn clean install      //compile general code
 or
 # mvn clean install –Dcompile.xenserver=true  //compile XenServer code

If you want skip our test cases, you can use this command:
 # mvn clean install -DskipTests=true

== Attestation Server Installation ==
=== System Requirement ===
So far, the server installation has been verified on RHEL7.
=== Firewall configuration ===
Make sure TCP port 8181, 8080 are not blocked by firewall.<BR>
RHEL7
 # iptables -I INPUT 1 -p tcp --dport 8181 -j ACCEPT
 # iptables -I INPUT 1 -p tcp --dport 8080 -j ACCEPT

=== Install Required Packages ===
Install packages listed below:
 # yum install java-1.7.0-openjdk
 # yum install openssl
 # yum install openssl-devel
 # yum install unzip gcc
Also install the following packages: <BR>
Database system: MySQL 5.0 / MariaDB or later, or PostgreSQL <BR> 
Java web application container: Glassfish 3.0 or later, or Tomcat 6.0 or later. <br>
Notes: You should install mariadb-server  ,net-tools on RHEL7.

=== JDK Configuration ===
Open Attestation 2.3 uses Bouncycastle JCE provider, add the provider to the list of trusted in $JAVA_HOME/jre/lib/security/java.security like this:
 security.provider.10=org.bouncycastle.jce.provider.BouncyCastleProvider
Besides, if you are using jdk6 and previous, pls copy corresponding jars to $JAVA_HOME/jre/lib/security to support the provider. Download these jars from Oracle website [http://www.oracle.com/technetwork/java/javase/downloads/jce-6-download-429243.html jce-6-download].
 # unzip jce_policy-6.zip
 # cp jce/*.jar  JAVA_HOME/jre/lib/security
Notes: Some JDK, especially openJDK 1.6 haven't integrated with bouncy castle, so you need copy the binary of bouncy castle, in some case named as "bcprov-jdk*.jar" to this directory:$JAVA_HOME/lib/ext, you can download Bouncy Castle provider from here [http://www.bouncycastle.org/latest_releases.html Bouncy Castle]. 

=== Web Container Configuration ===
Attestation requires glassfish version 3.0, or tomcat 6.0 or later. <br>
Attestation needs install Jackson library into the web container’s endorsed modules directory. These libraries’ version must be 1.9 or later, you can find them from $HOME/OpenAttestation/services/AttestationService/target/AttestationService-{version}/WEB-INF/lib after building the attestation. <br>
If you use glassfish as the web container, you need copy these jars to GLASSFISH_HOME/modules.
Do like this:
 cp $HOME/OpenAttestation/services/AttestationService/target/AttestationService-{version}/WEB-INF/lib/jackson*.jar $GLASSFISH_HOME/modules

=== Deploy ===
 # cd $HOME/OpenAttestation/deploy
 # bash deploy_rhel.sh --mysql <MySQL passwd of oat server> --ip <IP of oatserver>
Note: If you want deploy the server manually ,see below

==== Database Initialization ==== 
Execute following commands to create database schema:
 mysql -uroot -p<password> -e 'create database mw_as'; 
 mysql -uroot -p<password> mw_as < database/mysql/src/main/resources/com/intel/mtwilson/database/mysql/mtwilson.sql
=== Create Configuration Files === 
We need to create some configuration files used by the later setup process. These configuration files include mtwilson.properties, privacyca-client.properties, PrivacyCA.properties, attestation-service.properties, trust-dashboard.properties and whitelist-portal.properties.
 # mkdir -p /etc/intel/cloudsecurity
 # chown -R tomcat:tomcat /etc/intel  (take "tomcat" for example, you should make sure tomcat or glassfish have the permission on this folder)
 # cd /etc/intel/cloudsecurity

 # nano /etc/intel/cloudsecurity/mtwilson.properties
 mtwilson.api.baseurl=https://<server ip>:8181
 mtwilson.api.ssl.policy=TRUST_FIRST_CERTIFICATE
 mtwilson.db.driver=com.mysql.jdbc.Driver
 mtwilson.db.url=jdbc:mysql://localhost/mw_as 
 mtwilson.db.user=root
 mtwilson.db.password=password

 # nano /etc/intel/cloudsecurity/privacyca-client.properties
 PrivacyCaUrl=https://<server ip>:8181/HisPrivacyCAWebServices2
 PrivacyCaSubjectName=HIS_Privacy_CA
 PrivacyCaPassword=***replace***
 EndorsementCaSubjectName=Endorsement_CA_Rev_1
 EndorsementCaPassword=***replace***
 CertValidityDays=3652
 AikAuth=1111111111111111111111111111111111111111
 ecStorage=NVRAM
 ecSigningKeySize=2048
 ecLocation=/opt/intel/cloudsecurity/trustagent
 TpmOwnerAuth=1111111111111111111111111111111111111111

Notes: 
* TpmOwnerAuth only accept two type value, 20 long characters or 40 long hex number. <br>
* The value of "ecStorage" indicate where you store the EC file, you can specify the value as "FILE" beside "NVRAM" if you want to store EC in file system instead of non-volatile memory.
* The field of "server ip" in the context of this page can be replaced with host FQDN as well, the benifit of using FQDN instead of IP address is there is no need to modify the configuration file or re-generate the certificate after the changing of IP address.
 
 # nano /etc/intel/cloudsecurity/PrivacyCA.properties
 ClientFilesDownloadUsername=admin
 ClientFilesDownloadPassword=password

 # nano /etc/intel/cloudsecurity/attestation-service.properties
 com.intel.mountwilson.as.trustagent.timeout=3
 com.intel.mountwilson.as.attestation.hostTimeout=60
 com.intel.mountwilson.as.home=/var/opt/intel/aikverifyhome
 com.intel.mountwilson.as.aikqverify.cmd=aikqverify
 com.intel.mountwilson.as.openssl.cmd=openssl.sh
 saml.key.alias=samlkey1
 saml.keystore.file=SAML.jks
 saml.keystore.password=changeit
 saml.validity.seconds=3600
 saml.issuer=https://<server ip>:8181 
 saml.key.password=changeit
 privacyca.server=<server ip>
 com.intel.mtwilson.as.business.trust.sleepTime=1

 # nano /etc/intel/cloudsecurity/trust-dashboard.properties
 mtwilson.tdbp.keystore.dir=/etc/intel/cloudsecurity
 mtwilson.tdbp.keystore.password=password
 imagesRootPath = images/
 trustUnknow = images/Unknown.png
 trustTure = images/Trusted.png
 trustFalse = images/UnTrusted.png
 ubuntu = images/ubuntu.png
 vmware = images/vmware.png
 suse = images/suse.png
 kvm = images/kvm.png
 xen = images/xen.png
 mtwilson.tdbp.sessionTimeOut = 1800
 mtwilson.tdbp.paginationRowCount = 10

 # nano /etc/intel/cloudsecurity/whitelist-portal.properties
 mtwilson.wlmp.keystore.dir=/etc/intel/cloudsecurity
 mtwilson.wlmp.keystore.password=password
 mtwilson.wlmp.openSourceHypervisors=KVM;Xen
 mtwilson.wlmp.sessionTimeOut=1800
 mtwilson.wlmp.pagingSize=8

==== Install aikqverify ====
Attestation service must use “aikqverify” program, so you need to compile and install it located in $HOME/OpenAttestation/services/aikqverify/target/aikqverify-2.3.zip. Here are the steps:
 # cp $HOME/OpenAttestation/services/aikqverify/target/aikqverify-2.3.zip $HOME
 # cd $HOME
 # unzip aikqverify-2.3.zip
 # cd aikqverify-2.3
 # make
 # make install
Besides, you need to make sure glassfish or tomcat have the write permission for the directory of "/var/opt/intel/aikverifyhome/data".

==== Create SAML Signing Key ====
In this section, you will create a keystore SAML.jks with a signing private key, and this private key must be protected by a password.<br>

You can follow the below commands to generate these certificates. But you should modify the some fields according to your preference, find the definition in /etc/intel/cloudsecurity/attestation-service.properties.

 # cd /etc/intel/cloudsecurity
 # keytool -genkey -alias <saml.key.alias> -keyalg RSA  -keysize 2048 -keystore <saml.keystore.file> -storepass <saml.keystore.password> -dname "CN=AttestationService, OU=Mt Wilson, O=My Org, C=US" -validity 3650  -keypass <saml.key.password>
 # keytool -export -alias <saml.key.alias> -keystore <saml.keystore.file> -storepass <saml.keystore.password> -file saml.crt

==== Create EK Signing Certificate ====
The jar file will create a file /etc/intel/cloudsecurity/EndorsementCA.properties, and store the password in the file that defines the password as EndorsementP12Pass. The commands is as bellows:

 # cd /etc/intel/cloudsecurity
 # java -jar $HOME/OpenAttestation/trust-agent/HisPrivacyCAWebServices2/target/HisPrivacyCAWebServices2-2.3-setup.jar
 # cp /etc/intel/cloudsecurity/clientfiles/PrivacyCA.cer /etc/intel/cloudsecurity/PrivacyCA.cer

==== Create Attestation Server Certificate ====
In this part, you will create an attestation server certificate, run the below commands:
 # cd $GLASSFISH_HOME/domains/domain1/config 
In case using tomcat as web container, please create a directory named "Certificate" in the $TOMCAT_HOME directory and go to "Certificate" instead. The default password is “changeit”, you can change the value.
 # rm -rf keystore.jks
 # keytool -genkey -alias s1as -keyalg RSA -keysize 2048 -keystore keystore.jks -storepass changeit -dname "CN=<server ip>, OU=Mt Wilson, O=My Org, C=US" -validity 3650 -ext san=IP:<server ip> -keypass changeit
 # keytool -exportcert -alias s1as -keystore keystore.jks -storepass changeit -file ssl.<server ip>.crt

Notes: 
* please use keytool from "openjdk-7-jre-headless" to generate keystore.jks as keytool from "openjdk-6-jre-headless" doesnot support extension parameter provided in the above command.

==== Create Portal Signing Key ====
The following commands will create a keystore portal.jks, which is used for secure connection between Whitelist Portal and Trust Dashboard, and between Whitelist Service and Attestation Service. The "password" should be consistent with mtwilson.tdbp.keystore.password and mtwilson.wlmp.keystore.password from trust-dashboard.properties and whitelist-portal.properties.

 # cd /etc/intel/cloudsecurity
 # keytool -genkey -alias admin -keyalg RSA -keysize 2048 -keystore portal.jks -storepass password -dname "CN=Portal User, OU=Mt Wilson, O=My Org, C=US" -validity 3650 -keypass password
 # keytool -importcert -file saml.crt -keystore portal.jks -storepass password -alias "mtwilson (saml)"
 # keytool -importcert -file $GLASSFISH/domains/domain1/config/ssl.<server ip>.crt -keystore portal.jks -storepass password -alias "mtwilson (ssl)"

Note: For the last command of this section, replace the ssl certification directory with the corresponding directory in tomcat if using tomcat as the web container, "$TOMCAT_HOME/Certificate" for example.

==== Create oVirt Signing Key {optional}====
Here you will create the ovirt.jks file used for secure communicating with oVirt, this is an optional step is only needed in oVirt environment. The default password is “password”, you can change the value. Follow the following commands to generate the ovirt.jks:

 # cd /etc/intel/cloudsecurity
 # keytool -genkey -alias ovirtssl -keyalg RSA  -keysize 2048 -keystore ovirt.jks -storepass password -dname "CN=<server ip>, OU=Mt Wilson, O=My Org, C=US" -validity 3650  -keypass password
 # keytool -importcert -file $GLASSFISH/domains/domain1/config/ssl.<server ip>.crt -keystore ovirt.jks -storepass password  -alias "attestation server"

==== SSL Configuration ====
You need configure ciphers for SSL protocol, follow these steps to add suitable ciphers:
* Login glassfish web portal, suggestion to login via localhost, for example, http://*.*.*.*:4848/common/index.jsf
* Browse to Configuration > server-config > Network Config > Protocols > http-listener-2.  
* Click on the “SSL” tab, add follow ciphers: 
TLS_ECDH_anon_WITH_AES_256_CBC_SHA, TLS_ECDH_anon_WITH_AES_128_CBC_SHA,     TLS_ECDH_anon_WITH_3DES_EDE_CBC_SHA, TLS_ECDH_RSA_WITH_AES_256_CBC_SHA, TLS_ECDH_RSA_WITH_AES_128_CBC_SHA, TLS_ECDH_RSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA, TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA, TLS_ECDHE_ECDSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDH_ECDSA_WITH_AES_256_CBC_SHA, TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA, TLS_ECDH_ECDSA_WITH_3DES_EDE_CBC_SHA, TLS_DHE_RSA_WITH_AES_256_CBC_SHA, TLS_DHE_DSS_WITH_AES_256_CBC_SHA, TLS_RSA_WITH_AES_256_CBC_SHA, TLS_DHE_RSA_WITH_AES_128_CBC_SHA, TLS_DHE_DSS_WITH_AES_128_CBC_SHA, TLS_RSA_WITH_AES_128_CBC_SHA
* Click “Save.”
* restart domain <br>

 # /usr/share/glassfish3/glassfish/bin/asadmin restart-domain

If using tomcat as the web container, please modify tomcat configuration file by executing follow shell scripts:
 sed -i "s/ <\/Service>/<Connector port=\"8181\" minSpareThreads=\"5\" maxSpareThreads=\"75\" enableLookups=\"false\" disableUploadTimeout=\"true\" acceptCount=\"100\" maxThreads=\"200\" scheme=\"https\" secure=\"true\" SSLEnabled=\"true\" clientAuth=\"want\" sslProtocol=\"TLS\" ciphers=\"TLS_ECDH_anon_WITH_AES_256_CBC_SHA, TLS_ECDH_anon_WITH_AES_128_CBC_SHA, TLS_ECDH_anon_WITH_3DES_EDE_CBC_SHA, TLS_ECDH_RSA_WITH_AES_256_CBC_SHA, TLS_ECDH_RSA_WITH_AES_128_CBC_SHA, TLS_ECDH_RSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA, TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA, TLS_ECDHE_ECDSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDH_ECDSA_WITH_AES_256_CBC_SHA, TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA, TLS_ECDH_ECDSA_WITH_3DES_EDE_CBC_SHA, TLS_DHE_RSA_WITH_AES_256_CBC_SHA, TLS_DHE_DSS_WITH_AES_256_CBC_SHA, TLS_RSA_WITH_AES_256_CBC_SHA, TLS_DHE_RSA_WITH_AES_128_CBC_SHA, TLS_DHE_DSS_WITH_AES_128_CBC_SHA, TLS_RSA_WITH_AES_128_CBC_SHA\" keystoreFile=\"Certificate\/keystore.jks\" keystorePass=\"changeit\" truststoreFile=\"Certificate\/keystore.jks\" truststorePass=\"changeit\" \/><\/Service>/g" $TOMCAT_HOME/conf/server.xml
Note: the password "changeit" should be consistent with tomcat password from "Create Attestation Server Certificate" 

==== Deploy The Web Services ====
Deploying the compiled web services is very easy.  <br>
In case of using glassfish as web container, you need to copy the compiled war package to $GLASSFISH_HOME/domains/domain1/autodeploy directory in following order (suppose the build server and attestation server is the same host). <br>
 # cd $GLASSFISH_HOME/domains/domain1/autodeploy
 # cp $HOME/OpenAttestation/trust-agent/HisPrivacyCAWebServices2/target/HisPrivacyCAWebServices2.war HisPrivacyCAWebServices2.war
 # cp $HOME/OpenAttestation/services/WLMService/target/WLMService-2.3-core.war WLMService.war
 # cp $HOME/OpenAttestation/portals/WhiteListPortal/target/WhiteListPortal-2.3-core.war WhiteListPortal.war
 # cp $HOME/OpenAttestation/services/AttestationService/target/AttestationService-2.3-core.war AttestationService.war
 # cp $HOME/OpenAttestation/portals/TrustDashBoard/target/TrustDashBoard-2.3-core.war TrustDashBoard.war
After deploying it, you should manually restart glassfish by running:
 /usr/share/glassfish3/glassfish/bin/asadmin restart-domain

In case of using tomcat as web container, you need to copy the compiled war package to 
$TOMCAT_HOME/webapps directory in following order (suppose the build server and attestation server is the same host). <br>
 # cd $TOMCAT_HOME/webapps
 # cp $HOME/OpenAttestation/trust-agent/HisPrivacyCAWebServices2/target/HisPrivacyCAWebServices2.war HisPrivacyCAWebServices2.war
 # cp $HOME/OpenAttestation/services/WLMService/target/WLMService-2.3-core.war WLMService.war
 # cp $HOME/OpenAttestation/portals/WhiteListPortal/target/WhiteListPortal-2.3-core.war WhiteListPortal.war
 # cp $HOME/OpenAttestation/services/AttestationService/target/AttestationService-2.3-core.war AttestationService.war
 # cp $HOME/OpenAttestation/portals/TrustDashBoard/target/TrustDashBoard-2.3-core.war TrustDashBoard.war

After deploying it, you should manually restart tomcat service by running:
 # service tomcat restart
 # chown -R tomcat:tomcat /var/opt/intel/aikverifyhome/

== Attestation Client Installation ==
=== Firewall configuration ===
Make sure TCP port 9999, 9998 are not blocked by firewall.<BR>
RHEL7
 # iptables -I INPUT 1 -p tcp --dport 9999 -j ACCEPT
 # iptables -I INPUT 1 -p tcp --dport 9998 -j ACCEPT
=== Install Required Packages ===
Install packages listed below:
 # yum install java-1.7.0-openjdk
 # yum install wget
 # yum install make gcc-c++
=== Enable Intel® TXT in BIOS ===
Client system must have TPM 1.2 compliant device with driver installed, and TPM/TXT enabled in BIOS to perform the operation. Below is a example for HP8300 system:
* Power on, ESC key -> Startup Menu -> Computer Setup(F10)
* Security->Setup Password, set setup password as xxxxxx then F10 save it.
* Security->System Security, enable vtx/vtd/Embeded Security Device/Trusted Execution Technology, F10 save it.
* File->Save Changes and Exit.

=== JDK Configuration ===
Open Attestation 2.3 uses Bouncycastle JCE provider, add the provider to the list of trusted in $JAVA_HOME/jre/lib/security/java.security like this: <br>
 security.provider.10=org.bouncycastle.jce.provider.BouncyCastleProvider
Besides, copy corresponding jars to $JAVA_HOME/jre/lib/security to support the provider. Download these jars from Oracle website [http://www.oracle.com/technetwork/java/javase/downloads/jce-6-download-429243.html jce-6-download].
 # unzip jce_policy-6.zip
 # cp jce/*.jar  JAVA_HOME/jre/lib/security

Notes: Some JDK, especially openJDK 1.6 haven't integrated with bouncy castle, so you need copy the binary of bouncy castle, in some case named as "bcprov-jdk*.jar" to this directory:$JAVA_HOME/lib/ext <br>

=== Start Agent Service in General Client===
If you install client package before, you should uninstall it.
 # /etc/init.d/tagent uninstall (uninstall service)
 # rm -rf /etc/intel/cloudsecurity/* /opt/intel/cloudsecurity/*
You just need run the bin file located in $HOME/OpenAttestation/trust-agent/TrustAgentLinuxInstaller/target/TrustAgentLinuxInstaller-2.3.bin.
After installed the bin package, you should make sure tagent service is running. If it is inactive, you must manually start it. 
 # cd $HOME
 # scp <server ip>:$HOME/OpenAttestation/trust-agent/TrustAgentLinuxInstaller/target/TrustAgentLinuxInstaller-2.3.bin .
 # ./TrustAgentLinuxInstaller-2.3.bin
 # service  tagent  status (check service)
 # service  tagent  start (start service)
Note: When to run the bin package, it will prompt to type the download username and password, you can get the two values from /etc/intel/cloudsecurity/PrivacyCA.properties on server side. <br>
If you want to install automatic, you should do below.
 # cd $HOME
 # scp <server ip>:$HOME/OpenAttestation/trust-agent/TrustAgentLinuxInstaller/target/TrustAgentLinuxInstaller-2.3.bin .
 # scp <server ip>:$HOME/OpenAttestation/deploy/tagent_auto_install.sh .
 # bash tagent_auto_install.sh --bin_path <Path to TrustAgentLinuxInstaller-*.bin> --ip <IP of oatserver> --port <PORT of oatserver> --pca_user <PCA User name> --pca_passwd <PCA passwd> --tpm_passwd <TPM passwd>
Example:
 # bash tagent_auto_install.sh --bin_path $HOME/TrustAgentLinuxInstaller-2.3.bin --ip 192.168.122.95 --port 8181 --pca_user admin --pca_passwd p2 --tpm_passwd 1111111111111111
Note: If TPM's ownership has been taken, please run "/usr/local/bin/tagent fixek”   or “/etc/init.d/tagent fixek" to forcibly generate EC. 

=== Start Agent Service in XenServer Client ===
The only thing that needs to be installed on the XenServer to make it work is the [http://downloadns.citrix.com.edgesuite.net/akdlm/8161/XenServer-6.2-measured-boot.iso XenServer-6.2-measured-boot.iso]
 # mkdir /mnt/xenserver –p
 # mount -o loop XenServer-6.2-measured-boot.iso /mnt/xenserver/
 # cd /mnt/xenserver/
 # ./install.sh

=== How to Reset the Client TPM Password ===
* Uninstall or disable the tagent on boot up otherwise it would take ownership automatically on startup. <br>
   # chkconfig –del tagent
* Clear TPM settings in BIOS, and make sure that TPM is neither owned nor enabled.
* Check the tpm status by the following commands
   # cat /sys/class/misc/tpm0/device/enabled
   # cat /sys/class/misc/tpm0/device/owned 
* Set the TPM password
   # tpm_takeownership -z
   # <Input the new TPM password>
* Now the TPM password is set and it could be verified by executing
   # tpm_getpubek
   # <The TPM Password>
   # The public key will be displayed 
* Update the TPM password in OAT

On the server side, the tpm password template has to be modified for the change.
* Reset the password in /etc/intel/cloudsecurity/clientfiles/hisprovisioner.properties
  # sed -i 's/TpmOwnerAuth = 1111111111111111111111111111111111111111/TpmOwnerAuth =<replace with your TPM password>/g' /etc/intel/cloudsecurity/clientfiles/hisprovisioner.properties
* Back up the original zip package.
  # cp /etc/intel/cloudsecurity/clientfiles.zip /etc/intel/cloudsecurity/clientfiles_bak.zip
* Compress a new zip package with the updated TPM password
  # cd /etc/intel/cloudsecurity/clientfiles
  # zip clientfiles.zip *
  # mv clientfiles.zip ../ <br>

On the client side,
* If the tagent's already installed, remove the current installation by
  # service tagent uninstall
* Install the tagent on the client
  # ./ TrustAgentLinuxInstaller-2.3.bin

== Examples ==
At least OEM, OS, MLE, and HOST information should be added to Attestation Server’s White List database. 
You can open the following two links to add a trusted host. 
 http://oatserver.*.com:8080/WhiteListPortal/home.html
 http://oatserver.*.com:8080/TrustDashBoard/home.html
Notes: oatserver.*.com should be the host name of attestation server.

OAT2.3 also provides command tools, these command tools can be used to create data in the console, for example, add OEM by executing follow command in the console, users can read "README" for more information.
 bash oat_oem -a -h his8 '{"Name":"OEM1","Description":"Newdescription"}'

=== Add OEM ===
* Open the WhiteListPortal: http://oatserver.*.com:8080/WhiteListPortal/home.html
* Click OEM-> Add OEM, then you can see a portal for creation a new OEM manufacturer. Input OEM name and description as below:
Name: OEM1 
Description: Newdescription
* Click Add button

=== Add OS ===
* Open the WhiteListPortal
* Click OS-> Add OS, then fill the blank field shown in popup portal.
Name: OS1
Version: v1
Description: Test1
* Click Add button

=== Add MLE ===
==== Add VMM Type MLE ====
* Open the WhiteListPortal
* Click MLE -> Add, and input the following info: <br>
MLE-Type: VMM <br>
HOST OS: OS1 V1 <br>
VMM Name: KVM <br>
VMM Version: v123 <br>
Description: Test <br>
Manifest List -> 18: CE796BD88E58890534CF6131571D5AF652293E55 <br>
Notes: "18" means PCR 18, the value could be got via "# cat /sys/.../pcrs" on oat agent system, but the space chars should be removed first.
* Click Add Mle button

==== Add BIOS Type MLE ====
* Open the WhiteListPortal
* Click MLE -> Add, and input the following info: <br>
MLE-Type: BIOS <br>
OEM Vendor: OEM1 <br>
BIOS Name: NewMLE1 <br>
BIOS Version: v123 <br>
Description: Test <br>
Manifest List -> 0: D8FE91C410E7A3F9CAD8C05F42AC2DDFF707902E <br>
Notes: "0" means PCR 0, the value could be got via "# cat /sys/.../pcrs" on oat agent system, but the space chars should be removed first.
* Click Add Mle button

=== Add HOST ===
* Open TrustDashBoard portal
http://oatserver.*.com:8080/TrustDashBoard/home.html
* Click Host Mangement -> Add Host, and input the following info: <br>
Host Name: agent.*.com <br>
Host Ip Address: 192.168.1.1 <br>
Host Port: 9999 <br>
OEM Vendor: OEM1 <br>
BIOS Info: New MLE1 v123 <br>
OS-VMM Info: OS1 v1|KVM:v123 <br>
Notes: by far, "IPAddress" and "Port" are not really used, so just leave a placeholder there. "HostName":"agent.*.com" should be the host name of the oat agent (same as what hostname cmd returns on the oat agent system). 
* Click Add Host button

=== Query HOST ===
* Open TrustDashBoard portal
* Click Home, choose the “agent.*.com”, and check its status.
== Field Constraint  ==
In our system, we made the constraint limit for every filed, and you need to refer to following values to input valid parameters. These fields is just for user input, and not containing all fields.
=== Host ===
{| class "wikitable"
|-
!Name!!Type!!Size
|-
|Name || Varchar || 40
|-
|IpAddress || Varchar || 20
|-
|Port || Int || 11
|-
|Description || Varchar || 100
|-
|Email || Varchar || 45
|}
=== OEM ===
{| class "wikitable"
|-
!Name!!Type!!Size
|-
|Name || Varchar || 100
|-
|Description || Varchar || 200
|}
=== OS ===
{| class "wikitable"
|-
!Name!!Type!!Size
|-
|Name || Varchar || 100
|-
|Version || Varchar || 50
|-
|Description || Varchar || 200
|}
=== MLE ===
{| class "wikitable"
|-
!Name!!Type!!Size
|-
|Name || Varchar || 100
|-
|Version || Varchar || 100
|-
|Attestation_type || Varchar || 20
|-
|Required_Manifest_List	|| Varchar || 100
|-
|Description || Varchar || 200
|}
=== Pcr_manifest ===
{| class "wikitable"
|-
!Name!!Type!!Size
|-
|Name || Varchar || 20
|-
|Value || Varchar || 100
|-
|PCR_Description || Varchar || 100
|}

=== Appendix ===
{| class "wikitable"
|-
!Item!!Description!!FileName!!Location
|-
|Username  || Login to download the Privacy CA client files || PrivacyCA.properties || /etc/intel/cloudsecurity
|-
|Password  ||  Login to download the Privacy CA client files || PrivacyCA.properties || /etc/intel/cloudsecurity
|-
|saml.key.alias  || key alias || attestation-service.properties || /etc/intel/cloudsecurity
|-
|saml.keystore.file  || filename of saml keystore || attestation-service.properties || /etc/intel/cloudsecurity
|-
|saml.key.password  || saml key password || attestation-service.properties || /etc/intel/cloudsecurity
|-
|saml.keystore.password  || keystore password || attestation-service.properties || /etc/intel/cloudsecurity
|-
|server ip  || the IP of privacy CA || null || null
|-
|mtwilson.db.user  || the username used to login database || mtwilson.properties || /etc/intel/cloudsecurity
|-
|mtwilson.db.password  || the password used to login database (optional) || mtwilson.properties || /etc/intel/cloudsecurity
|}

To be continue.
==Failure Root-causing==
Check log file when you met issues: client (/var/log/tagent.log), server (catalina.out)