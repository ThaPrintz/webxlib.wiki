![](https://puu.sh/Haz4f.png)  
# Full webxlib API reference  
***  
# **Enums & Structs**  
***  
### _static constexpr int_ TCPSOCK	= 0;
### _static constexpr int_ UDPSOCK	= 1;
								 
### _static constexpr int_ IPV4SOCK	= 2;
### _static constexpr int_ IPV6SOCK	= 3;

### _static constexpr int_ WEBSOCK	= 5;

### _static constexpr int_ CSOCKET_ERROR   = -1;
### _static constexpr int_ CSOCKET_INVALID = 0;
### _static constexpr int_ CSOCKET_SUCCESS = 1;
  
`typedef struct csocketinfo`  
`{`  
	`     std::string address;`  
	`     std::string port;`   
	`     int ipprotocol;`  
	`     int dataprotocol;`    
`} csockdata;`  
  
# **webxlib class** 
***  
### _class_ **webxlib**::csocket  
### _class_ **webxlib**::webhook  
### _class_ **webxlib**::HTTPEvent  

### _std::map<std::string, std::string>_ **webxlib**::ParseHTTPRequest(_char*_ **data**);
### _std::vector<std::string>_ **webxlib**::strExplode(_std::string const&_ **s**, _char_ **delim**);
### _std::map<std::string, std::string>_ **webxlib**::GetMimetypesTable();
### _std::string_ **webxlib**::BuildResponsePacket(_std::string_ **resp**, _std::string_ **sv**, _std::string_ **clength**, _std::string_ **ctype**, _std::string_ **svcon**, _std::string_ **respcon**);

### _uint8_t*_ **webxlib**::LoadFile(_char*_ **fname**, _size_t*_ **fsize**);
### _bool_ **webxlib**::fileIsValid(_const char*_ **fname**);
### _char*_ **webxlib**::systime();