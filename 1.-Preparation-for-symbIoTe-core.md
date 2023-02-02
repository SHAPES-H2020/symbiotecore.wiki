# 1. Preparation steps

## 1.1. Install prerequisites

•	docker (18.03.x),

•	docker-compose (1.21.x),

•	bash,

•	curl

## 1.2	Create deployment folder at file system

•	Create a symbiote-core folder at the virtual machine’s file system, e.g., mkdir symbiote-core

•	Then inside the symbiote-core folders create the configuration folder:
          `cd symbiote-core` 
          ` mkdir configuration `    

## 1.3. Create the Core AAM certificate required for your deployment

You need to create a PKCS12 keystore containing a certificate and copy it inside the configuration folder; the steps to follow are described below. The keystore will be used to self-initialize the AuthenticationAuthorizationManager (AAM) codes as Core AAM. 

The keystore is used by Core AAM microservice to authenticate third-party users and applications (i.e., users and applications that are not associated with any IoT platform). Core AAM microservice provides credentials required to access symbIoTe Services and also supports trust relationships between platforms, as it acts as the root certification authority.

The PKCS12 keystore must have the following specifications:

•	self-signed

•	CA property enabled

•	the following encryption parameters:

-	SIGNATURE_ALGORITHM=SHA256withECDSA
-	CURVE_NAME= prime256v1
-	KEY_PAIR_GEN_ALGORITHM=ECDSA
•	Common Name (CN)  value set according to AAMConstants.java field CORE_AAM_INSTANCE_ID value (currently equal to string “SymbI-oTe_Core_AAM” )
•	certificate entry name: "symbiote_core_aam"

The steps below need to be followed to create the PKCS12 keystore core.p12:

•	Create private key executing the following command:

`openssl   ecparam -name prime256v1 -genkey   -out private-key.pem`

•	Create Certificate Signing Request (CSR) executing the following command:

`openssl  req  -new  -sha256 -key private-key.pem -out CSR.csr`

•	Create the certification executing the following command:

`openssl   x509 -req  -days 3600 -in  CSR.csr -signkey  private-key.pem -out server.crt`

Set CN =** SymbIoTe_Core_AAM** when is asked from the previous command.

•	Creation of PKCS12 Keystore executing the following commands:

`cat private-key.pem >server.pem`

`cat server.crt >> server.pem`

`openssl   pkcs12 -export  -in server.pem -out core.p12  -name paam  -noiter  -nomaciter`

Copy the generated core.p12 keystore file inside the configuration folder.

## 1.4. Create necessary folders for your deployment

Copy from filesForCoreStackDeployment folder available at [GitHub](https://github.com/SHAPES-H2020/SymbioteCore/SymbioteCore.wiki.git) repo, the following files in to configuration folder:

-	AuthenticationAuthorizationManager folder,
-	CoreConfigProperties folder,
-	CoreInterface folder,
-	bootstrap.properties file,
-	nginx-ngrok.conf,
-	nginx-prod.conf,
-	nginx.conf.

Fill in all the fields marked with FILL ME in the TODO section of the following files:

-	CoreConfigProperties/application.properties
-	AuthenticationAuthorizationManager/bootstrap.properties
-	bootstrap.properties

Enter the CoreConfigProperties folder, make any changes if necessary to the *.properties files (e.g. Mongodb, rabbitMQ credentials).

`git clone https://github.com/symbiote-h2020/SymbioteCore.git configuration/CloudConfigProperties`

Enter the CoreConfigProperties folder:

`cd CoreConfigProperties`

to make any changes in the properties that are required e.g. the credentials and commit the changes:

`git commit -am "SymbIoTe Core configuration"`

`cd ..`

## 1.5. Create necessary docker volumes for your deployment

Change directory so that the current directory is the configuration folder.

Run from configuration folder the following command to create the necessary docker volume to hold the CoreconfigProperties:

`docker container run --rm -v $PWD/CoreConfigProperties:/source -v {docker stack name}_symbiote-vol-config:/home/CoreConfigProperties -w /source alpine cp -r . /home/CoreConfigProperties/`

As {docker stack name} use one that matches your project, thus a selected docker stack name such as “symbiote-core”.

Copy in configuration folder the docker-compose files required (see [GitHub](https://github.com/SHAPES-H2020/SymbioteCore/blob/master/resources/docker/docker-compose/)):

-	docker-compose-swarm-core.yml 
-	docker-compose-prod-swarm-core.yml 

Uncomment and configure the proxy settings (JAVA_HTTP_PROXY, JAVA_HTTPS_PROXY, JAVA_SOCKS_PROXY, JAVA_NON_PROXY_HOSTS), in docker-compose-swarm-core.yml and docker-compose-prod-swarm-core.yml if you are behind proxy.

## 1.6. Obtain necessary certification files for your deployment

•	Create fullchain.pem and privkey.pem certificate files as described in https://github.com/symbioteh2020/SymbioteCloud/wiki/2.1-Configuration-of-NGINX#2111-obtaining-the-ssl-certificate or by some other provider.

Note that you can also use the certbot command to create a certificate manually with dns validation:

`certbot --manual certonly --preferred-challenges dns -d <domain name> --email <admin email>`

In that case you will be asked to deploy a DNS TXT record under a specific name. After the creation of the certificates, letsencrypt informs the user about the location of the new files. This is the location where the files have to be copied from. The target location has to be synchronized with the nginx configuration. Normally, it is the nginx-certificates folder as will be described next, where nginx is configured to find fullchain.pem and privkey.pem files. 

•	Stay inside configuration folder and create the nginx-certificates folder.

•	Copy the created fullchain.pem and privkey.pem certificate files to nginx-certificates folder (alternatively symbolic links can be used):

`sudo cp /etc/letsencrypt/live/{your domain}/fullchain.pem nginx-certificates/`

`sudo cp /etc/letsencrypt/live/{your domain}/privkey.pem nginx-certificates/`

`sudo chown -R {user}:{group} nginx-certificates`
