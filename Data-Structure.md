### Data Structure for Parsers and Generators

This is the structure that should be used when developing modules. Not all of these values will be valid for all firewall types, in that instance those values that are not valid should be left blank.

    {  
      "system": {  
        "domain": "",  
        "hostname": ""  
      },  
      "interfaces": {  
        "name": {  
          "enabled": "",  
          "description": "",  
          "ipv4_config": [  
            {  
              "ip_address": "",  
              "mask": "",  
            }  
          ],  
          "ipv6_config": [  
            {  
              "ip_address": "",  
              "mask": "",  
            }  
          ],  
          "mtu": "",  
          "physical_interfaces": [],  
          "type": "",  
          "vlan_id": "",  
          "vlan_name": ""  
        }  
      },  
      "zones": {  
        "name": {  
          "enabled": "",  
          "description": "",  
          "allow_intrazone": "",  
          "members": []  
        }  
      },  
      "routes": [  
        {  
          "description": "",  
          "distance": "",  
          "gateway": "",  
          "interface": "",  
          "mask": "",  
          "network": "",  
          "source": [],  
          "type": "",  
          "type": True/False,  
        }  
      ],  
      "routes6": [  
        {  
          "description": "",  
          "distance": "",  
          "gateway": "",  
          "interface": "",  
          "mask": "",  
          "network": "",  
          "source": [],  
          "type": ""  
        }  
      ],  
      "network_objects": {  
        "name": {  
          "description": "",  
          "host": "",  
          "mask": "",  
          "network": "",  
          "address_first": "",  
          "address_last": "",  
          "fqdn": "",  
          "type": "host/network/range/fqdn",  
          "interface": ""  
        }  
      },  
      "network6_objects": {  
        "name": {  
          "description": "",  
          "host": "",  
          "mask": "",  
          "network": "",  
          "address_first": "",  
          "address_last": "",  
          "fqdn": "",  
          "type": "host/network/range/fqdn",  
          "interface": ""  
        }  
      },  
      "network_groups": {  
        "name": {  
          "description": "",  
          "members": [],  
          "type": ""  
        }  
      },  
      "network6_groups": {  
        "name": {  
          "description": "",  
          "members": [],  
          "type": ""  
        }  
      },  
      "service_objects": {  
        "name": {  
          "description": "",  
          "dst_port": "",  
          "protocol": "",  
          "src_port": "",  
          "type": ""  
        }  
      },  
      "service_groups": {  
        "name": {  
          "description": "",  
          "members": [],  
          "type": ""  
        }  
      },  
      "mapping_objects": {  
        "name": {  
          "addresses": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "interfaces": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "services": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
        }  
      },  
      "policies": [  
        {  
          "action": "",  
          "description": "",  
          "dst_addresses": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "dst_interfaces": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "dst_services": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "enabled": "",  
          "logging": "",  
          "name": "",  
          "nat": "",  
          "policy_set": "",  
          "protocol": "",  
          "schedule": "",  
          "src_addresses": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "src_interfaces": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "src_services": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "type": "",  
          "users_excluded": [],  
          "users_included": []  
        }  
      ],  
      "nat": [  
        {  
          "description": "",  
          "dst_addresses_original": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "dst_addresses_translated": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "dst_interfaces": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "dst_services_original": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "dst_services_translated": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "enabled": "",  
          "name": "",  
          "src_addresses_original": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "src_addresses_translated": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "src_interfaces": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "src_services_original": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "src_services_translated": [  
            {  
              "name": "",  
              "type": ""  
            }  
          ],  
          "type": ""  
        }  
      ]  
    }  
