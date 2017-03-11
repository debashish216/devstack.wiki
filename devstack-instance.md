#### Instance Creation in Devstack Environement

* Log in to devstack Horizon dashboard as "demo" user. Use "demo" credentials.

* Navigate to Project -> Access & Security option. Click on "Security Groups" tab.

* Select "default" option and click on "Manage Rules". You need to add two new rules for pushing SSH and ICMP traffic to your guest VM.

* Click on "+Add Rule" and add below two rules.
``` Rule -> All ICMP, Direction -> Ingress, Remote -> CIDR, CIDR -> 0.0.0.0/0```
``` Rule -> Custom TCP Rule, Direction -> Ingress, Open Port -> Port, Port -> 22, Remote -> CIDR, CIDR -> 0.0.0.0/0```

#### Thank You!

