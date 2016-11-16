To dashboard page work properly it's necessary realize some short steps before.  

**1. Configure index pattern in kibana**  
In field "_Index name or pattern_" insert **_oshp_**, below in the field "_Time-field name_" select **_@timestamp_** option. This fields and configuration are represented in the next image.  

![](https://github.com/amenezes/headers/blob/master/docs/index_configuration.png)

**2. Import dashboard and visualization files**  
After realize step 1 select **Objects** tab and **import** option. All necessary files to build dashboard are present in **kibana folder** <_./elk/kibana/*.json_>

![](https://github.com/amenezes/headers/blob/master/docs/import_visualization_and_dashboard.png)