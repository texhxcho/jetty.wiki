Welcome to the jetty wiki!

Jetty JNDI 설정 방법

pom.xml 에 아래 추가
~~~
 <build> 
      <plugin>
        <groupId>org.eclipse.jetty</groupId>
        <artifactId>jetty-maven-plugin</artifactId>
        <version>9.4.5.v20170502</version>
        <configuration>
          <scanIntervalSeconds>10</scanIntervalSeconds>
          <webApp>
            <contextPath>/</contextPath>
            <descriptor>${project.basedir}/src/main/resources/config/jetty/web.xml</descriptor>
            <jettyEnvXml>${project.basedir}/src/main/resources/config/jetty/jetty-env.xml</jettyEnvXml>
          </webApp>
          <httpConnector>
            <port>8083</port>
          </httpConnector>
        </configuration>
        <executions>
          <execution>
            <goals>
              <goal>run</goal>
            </goals>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
~~~

jetty-env.xml
~~~
<?xml version="1.0"?>
<!DOCTYPE Configure PUBLIC "-//Jetty//Configure//EN" "http://www.eclipse.org/jetty/configure.dtd">
<Configure id="wac" class="org.eclipse.jetty.webapp.WebAppContext">
  <New id="my_app" class="org.eclipse.jetty.plus.jndi.Resource">
    <Arg><Ref refid="wac"/></Arg>
    <Arg>jdbc/my_app</Arg>
    <Arg>
      <New class="org.apache.commons.dbcp2.BasicDataSource">
        <Set name="driverClassName">com.mysql.jdbc.Driver</Set>
        <Set name="url">jdbc:mysql://localhost:3306/DEV_DB?characterEncoding=utf8&amp;useUnicode=true&amp;noAccessToProcedureBodies=true</Set>
        <Set name="username">root</Set>
        <Set name="password">test</Set>
        <Set name="validationQuery">SELECT 1</Set>
      </New>
    </Arg>
  </New>
</Configure>
~~~

web.xml
~~~
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee" 
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
	xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd" 
	version="3.1">
  <resource-ref>
     <description>My DataSource Reference</description>
     <res-ref-name>jdbc/my_app</res-ref-name>
     <res-type>javax.sql.DataSource</res-type>
     <res-auth>Container</res-auth>
  </resource-ref>
</web-app>
~~~

* https://www.mkyong.com/maven/maven-jetty-plugin-examples/
* https://wiki.eclipse.org/Jetty/Howto/Configure_JNDI_Datasource

* spring profile 로 구분하는 방법 : https://www.lesstif.com/pages/viewpage.action?pageId=18220309




일반적인 JNDI 설정  

%TOMCAT_HOME%/conf/server.xml 에 설정함
~~~
    <GlobalNamingResources>
<Resource name="jdbc/my_app" auth="Container" type="javax.sql.DataSource" driverClassName="com.mysql.jdbc.Driver" maxIdle="30" maxActive="100" maxWait="10000" username="root" password="test" validationQuery="SELECT 1" testOnBorrow="true" testWhileIdle="true" timeBetweenEvictionRunsMillis="10000" minEvictableIdleTimeMillis="60000" url="jdbc:mysql://localhost:3306/DEV_DB?characterEncoding=utf8&amp;useUnicode=true&amp;noAccessToProcedureBodies=true"/>
    </GlobalNamingResources>
~~~

그리고 Spring bean 설정
~~~
<bean id=“dataSource” class=“org.springframework.jndi.JndiObjectFactoryBean”>
        <property name=“jndiName” value=“java:/comp/env/jdbc/my_app” />
    </bean>
~~~