# Usage

`python3 convert.py <source_config> <output_mode> <source_type> <destination_type>`

## Parameters

### source_config
Description: full path to configuration file (/full/path/to/config)

### output_mode
Description: generated data output mode - [config|data]  
config - output as configuration to stdout  
data - parsed dictionary data dump to stdout  

### source_type
Description: source firewall type - [watchguard]  
_See [Firewall Support](https://github.com/glennake/OpenFireVert/wiki/Firewall-Support) for full list of supported options._

### destination_type
Description: destination firewall type - [fortigate]  
_See [Firewall Support](https://github.com/glennake/OpenFireVert/wiki/Firewall-Support) for list of supported options._