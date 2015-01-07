Dev Env Set Up(Command)
=====
- Type svn on your command line to see if you have svn or download before preceding.
  - svn: svn://svn.dldcc.bcm.edu/svn/repo/nursa
  - pwd: Request your password
- Download JBoss Rename the folder to JBoss(7)
- Download MVN
- Download Java and set JAVA_HOME
  `$ vim .bash_profile 
  export JAVA_HOME=$(/usr/libexec/java_home)
  source .bash_profile`

- Request standalone-full.xml file from a co-worker and copy the content to standalone.xml file in JBOSS->standalone->configuration
- Copy files in JBoss: nursa3->surver->hibernate in /JBOSS_HOME/modules/org/hibernate/main
- Download and place Oracle in JBoss
- Run JBoss->bin->Standalone.sh
- Browse to nursa->trunck->nursa3 and run mvn clean package
- Browse to nursa->trunck->nursa3->target, copy and paste nursa.war file in jboss->standalone->deployments and watch the logs
- And your local server should be running now on http://localhost:8084/
