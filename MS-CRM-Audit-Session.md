
<html><head><meta charset="utf-8"></head>
<body style="-ms-word-wrap: break-word;"> 
<script type="text/javascript">
function auditSession() {

var s = sessionStorage.getItem("crmaudit"); 
if(!s) 
{
var clientUrl = Xrm.Page.context.getClientUrl();
var req = new XMLHttpRequest()
req.open("POST", encodeURI(clientUrl + "/api/data/v8.0/new_audit"), true);
req.setRequestHeader("Accept", "application/json");
req.setRequestHeader("Content-Type", "application/json; charset=utf-8");
req.setRequestHeader("OData-MaxVersion", "4.0");
req.setRequestHeader("OData-Version", "4.0");
req.onreadystatechange = function () {
var auditUri = this.getResponseHeader("OData-EntityId");
};
var body = JSON.stringify({
"name": "session",
"new_entityreferenceguid": "ip address"
});
req.send(body);
sessionStorage.setItem("crmaudit","1"); 
}
}
auditSession();

</script> 
<br></body></html>