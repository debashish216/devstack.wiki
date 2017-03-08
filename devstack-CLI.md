##### Hi

```
$ openstack image list
$ openstack flavor list
$ openstack security group list
$ openstack keypair list
$ neutron net-list 
$ nova list
$ openstack server list
$ openstack help server list
$ openstack floating ip list
$ heat stack-list
$ heat stack-show <stack-name>
```

```
openstack server create --flavor 1 --image 1fadc478-616d-46ac-a09b-125bed56faaf --key-name myprivatekey --security-group 50be8388-1f1e-49fb-999a-e74ca7fbb490 --nic net-id=f68da802-6084-499e-8d13-c89e47b66261 TEST
```

Sample YAML file

```
#
# This is a hello world HOT template just defining a single compute
# server.
#
heat_template_version: 2013-05-23

description: >
  Hello world HOT template that just defines a single server.
  Contains just base features to verify base HOT support.

resources:
  server:
    type: OS::Nova::Server
    properties:
      image: cirros-0.3.4-x86_64-uec
      flavor: m1.small
      key_name: demo-key
      networks:
        - network: NeWS-Net

outputs:
  server_networks:
    description: The networks of the deployed server
    value: { get_attr: [server, networks] }
```


#### Thank You !