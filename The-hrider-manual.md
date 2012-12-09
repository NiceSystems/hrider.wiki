## Overview
The h-rider is a user interface application created to provide an easier way to view or edit the data saved in the [HBase™](http://hbase.apache.org/) - the distributed database.
### Connect to the hbase cluster
1. Double click on the jar file. The following window will popup:

   ![Connect to cluster](https://raw.github.com/NiceSystems/hrider/master/documentation/images/connect.png)
2. Write the host name or IP address of the hbase master node, ZooKeeper node and click 'Connect'. Make sure the default ports are correct for your environment.
   
**Note: If your machine can connect to the hbase cluster only by using IP address you need to add mapping of all cluster nodes to your hosts file, otherwise the tool will fail to connect to the hbase administration.**

If the connection was successful the following window will popup:

![First time load](https://raw.github.com/NiceSystems/hrider/master/documentation/images/firstLoad.png)
      
### Functionality
The application supports the following functionality:

![Window](https://raw.github.com/NiceSystems/hrider/master/documentation/images/h-rider.png)

* Connect to hbase cluster - click on the link to open a connection dialog.
* Filter tables - write any word in the text box on the right side of the 'Tables' label.
* Select a table - when a table is selected a list of columns is populated to the columns table:

![Columnns](https://raw.github.com/NiceSystems/hrider/master/documentation/images/columns.png)
* Tables management toolbar
   * ![Refresh](https://raw.github.com/NiceSystems/hrider/master/src/main/resources/images/refresh.png) - click on this button to reload a list of tables.