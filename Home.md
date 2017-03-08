A DockerFile(Image) to be used in Jenkins for Oracle SQL scripts tests.
The aim is to make automatic the tests of an Oracle SQL scripts which are used to migrate a Database from an old version to a new one.

In a aim of the Continue Integration this Docker Image allows you to check and test your Sql migration Scripts in a container during the devlopment phase without impacting any of your databases.

Pull the image from the Docker Hub : "docker pull jijid13/oraclesqltests"

Install in your Jenkins the Docker Plugin (https://wiki.jenkins-ci.org/display/JENKINS/Docker+Plugin).
In Jenkins Administration configure your Docker Server Api and create the Dockers Templates : 

![](https://github.com/jijid13/oraclesqltests/blob/master/Cloud_Docker.png)

![](https://github.com/jijid13/oraclesqltests/blob/master/Docker_Template.png)

in the Docker Template create credentials jenkins:jenkins to be able to connect to the container.
I recommand to choose the option "Never pull" to avoid some failing pulls and disk leak usage.

In the Jenkins job fill the restriction project run with the Docker Template label.

![](https://github.com/jijid13/oraclesqltests/blob/master/Job_Run.png)

in the build section choose execute shell script and define the environment variable and run startup.sh :

![](https://github.com/jijid13/oraclesqltests/blob/master/shell_script.png)

" <br>
\#!/bin/bash <br>
export DUMP_FILE_PATH=/home/jenkins/workspace/testoracle/dump/metadata.dmp <br>
export INIT_FILES=/home/jenkins/workspace/testoracle/init_files <br>
export SQL_PATH=/home/jenkins/workspace/testoracle/alters <br>
export SYSTEM_SQL_PATH=/home/jenkins/workspace/testoracle/system <br>
export IMPORT_SCHEMA=user1 <br>
export SQLPLUS_USER=user1 <br>
export SQLPLUS_PASSWORD=oracle <br>
 <br>
/startup.sh <br>
"