


Lisa is responsible for coding functions that receive...


Rebccal will call *LisaFunction->Input(Char* NN, Char* SS) or *LisaFunction->Input(Char* NN, double* TT)

LisaFunction()

Public
 Input (Char*, Char*)
 Input (char*, Transform*)

Private
 New



STRING(NN, SS) (see http://openigtlink.org/protocols/v2_string.html)
NN: Device name in the OpenIGTLink header. (Max. 20 bytes)
SS: String in the message body. (Max. 65536 bytes)

TRANSFORM(NN, TT) (see http://openigtlink.org/protocols/v2_transform.html)
NN: Device type in the OpenIGTLink header. (Max. 20 bytes)
TT: 4x4 linear transformation matrix

STATE(NN, CC:SS:EE:MM) (see http://openigtlink.org/protocols/v2_status.html )
NN: Device type in the OpenIGTLink header. (Max. 20 bytes)
CC: Code
SS: Subcode
EE: Error name (Max 20 bytes) -- no predefined name. It will logged or show up on navigation screen as it is.
MM: Message -- no predefined text. It will logged or show up on navigation screen as it is.