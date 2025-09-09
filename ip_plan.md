##### **Base network:192.168.1.0**

##### **No. of subnets=3**

###### No. of Subnets=2^n



From the requirement 2^n<=3 ==> n=2



Default Class C Subnet: 255.255.255.0 in hecta decimal form ==> 11111111.11111111.11111111.00000000



Now to satisfy the requirements of the Startup Company 

&nbsp;  We borrow 2 bits which is n=2 which can create 4 subnets

&nbsp;  The required Class C Subnet: 255.255.255.0 in hecta decimal form ==> 11111111.11111111.11111111.11000000

&nbsp;  

###### &nbsp;  New Subnet mask: 255.255.255.192

###### &nbsp;  Block size=64

###### &nbsp;  

###### &nbsp;  First subnet

###### &nbsp;  Network ID:192.168.1.0

###### &nbsp;  Broadcast ID:192.168.1.63

###### &nbsp;  Host range:192.168.1.1-192.168.1.62

###### &nbsp; 

###### 

###### &nbsp;  Second subnet

###### &nbsp;  Network ID:192.168.1.64

###### &nbsp;  Broadcast ID:192.168.1.127

###### &nbsp;  Host range:192.168.1.65-192.168.1.126

###### 

###### 

###### &nbsp;  Third subnet

###### &nbsp;  Network ID:192.168.1.128

###### &nbsp;  Broadcast ID:192.168.1.191

###### &nbsp;  Host range:192.168.1.129-192.168.1.190

