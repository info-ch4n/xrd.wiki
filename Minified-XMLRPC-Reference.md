Structure looks like this:<br/>
```
mc
mn Authenticate
pa
paa va str SuperAdmin
paa va str SuperAdmin
```
mc is methodCall<br/>
mn is methodName<br/>
pa is params<br/>
paa is param<br/>
va is value<br/>
str is string<br/>
bool is boolean (automatically converts between true/false and 1/0)<br/>
int is i4<br/>
<br/>
Refer to the XML-RPC spec for details on these exact keywords, but it's more or less the same, just.. minified :-)