## Version 1.3.0 and later (latest version)
1. Install the latest [Chrome](https://www.google.de/chrome/index.html) or [Firefox](https://www.mozilla.org/de/firefox/new/) browser.
2. Follow one of the following procedures ("Deploy using Docker" or "Deploy By Hand") to start ExplorViz

---

### Deploy using Docker
1. Download one of the [provided docker-compose files](https://github.com/ExplorViz/docker-configuration)
2. Start ExporViz by using docker-compose, e.g., `docker-compose -f docker-compose-demo.yml up -d`
3. (Optional) You might want to change the default frontend port (8090) in the respective docker-compose file 

### Deploy By Hand
1. Download all Jar files of the [ExplorViz backend release 1.3.0](https://github.com/ExplorViz/explorviz-backend/releases/tag/1.3.0)
2. Download one of [the docker-compose files](https://github.com/ExplorViz/explorviz-backend/tree/master/docker-compose) to provide a MongoDB and Nginx Reverse Proxy container 
3. Run all Jar files (they use embedded web servers) by using the Java command line tool, e.g., `java -jar explorviz-analysis.jar`
4. Download the built ExplorViz frontend from the [release page](https://github.com/ExplorViz/explorviz-frontend/releases/tag/1.3.0)
5. Unzip, modify, and run the `environment-updater.sh` file to connect the ExplorViz frontend with the correct ExplorViz Reverse Proxy. You must therefor adapt the `$API_ROOT` section in the `environment-updater.sh`, such that it matches your application server, e.g., Apache Tomcat.
---

3. Start monitoring an application 
   - A fully instrumented sample Java application can be found [here](https://github.com/ExplorViz/docs/wiki/Monitoring-Configuration).
   - To instrument your own application, take a look at the fundamental [monitoring configuration](https://github.com/ExplorViz/docs/wiki/Monitoring-Configuration).

## Version 1.1.1 and earlier
1. Download the [latest release](https://github.com/ExplorViz/ExplorViz/releases/latest).
2. Put the `ROOT.war` into your application server (e.g., [Apache Tomcat](http://tomcat.apache.org)).
3. Add the `explorviz-monitoring.jar` to your application's `lib` folder.
4. Locally start your application with the additional parameter `-javaagent:lib/explorviz-monitoring.jar`.
5. Open `http://127.0.0.1:8080` in your HTML5 compatible browser (e.g., Chrome). As default, ExplorViz monitors all method calls. You might want to configure the monitoring beforehand as described in [Monitoring Configuration](https://github.com/ExplorViz/docs/wiki/Monitoring-Configuration).