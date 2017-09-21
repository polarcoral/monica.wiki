## Server

To start Monica server, you need change the values of each fields in monica.yaml which lies in monica-configuration module. Here are the meanings for each fields.

**protocol**     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Specify which kind of protocol will be used for transporting files    
**configCentral**     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Technical framework for the configuration center     
**registry**       
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Technical framework for registration and discovery     
**servers**        
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cluster of servers for the registration center             
**storage**     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Location to store the received files        

Now that the configuration file is prepared, you can start monica server in the following way:     
<pre><code>java monica.examples.MonicaServer</code></pre>      

## Client    
To start Monica client, you need change the value of each field in client.yaml which lies in monica-configuration module. Here are the meanings for each one.   
 
**loadBalance**      
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Loadbalancing argorithom specified for client    
**servers**        
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cluster of servers for registration center    

Now that the configuration file is prepared, you can start monica client in the following way:
<pre><code>java monica.examples.MonicaClient</code></pre>    
  