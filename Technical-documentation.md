# Contents
- [Contents](#contents)
- [ASN.1 implementation](#asn1-implementation)
- [CDD](#cdd)
- [CAM](#cam)
- [CVM](#cvm)
- [Encoding/decoding](#encodingdecoding)
- [Utils](#utils)

# ASN.1 implementation
All ASN.1 to Golang implementations were done manually. 

ASN.1 types to Golang types:
* INTEGER -> int
* ENUMERATED -> int
* SEQUENCE -> struct

Other types weren't implemented. It is based on the standard Golang asn1 package. INTEGER values need to be decoded to int type, even though specified range is only positive numbers, so uint type could be used. Golang doesn't have built in Enum type, there is one defined in asn1 package, but it is expressed as int anyways, so it's not used.

asn1 Golang package: https://pkg.go.dev/encoding/asn1

# CDD
CDD (Common Data Dictionary) is implemented based on CDD/CDD.asn file.

Link: https://forge.etsi.org/rep/ITS/asn1/cdd_ts102894_2/-/blob/release2/ETSI-ITS-CDD.asn

Not all types from ASN.1 file are implemented, mostly those that CAM protocol uses. The order of implementation is same as in ASN.1 file, with line number comment to keep track of the order and type, if it's different than INTEGER or SEQUENCE. Constant values are prefixed with the name of the type to differentiate between them. All the types begin with capitalized letters, so they are exported, even though in ASN.1 some of them starts with lowercase. For how to use concrete types, refer to official documentation or ASN.1 file.

Example of type.
```
type SpeedValue int //3154
const (
	SpeedValue_standstill  SpeedValue = 0
	SpeedValue_outOfRange  SpeedValue = 16382
	SpeedValue_unavailable SpeedValue = 16383
)
```

# CAM
CAM (Cooperative Awareness Message) is implemented based on CAM/CAM-PDU.asn file.

Link: https://forge.etsi.org/rep/ITS/asn1/cam_ts103900/-/blob/release2/CAM-PDU-Descriptions.asn

Optional fields and CHOICE type isn't implemented, it's still valid CAM message.

CAM highest structure. 
```
type CAM struct {
	Header CDD.ItsPduHeader
	Cam    CamPayload
}
```

# CVM
CVM (Control Vehicle Message) is custom protocol, implemented with official types from CDD. It is a simple protocol to accomplish controlling vehicle (tested on model only, not real vehicle!). Also, official header is used, for compatibility, with ID that is reserved for future use (45).

CVM structure.
```
type CVM struct {
	Header CDD.ItsPduHeader
	Cvm    CvmPayload
}

type CvmPayload struct {
	Direction     CDD.DriveDirection
	Speed         CDD.SpeedValue
	Acceleration  CDD.AccelerationValue
	SteeringAngle CDD.SteeringWheelAngleValue
}
```

# Encoding/decoding
Encoding and decoding is done with DER, not PER as specified in documents and standards. Main reason for picking different rule set is that it's available for free as standard Golang package.

For more information, again refer to asn1 Golang package: https://pkg.go.dev/encoding/asn1

# Utils
Package that converts between integer and float values. Official ASN.1 files describes every numeric type as INTEGER, and specify in what unit it is, e.g. latitude is INTEGER as 10^-7 degree. Functions in this package are for these conversion.

