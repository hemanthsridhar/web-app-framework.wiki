# TestNG Configuration Tutorial to use WebAppFramework effectively


<u>Mandatory : Use Selenium grid</u>

### <em> Run your tests in different browsers </em>

* In order to run in chrome, add value chrome for browser parameter for the xml below
* In order to run in firefox, add value firefox for browser parameter for the xml below
* In order to run in safari, add value safari for browser parameter for the xml below
* In order to run in edge, add value Microsoft Edge for browser parameter for the xml below
* In order to run in IE, add value internet explorer for browser parameter for the xml below


<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
   <suite name="Google Test">
     <test name="Regression Testing">
           <parameter name="Product Name" value="Google"></parameter>
           <parameter name="Application URL" value="http://www.google.com/"></parameter>
           <parameter name="Platform" value="ANY"></parameter>
 	   <parameter name="browser" value="chrome"></parameter>
  	   <parameter name="Remote Url" value="http://localhost:4444/wd/hub"></parameter>
            <classes>
               <class name="org.google.modules.SearchModuleTest" ></class>
            </classes>
     </test>
   </suite>

Ensure that while you are setting up the node, `java -Dwebdriver.chrome.driver=path till the chromedriver executable`
is provided.
**Above applies for geckodriver, safari, edge, IE**

### <em>Running TestNG tests in parallel</em>

If parallel=methods is given, all the tests mentioned in the class(in testng.xml) will run in parallel. But by just specifying parallel=methods the tests won't run in parallel. We also need to provide thread-count="5". thread-count provides the amount of threads that needs to spawned concurrently.

Also, in order to ensure that more than 5 threads are spawned, the node needs to have maxInstances=10. maxInstances is a parameter in selenium grid that defines the maximum number of sessions that can be run in a VM for every invocation.

<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
   <suite name="Google Test" data-provider-thread-count="8" parallel="methods" thread-count="8">
 
    <test name="Regression Testing">
        <parameter name="Product Name" value="Google"></parameter>
        <parameter name="Application URL" value="http://www.google.com/"></parameter>
        <parameter name="Platform" value="ANY"></parameter>
 	<parameter name="browser" value="chrome"></parameter>
  	<parameter name="Remote Url" value="http://localhost:4444/wd/hub"></parameter>
       <classes>
            <class name="org.google.modules.SearchModuleTest" ></class>
       </classes>
    </test>