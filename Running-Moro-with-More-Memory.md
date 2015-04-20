Before running `sbt run` execute the unix command below to set memory requirements (and other JVM parameters): 

     export SBT_OPTS="-Xmx2G -XX:+UseConcMarkSweepGC -XX:+CMSClassUnloadingEnabled -XX:MaxPermSize=2G -Xss2M"