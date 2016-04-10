# Overview

Nabbix is a passive agent that responds to TCP requests from the Zabbix Server.

![](https://raw.githubusercontent.com/marksl/nabbix-docs/master/overview.png)

# Monitoring 

## Base Types

Nabbix can monitor .Net base types such as int, long, float, double and decimal.

Create a class with properties and assign NabbiItem attributes to the properties.

    // It's acceptable to have any number of properties and NabbixItems
    public class FloatCounter
    {    
        private float _float;
        // It's important to synchronize access to the float. The Zabbix passive checks will be querying
        // the value of the base types in parallel with updates to them.
        private readonly object _floatLockObj = new object();

        // float_example is the key configured in zabbix for this item.
        [NabbixItem("float_example")]
        public float FloatExample
        {
            get { lock (_floatLockObj) return _float; }
            set { lock (_floatLockObj) _float = value; }
        }
    }

Add the item to Zabbix.

![](https://raw.githubusercontent.com/marksl/nabbix-docs/master/float.png)

## Performance Counters

## Metrics Items

