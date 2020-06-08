Setup a basic cluster:

The main cloudFormation template is [mesos-cluster.json](https://github.com/markthill/mesos-setup/blob/master/cloudFormation/mesos-cluster.json)

1. You can either edit the parameters in the mesos-cluster.json or edit them in the GUI when you load the stack, but you will have to change the first four parameters.
    1. The first parameter you need to change is myIPCidr which consists of your router IP address.  This is used to open up all ports to your specific IP address in your security group.  You can go to http://www.myipaddress.com/show-my-ip-address/ to get your IP address and then add /32 onto it to create the CIDR block to allow.
    1. The second is subnetUSEast1d which is the subnet in your default VPC corresponding to us-east-1d.  It probably doesn't have to be the one in this us-east-1d AZ, but I'm using this, and everyone will have a subnet per AZ in their default VPC.  I'm guessing we are all using N. Virginia.
    1. The third is the defaultVPC which is the Id of the default VPC and can be found on the same subnets page.  It is listed on the same line as the subnet you just used in the previous parameter.
    1. Lastly, if you want to be able to login to these instances you need to change the MyKeyName parameter to be the name of a key in your EC2 -> Key Pairs section.


