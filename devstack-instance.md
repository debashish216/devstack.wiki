#### Instance Creation in Devstack Environement

* Log in to devstack Horizon dashboard as "demo" user. Use "demo" credentials.

* Navigate to Project -> . Click on "Security Groups" tab.

* Select "default" option and click on "Manage Rules". You need to add two new rules for pushing SSH and ICMP traffic to your guest VM.

* Click on "+Add Rule" and add below two rules.

``` Rule -> All ICMP, Direction -> Ingress, Remote -> CIDR, CIDR -> 0.0.0.0/0```

``` Rule -> Custom TCP Rule, Direction -> Ingress, Open Port -> Port, Port -> 22, Remote -> CIDR, CIDR -> 0.0.0.0/0```
 
* Now go to Project -> Access & Security option -> Key Pairs tab and click on "Create Key Pair". Input a name and click on "Create Key Pair". The key pair will be automatically saved to your local system. This key pair is essential when you wish to connect to your guest VM from your local system. 

* Navigate to Project -> Instances option. Click on "Launch Instance". Input appropriate values to the prompted boxes. A sample input is provided below.
  * Instance Name -> ```test-vm```
  * Availability Zone -> ```Nova```
  * Count -> ```1```
  * Select Boot Source -> ```Image```,  Create New Volume -> ```NO```, Click on appropriate image you want to boot on your guest VM. For example : ```cirros-0.3.4-x86_64-uec```. Click Next.
  * Click on appropriate flavor you want to boot on your guest VM. For example ```"m1.small"```. Click Next.
  * Click on appropriate network. Networks provide the communication channels for instances in the cloud. For example ```private```. Click Next.
  * Select the security groups to launch the instance in. For example ```default```. Click Next.
  * Select an existing key pair, or import a key pair, or generate a new key pair. A key pair allows you to SSH into your newly created instance. For example ```mykey```. Click Next.
  * Finally, click on "Launch Instance". 

* A new instance will be created and it will spin up a new guest VM with configured features.







#### Thank You!

