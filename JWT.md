# Introduction

The fop infrastructure needs a secure way for sub-components to send stateless requests to other sub-components. For example the image upload application exposes image upload and download functionality.  The image upload application can be found within the [[fws|https://github.com/ferguman/fws]] project.   These requests need to be secure.  JWT is used to provide this security specifically providing authentication of the requests.  

This document describes the required content of JWT claims.

[[RFC7519 - JWT Spec|https://tools.ietf.org/html/rfc7519#section-4.1.7]]

# fop JWT Claims

All fop claims follow the semantics indicated in the table below.  Some claims depend upon the service that is 
requested. See the sections beneath the following table for further details.

<table>
<tr>
<th>claim</th><th>interpretation</th><th>fop useage</th></tr>
<tr>
<td>iss</td><td>Issuer</td><td>The id (a guid) of the requester. The system could be a device (e.g. fopd) or it could be a service (e.g /upload). Use the id to find the secret key that should be used to authenticate.</td></tr>
<tr>
<td>aud</td><td>Audience</td><td>Identifies the id (a guid) of the system that the claim is being sent to.</td></tr>
<tr>
<td>exp</td><td>Expiration Time</td><td></td></tr>
<tr>
<td>sub</td><td>Subject</td><td>varies by fop service</td></tr>
<tr>
<td>nbf</td><td>Not Before Time</td><td></td></tr>
<tr>
<td>iat</td><td>Issue Time</td><td></td></tr>
<tr>
<td>jti</td><td>JWT ID</td><td>Set to a random GUID value.</td></tr>
<tr>
<td>file_hash</td><td>varies by fop service</td><td></td></tr>
<tr>
<td>file_dt</td><td>File Date</td><td>varies by fop service</td></tr>
</table>    

# Image Upload JWT Claim
Make sure the organization, device, etc data is consistent and the organization is                                   
authorized to upload images.

<table>
<tr>
<th>claim</th><th>interpretation</th><th>fop useage</th></tr>
<tr>
<td>sub</td><td>Subject</td><td>The camera id (a guid) of the camera that created the image</td></tr>
<tr>
<td>file_hash</td><td>File Hash</td><td></td></tr>
<tr>
<td>file_dt</td><td>File Date</td><td>Datetime of image file creation</td></tr>
</table>    

# Image Download JWT Claim
<table>
<tr>
<th>claim</th><th>interpretation</th><th>fop useage</th></tr>
<tr>
<th>cam_id</th><th>Camera Id</th><th>Identifies the camera that took that image that is being requested.</th></tr>
<tr>
<td>org_id</td><td>Organization Id</td><td>Identifies the Organization associated with the camera. The system should enforce the rule that the Organization must be associated with teh Camera and must refuse requests where this situation does not obtain.</td></tr>
</table>    